## Status

This is a temporary working proposal based on direct inspection of production data in `ADMIN_CAT_CODES`, `ADDR_CODES`, `ADDR_BELONGS_DATA`, and `DYNASTIES`.

The goal is to determine whether broad categories such as `州`, `府`, `道`, and `路` should remain as single categories or be split into dynasty-scoped subcategories.

## Executive Summary

The data supports splitting at least some broad administrative categories into dynasty-scoped categories.

The strongest candidates are:

- `州`
- `道`
- `府`

`路` also shows dynasty-bounded behavior, but it is already constrained to a narrower historical window and appears to be a lower-priority split candidate.

The main reason is structural, not lexical. A single label such as `州` is used across many centuries, but its parent category changes systematically by period:

- Tang-era `州` is commonly attached to `道`
- Song/Jin/Yuan-era `州` is commonly attached to `路`
- Ming-era `州` is commonly attached to `府`

This indicates that the same label is being used for historically distinct administrative roles.

## Data Basis

The following counts were observed in `ADDR_CODES`:

| Category | Rows | Year Range |
|---|---:|---|
| `州` | 3756 | 607-1911 |
| `府` | 576 | 622-1911 |
| `道` | 405 | 618-2005 |
| `路` | 339 | 908-1367 |
| `部` | 65 | 907-1911 |
| `八旗` | 40 | 1644-1911 |
| `朝代` | 13 | -1046-1949 |
| `辦事大臣` | 2 | 1644-1911 |

These counts show that `州`, `府`, and `道` span long periods and therefore deserve special scrutiny.

## Important Schema Observation

The current database already contains:

- `ADMIN_CAT_CODES`
- `ADMIN_CAT_TYPES`
- `ADMIN_CAT_CODE_TYPE_REL`

However, `ADMIN_CAT_TYPES` and `ADMIN_CAT_CODE_TYPE_REL` are currently empty in production.

This suggests that the schema already anticipated a second layer of classification, but in its current form it can only classify a category code statically. It cannot, by itself, express conditional distinctions such as:

- `州` in Tang
- `州` in Song/Jin/Yuan
- `州` in Ming/Qing

That distinction depends on time or dynasty context and therefore cannot be modeled solely as a static `code -> type` mapping.

## Findings by Category

### 1. `州`

`州` is the clearest candidate for dynasty-scoped splitting.

Overall parent-category distribution for `州`:

- `朝代`: 1407
- `路`: 786
- `州`: 491
- `府`: 467
- `道`: 457
- `行中書省`: 58
- `布政司`: 50

This is already enough to show that `州` is not functioning as one stable concept.

Dynasty overlap counts for `州`:

- Sui: 309
- Tang: 1794
- Liao: 1011
- Song: 1089
- Jin: 831
- Yuan: 792
- Ming: 619
- Qing: 165

Observed dynasty-specific structural patterns:

- Tang: `州` commonly sits under `道` or directly under `朝代`
- Song/Jin/Yuan: `州` commonly sits under `路`
- Ming: `州` commonly sits under `府`

Representative examples:

- Tang-style pattern:
  - `岐州 -> 關內道`
  - `儀州 -> 河東道`
- Ming-style pattern:
  - `通州 -> 順天府`
  - `亳州 -> 鳳陽府`
  - `光州 -> 汝寧府`

Interpretation:

`州` should not be treated as a single trans-dynastic analytical category. At minimum, it should be split into dynasty-scoped categories or grouped into a few historically coherent clusters.

### 2. `府`

`府` also shows strong period-specific behavior.

Overall parent-category distribution for `府`:

- `省`: 221
- `布政司`: 129
- `路`: 109
- `巡撫`: 49
- `行中書省`: 24
- `府`: 21
- `道`: 21
- `朝代`: 19

Dynasty overlap counts for `府`:

- Tang: 27
- Liao: 72
- Song: 132
- Jin: 110
- Yuan: 112
- Ming: 373
- Qing: 222

The strongest structural break is between Ming and Qing:

- Ming `府` is primarily under `布政司`
- Qing `府` is primarily under `省`

This is a strong argument for splitting `府` by dynasty or at least by major institutional regime.

### 3. `道`

`道` is also a strong split candidate, possibly stronger than `府` in semantic terms.

Overall parent-category distribution for `道`:

- `省`: 176
- `諸道`: 145
- `朝代`: 45
- `道`: 20

Dynasty overlap counts for `道`:

- Sui: 6
- Tang: 45
- Liao: 22
- Song: 11
- Jin: 8
- Yuan: 3
- Ming: 204
- Qing: 200
- Republic of China: 147

Interpretation:

`道` clearly mixes different administrative meanings:

- Tang-period macro-regional `道`
- Ming/Qing provincial-subordinate `道`
- Republican-era survivals or reuses

This category should not remain analytically undifferentiated.

### 4. `路`

`路` shows dynasty-bounded behavior, but it is somewhat different from the three categories above.

Overall parent-category distribution for `路`:

- `行中書省`: 167
- `朝代`: 94
- `路`: 44
- `省`: 32

Dynasty overlap counts for `路`:

