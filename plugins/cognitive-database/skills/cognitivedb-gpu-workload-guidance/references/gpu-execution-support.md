# GPU Execution Support

## Contents

- [Internal Compatibility Evidence](#internal-compatibility-evidence)
- [Table Design](#table-design)
- [Ingestion](#ingestion)
- [Query Compatibility Constraints](#query-compatibility-constraints)
- [Rewrites for Reported Unsupported Shapes](#rewrites-for-reported-unsupported-shapes)
- [Run Evidence 2026-11-12](#run-evidence-2026-11-12)
- [Join Scale Risk](#join-scale-risk)

## Internal Compatibility Evidence

Use this section for compatibility decisions. Follow the main Skill boundary
when reporting execution evidence requested by the user.

- A successful query or a GPU Compute alone does not establish compatibility.
- Use structured compatibility evidence for the exact types, operators,
  functions, and argument shapes in the workload.
- Treat specialized table functions as function-specific paths; do not infer
  compatibility from their dispatch layer alone.

## Table Design

Prefer GPU-native column types where they preserve business semantics:

- `BOOLEAN`
- signed and unsigned 8/16/32/64-bit integers
- `HUGEINT` for storage and supported operations; not every INT128 operation is covered
- `FLOAT` and `DOUBLE`
- `DECIMAL` with precision up to 38
- `DATE`, `TIME`, and supported `TIMESTAMP` variants
- `VARCHAR`
- `BLOB` for transport; do not assume arbitrary binary values support string operations
- `LIST`, `ARRAY`, and `STRUCT` only where the required operators support their
  nested child types

Flag GPU risk for `VARIANT`, `UUID`, `MAP`, `UNION`, `TIME_TZ`, `BIT`, `ENUM`,
`UHUGEINT`, `SQLNULL`, and operations over incompletely supported nested types.
For `INTERVAL` arithmetic, the supported shape requires a non-NULL constant
with `months=0`; nested `INTERVAL` loading is unsupported.

## Ingestion

- Parquet and ordinary CognitiveDB or DuckLake Tables have native scan paths.
- Direct CSV GPU scanning requires explicit columns plus single-byte delimiter
  and quote settings; this does not describe the execution engine of an import task.
- Preserve destination types rather than relying on query-time string parsing
  or unsupported casts.
- Ingestion success does not prove that later queries will execute on GPU.

## Query Compatibility Constraints

Treat these common constructs as compatibility constraints before execution:

- `UNNEST` and `SAMPLE`
- native `ASOF JOIN`
- positional, any, and blockwise joins
- recursive CTE and `PIVOT`
- IEJoin or piecewise merge plans produced by multiple range conditions
- `EXCEPT ALL`, `INTERSECT ALL`, and general table-in/table-out functions
- window functions reported as unsupported, such as `percent_rank`,
  `cume_dist`, `ntile`, `first_value`, and `nth_value`; treat the rest of the
  window family as unverified rather than supported
- direct window `FILTER`, aggregate-argument `ORDER BY`, `EXCLUDE`, and the
  third `lead` or `lag` default argument
- partition windows without `ORDER BY` beyond supported basic aggregates
- residual non-equality joins without an equality key, complex-type join keys,
  and unsupported join-type or condition-count combinations
- `ILIKE` (`~~*`), including predicates pushed down into a scan
- residual predicates in `LEFT JOIN ... ON` even when equality keys are
  present; an equality key does not make additional range, OR, or membership
  predicates GPU-compatible
- aggregates whose input type, ordering, `FILTER`, DISTINCT, executor-splitting,
  or merge requirements are unsupported
- unsupported function overloads, input types, or required-constant arguments
- bound parameters that reach the GPU expression executor
- `generate_series` or `range` arguments outside verified constant `BIGINT` forms
- expression `LIMIT`, percentage `LIMIT`, and unsupported nested-type operations
- ordered-set and string-listing aggregates such as `quantile_cont`,
  `quantile_disc`, `PERCENTILE_CONT`/`PERCENTILE_DISC ... WITHIN GROUP`,
  `string_agg`, `group_concat`, and `array_agg`
- serializing a `LIST`/`ARRAY` value (for example `CAST(list_col AS VARCHAR)`
  or `array_to_string`). Grouping, `DISTINCT`, or aggregating over a
  serialized list appeared only in fallback events in the 2026-11-12 run,
  while projection serialization appeared in both verified and fallback
  events there; treat every serialization as a verification trigger and
  prefer storing or expanding scalar representations when serialization is
  avoidable.

Evaluate the full query plan as one compatibility unit. Treat
single-GPU, distributed GPU, and specialized fused table-function support as
distinct execution paths. A single physical input or intermediate column may
also be rejected above the underlying 32-bit row-index limit.

## Rewrites for Reported Unsupported Shapes

The following restrictions reflect engine-development feedback supplied on
2026-11-11; they are compatibility guidance, not proof of a particular query's
execution path. Reassess them only with evidence for the target engine version.

- Do not generate `ILIKE` for GPU-native queries. If the task requires an exact
  identifier match, use equality against the resolved stored value rather than
  introducing case-insensitive pattern matching. For a genuinely
  case-insensitive pattern, consider `LOWER(value) LIKE LOWER(pattern)` only
  after verifying the target functions and equivalent case, locale, wildcard,
  escape, and NULL behavior. Do not silently replace `ILIKE` with case-sensitive
  `LIKE` or assume a normalization rewrite is universally equivalent.
- Keep GPU-targeted `LEFT JOIN` conditions to supported equality keys. A
  right-input-only eligibility condition may be applied in a filtered right
  subquery before the join, preserving the original predicate and duplicates.
  Conditions referencing both inputs cannot be removed this way. Moving an
  `ON` condition into `WHERE` loses preserved left rows; adding `OR right_key
  IS NULL` still loses a left row when equality candidates exist but none pass
  the residual condition. Do not use either as a general outer-join rewrite.
- An inner join alone is equivalent only when the requested result excludes
  unmatched rows. To retain outer-join semantics, form the qualifying pairs
  with an inner equality join plus residual filters, then reattach those pairs
  to the complete left population with a pure equality `LEFT JOIN`:

```sql
WITH eligible_pairs AS (
  SELECT l.left_id, r.right_id, r.c4
  FROM t_left AS l
  JOIN t_right AS r ON r.join_key = l.join_key
  WHERE l.c1 >= r.c2
    AND (r.c3 IS NULL OR r.c3 = l.c3)
)
SELECT l.left_id, l.c1, p.right_id, p.c4
FROM t_left AS l
LEFT JOIN eligible_pairs AS p ON p.left_id = l.left_id;
```

- The example names are role-bearing and domain-free: `t_left`/`t_right`
  mark the preserved and filtered inputs, `left_id`/`right_id` carry row
  identity, `join_key` is the equality key, and `c1`–`c4` stand for the
  actual predicate and payload columns. Map them onto the user's real
  tables and columns; do not copy these names into user SQL.
- `left_id` must identify each left occurrence uniquely and be non-NULL. Include
  scenario identity in the pairs and reattachment key when scenarios expand.
  Business IDs may repeat in replicated data; stop if no suitable identity or
  equivalent grain exists. Reattachment must not multiply duplicated left keys.
- Keep every residual predicate; do not use `DISTINCT`, select one rule, or alter
  precedence. Retain qualifying right duplicates and one NULL-extended row when
  none qualify, including when equality candidates all fail the filter.
- If only per-left aggregates are needed, aggregate the qualifying pairs by
  the full left/scenario identity before equality reattachment. Restore empty
  groups with the original NULL/zero/count semantics: an unmatched outer row
  counts once in `COUNT(*)` and zero in `COUNT(right_id)`. Keep candidates with no
  matching rules when ranking scenarios. Check operator/function support and
  fan-out; a rewrite is not proof of GPU execution.

## Run Evidence 2026-11-12

Calibrate the constraints above with the 450-question DABStep GPU run on
engine dev249/gpu155: 1511 business statements, 1306 executed on GPU and 144
recorded as CPU_FALLBACK (112 confirmed during the run, 32 attributed by
isolated replay). These observations describe that engine build; reassess for
other versions and do not carry them across versions as proven facts.

- Fallback labels are per-event heuristic attributions. A label does not prove
  that the named construct alone caused the fallback, and one `regexp`-labeled
  event had no matching construct anywhere in the recorded statement. Treat the
  constraint list as verification triggers, not proven incompatibilities.
- A verified GPU row proves a construct can execute in the observed context;
  it does not prove every usage shape of that construct is compatible.
- Proven compatible in this corpus, therefore not constraints by themselves:
  `array_length` and `list_contains` as scalar predicates in `WHERE`, `FILTER`,
  or `CASE` (39 and 26 verified rows), `SUM(CASE WHEN boolean THEN ...)`
  aggregates (26), `COUNT(*) FILTER` (15), and `EXTRACT` with `YEAR` or `MONTH`
  (153 and 173 verified rows). The fallback risk for array length and membership functions is the
  join-residual shape covered above; standalone fallback events labeled with
  those functions also serialized lists (`CAST(list AS VARCHAR)`,
  `array_to_string`) or built array literals, which the serialization
  constraint above covers.
- Narrow field note: `EXTRACT(DOY ...)` appeared in a fallback event while
  `YEAR` and `MONTH` are heavily verified. Verify other `EXTRACT` fields
  before relying on them.
- `UNNEST` and `VALUES` row-list tables appear in verified GPU rows of the
  same run (3 each) alongside their fallback events; keep them as verification
  triggers as listed above, not bans.
- Unresolved single-event labels (`regexp`, `boolean-in-aggregate`) must not
  become rules: the `regexp` statement shows no matching construct, and the
  only candidate shape for `boolean-in-aggregate` appears in 26 verified GPU
  rows.
- The positive corpus is a mid-run snapshot with truncated statement text, so
  absence of a construct there is weaker evidence than presence. When no
  semantically equivalent supported formulation is available, report the
  incompatible shape and stop instead of forcing a rewrite.

## Join Scale Risk

An equality hash join that succeeds on a small dataset can still exceed GPU
implementation limits at scale. Engine-development feedback identified an
INT32 match-count overflow in a cuDF perfect hash join above `2^31 - 1` matches,
alongside ordinary memory exhaustion. This is a scale-dependent failure, not
evidence that all hash joins are unsupported or a universal safe-size threshold.

- Before a large-scale join, estimate candidate fan-out from join-key
  frequencies (`SUM(left_count * right_count)`) using wide arithmetic; include
  scenario expansion and candidates formed before residual filtering. A small
  final aggregation or `LIMIT` does not bound that intermediate work.
- Reduce inputs with semantically valid filters or pre-aggregation only when
  required attributes, multiplicity, and per-row calculations remain intact.
  Do not deduplicate legitimate transactions or rule matches. If the required
  intermediate cannot be bounded safely, report the scale limitation rather
  than repeatedly executing the same shape or changing Compute configuration.