- Liao: 84
- Song: 184
- Jin: 110
- Yuan: 279

Interpretation:

`路` is already bounded to a narrower historical window. It still has dynasty-specific meaning, but it may not require immediate splitting if the project first focuses on the most problematic broad categories.

## Categories That Are Broad but Not Best Solved by Dynasty Splits Alone

Some categories are broad in a different way.

### `部`

`部` has only 65 rows, but its parent distribution is heterogeneous:

- `地方`: 16
- `朝代`: 14
- `路`: 6
- `部`: 6
- `部落聯邦`: 6
- `州`: 5
- `道`: 5

This suggests semantic breadth, but not necessarily a simple dynasty-based split. `部` may require semantic typing such as tribal/polity/frontier organization rather than only dynasty-scoped splitting.

### `八旗`

`八旗` has 40 rows and is tightly concentrated in 1644-1911.

Its parent distribution is simple:

- `八旗`: 39
- `朝代`: 1

This is already historically narrow and does not appear to need further dynasty-based splitting.

### `朝代`

`朝代` appears to function as a top-level political or temporal container category rather than a normal territorial category.

Examples include:

- `唐朝`
- `宋朝`
- `金朝`
- `清朝`
- `中華民國`
- `西周`
- `春秋`
- `戰國`

This should probably remain a distinct semantic category rather than be split further.

### `辦事大臣`

This category has only 2 rows:

- `阿爾泰辦事大臣`
- `阿克蘇辦事大臣`

Both sit under `新疆省`. This is a narrow institutional category and does not need dynasty-scoped splitting.

## Recommended Strategy

### Recommendation 1: Do not mutate the raw category code table first

Do not immediately split `ADMIN_CAT_CODES` itself into many new permanent codes such as:

- `Tang Zhou`
- `Song Zhou`
- `Ming Zhou`

That would be difficult to maintain and would risk rewriting the original source vocabulary too early.

### Recommendation 2: Introduce a derived classification layer

Use a derived analytical layer that can classify by:

- original category code
- date range
- dynasty overlap
- parent-category structure

This could be implemented in one of two ways:

1. A mapping at the `ADDR_CODES` row level
   - best for precision
   - can handle exceptions and overlapping periods
2. A mapping at the `ADMIN_CAT_CODE + DYNASTY` level
   - simpler
   - useful for reporting and exploratory analysis

### Recommendation 3: Use `ADMIN_CAT_TYPES` for static semantic types

The empty `ADMIN_CAT_TYPES` and `ADMIN_CAT_CODE_TYPE_REL` tables should still be used, but for static upper-level grouping, for example:

- `territorial_unit`
- `institutional_unit`
- `polity_period_unit`
- `tribal_or_frontier_unit`

This solves a different problem from dynasty-scoped splitting and should be treated as complementary rather than alternative.

## Proposed First-Pass Split Set

The first pass should focus on the categories with the clearest evidence:

### High priority

- `州`
- `道`
- `府`

### Medium priority

- `路`

### Lower priority or different treatment

- `部`
- `八旗`
- `朝代`
- `辦事大臣`

## Draft Analytical Split Rules

These are provisional and should be tested, not adopted blindly.

### `州`

- `州|Tang-Sui`
  - dominant when linked to `道` or directly to `朝代`
- `州|Song-Liao-Jin-Yuan`
  - dominant when linked to `路`
- `州|Ming-Qing`
  - dominant when linked to `府`, `布政司`, or `省`

### `府`

- `府|Liao-Song-Jin-Yuan`
  - often linked to `路` or `行中書省`
- `府|Ming`
  - dominant under `布政司`
- `府|Qing`
  - dominant under `省`

### `道`

- `道|Tang`
  - often under `朝代` or `諸道`
- `道|Ming-Qing`
  - dominant under `省`
- `道|Republic`
  - likely should remain distinct because of modern-period continuity

## Why Splitting Is Better Than Leaving Broad Labels Intact

If the current broad labels are left untouched in analysis:

- statistics will merge unlike institutions
- hierarchy visualizations will mix incompatible structures
- period-to-period administrative comparison will be misleading
- future semantic classification will remain unstable

If dynasty-scoped derived categories are added:

- counts become historically interpretable
- hierarchy summaries become more coherent
- data anomalies become easier to detect
- the project can preserve original CBDB labels while improving analysis quality

## Next Steps

1. Build a derived classification table or view for dynasty-scoped categories.
2. Start with `州`, `府`, and `道`.
3. Validate proposed rules against parent-category structure and date ranges.
4. Review edge cases where one `ADDR_CODES` row spans multiple dynasties.
5. Populate `ADMIN_CAT_TYPES` only for static semantic groupings, not as the sole solution for dynasty-sensitive distinctions.

## Bottom Line

The data supports category splitting.

The best immediate interpretation is:

- `ADMIN_CAT_TYPES` is useful for static semantic grouping
- dynasty-scoped splitting is still needed for broad historical categories
- `州`, `道`, and `府` are the strongest first targets

In short, a two-layer approach is preferable:

- preserve original category labels
- add derived dynasty-scoped analytical categories on top
