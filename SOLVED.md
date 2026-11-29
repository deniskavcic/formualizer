# Solved fork (`solved-grid-v3`)

This file is ours. Upstream does not have it. It lists every intentional
divergence from Formualizer `main`, and why grid-v3 needs it. Update it in the
same commit as a fork change.

Upstream base: `0a18b167` (v0.15.0, 2026-11-22). Everything below was carried
through that merge; our earlier commits are in the branch history.

Audit after a sync:

```bash
git diff v0.15.0 --stat -- crates
git grep -n INFObySolved
```

Every hunk we add to an upstream file is marked `// INFObySolved:` and points
at the grid-v3 module that needs it. With the `wide-rows` feature off, the
default layout matches upstream.

## Wide rows

`formualizer-common` feature `wide-rows` (off by default). Grid-v3 turns it on.
Excel's 20-bit row field becomes 32 bits: 4,294,967,296 rows by 16,384 columns.
`u32::MAX` stays reserved, so the last usable row is `u32::MAX - 1`
(`packing::GRID_ROW_MAX` in `formualizer-common/src/coord.rs`). Grid-v3 still
caps a sheet at 10,000,000 rows; the packing is what makes that possible.

The authority, address packing, spill guards, and `OFFSET` all derive their
limits from that module instead of restating Excel's widths. Under
`wide-rows`, `OFFSET` resolves out to the gated grid edge instead of `#REF!`
at Excel's 1,048,576 rows. The default layout is unchanged.

A row bound that does not fit the authority's 30-bit packed form widens to the
open grid edge (`engine/authority/extract.rs`). It can over-approximate a
dependency. It does not drop one. Our tests for this live in
`engine/authority/tests/wide_rows/` and `wide_rows_order.rs`, with a two-line
hook left in each upstream test module.

### Row limits added upstream in 0.11-0.15

Upstream's newer code restates Excel's height. Each site below follows the fork
instead, and the default layout still gets upstream's values. Grid-v3's tests
for them are in `server/rust/tests/wide_rows.rs`.

- `formualizer-parse/src/tokenizer.rs`, `is_a1_range_end`: the row limit and its
  digit count come from `GRID_ROW_MAX`. Otherwise `A1:A2000000` parses as two
  cells joined by `:`, depends only on those two cells, and goes stale when a
  cell inside it changes. The parse crate has no `wide-rows` feature of its own;
  it reads the limit from `formualizer-common`.
- `formualizer-eval/src/interpreter.rs`, open-ended `@`: `SHEET_ROWS` comes from
  `GRID_ROW_MAX`. Otherwise `=@A:A` past Excel's height returns `#VALUE!`.
- `formualizer-eval/src/builtins/stats/mod.rs`, `open_range_frame`: paired
  statistics (CORREL, SLOPE and the rest) size `A:A` by `eval.max_open_ended_rows`
  through a new `EvaluationContext::max_open_ended_rows` (`traits.rs`, with the
  `Engine`, `DynamicRefCollector` and `RecordingContext` impls). Otherwise
  `=CORREL(A:A,B1:B2000000)` returns `#N/A`. The value is per workbook and set at
  creation or hydrate, so a sheet grown past it reads short until the next
  hydrate. Other evaluation contexts keep upstream's 1,048,576.
- `formualizer-eval/src/engine/eval.rs`, `check_insert_room`: the sum is widened
  to `u64`. Under `wide-rows` the limit is `u32::MAX`, so upstream's saturating
  sum never exceeds it and an insert could push content off the last row without
  being refused. The 10,000,000-row product cap cannot reach this; `wide-rows`
  still claims the full range. Upstream's
  `engine/tests/insert_at_grid_edge.rs` takes its last row from the packing and
  expects `=SUM(A3:A)` there, because a range ending on the last row prints as
  open.
- Known and unpatched: `formualizer-eval/src/builtins/math/criteria_aggregates.rs`,
  `count_argument_equalities` (reached through `eval_if_family`, line 283, at
  line 351; the limit is at line 124 in `resolve_count_argument`; the blank
  count lives at lines 256-274) still counts blanks against
  Excel's 1,048,576 rows. It only matters for COUNTIF with an array criterion
  over an open column past Excel height, so the fork leaves upstream's value.

## Checkpoint hydrate

Two constructors on the Arrow store, both in
`formualizer-eval/src/arrow_store/mod.rs`, used by
`server/rust/src/sheet/persist`:

- `ColumnChunk::from_lanes` builds a compacted chunk from lane arrays.
- `ArrowSheet::from_prebuilt` rebuilds a sheet from those chunks.

Both start the overlays and the merged-lane cache empty, the same way an
upstream chunk does.

## Undo and structural edits

`b61c9ccc`, for grid-v3 undo:

- `ReferenceContext` and `ReferenceAdjuster::adjust_ast_if_changed_in_context`
  are `pub` instead of `pub(crate)` (`engine/graph/editor/reference_adjuster.rs`).
  Undo rebasing calls them from `server/rust/src/sheet/undo/rebase.rs`. The
  adjustment itself is unchanged.
- A deleted formula vertex is not written into the live cell map
  (`engine/graph/editor/vertex_editor.rs`). Otherwise a formula removed by a
  structural edit can reappear on a live cell. Covered by
  `server/rust/tests/structural.rs`.

## Appended columns stay unmaterialized

`ArrowSheet::insert_columns` (`crates/formualizer-eval/src/arrow_store/mod.rs`)
no longer copies column 0's chunk heights when it appends at the end of a
dense sheet. A grid-v3 write far to the right of the dense seed columns used
to give every new column a full-height empty chunk: 1045 MiB RSS at 65,536
rows, about 30.5 GiB extrapolated at 2,000,000 rows (measured by
`bench_max_bounds_in_memory` in `server/rust/tests/wide_rows.rs`). Appended
columns now start with no chunks; missing chunks already read as empty, and
`ensure_column_chunk_mut` materializes one chunk on the first write. Covered by
`appended_columns_stay_unmaterialized_until_written` in the same file.

An insert before an existing column on a dense-aligned sheet still copies the
chunk heights, and the empty-sheet arm is unchanged. After an append the sheet
is no longer dense-aligned (the new columns have no chunks), so later inserts
take upstream's sparse arm and stay unmaterialized too. Upstream's
`column_insert_delete_retains_chunk_alignment` and
`multiple_adjacent_column_ops_alignment` still pass.

Upstream check, 2026-11-25: v0.15.0 `0a18b167` has no fix; `insert_columns` is
unchanged since `7ec3b5f1` (v0.13.0 `dfd2f964` was checked on 2026-11-03).

## Empty columns skipped in numeric sums

`add_number_columns` (`crates/formualizer-eval/src/builtins/math/aggregate.rs`),
which SUM, AVERAGE and the SUMIFS family call once per row chunk, now drops
all-null columns before adding. Grid-v3 selection stats
(`server/rust/src/sheet/actor/stats.rs`, measured by
`server/rust/benches/stats.rs`) need this: `range_stats` over 100k x 5000 was
9-11x slower on 0.13, because 4,988 of the 5,000 columns are empty and the
row-major loop still checked every one of them on every row. With the patch,
measured same-load against 0.10.1 (2026-11-23), it is 437-576 ms vs 378-418 ms
(1.2-1.4x), down from 9-11x.

On v0.15.0 (2026-11-25, grid-v3 0.15 upgrade plan, B1) the same bench with the
patch in place runs in 1.37 ms, against 399 ms for 0.13 with the patch
(interleaved, same load). The patch was not re-measured reverted on 0.15, so
whether upstream's faster path alone covers the empty columns is unknown;
measure that before the next sync and drop this divergence if it does.

An all-null column adds only +0. The accumulator starts at +0 and cannot become
-0, so dropping it changes nothing. Adding +0 changes a total only when it is
-0, and under round-to-nearest a sum that starts at +0 never reaches -0. All
three callers (SUM, AVERAGE, `criteria_aggregates.rs`) start at `0.0`. The remaining columns keep upstream's
row-then-column order (`NumericProfile::ExcelCompatible`), and a single
remaining column takes upstream's sequential single-column loop. The kept
columns go into a 16-slot `SmallVec`, so there is no heap allocation unless more
than 16 columns hold data. Covered by `tests_add_number_columns` in the same
file: the results match a hand-written row-major sum bit for bit, and all-null
input leaves +0.0.

## Tall criteria masks are kept for one *IFS call

`crates/formualizer-eval/src/builtins/math/criteria_aggregates.rs` adds
`CRITERIA_MASK_TALL_MEMO_BYTES` (16 MiB), `CRITERIA_MASK_TALL_MIN_BYTES` (16 KiB)
and `CriteriaMaskMemo::tall_bytes`. In `get_or_build`, a mask that misses the
1 MiB per-call budget but is over the floor is now kept in the same map and
charged to `tall_bytes`. Upstream returned such a mask and dropped it (#419 and
#431 did that on purpose), so the chunk loop in `eval_if_core` rebuilt it for
every row chunk: quadratic in rows.

Grid-v3 hits this on whole-column *IFS recalc (`server/rust/src/sheet/actor/poison.rs`)
on sheets up to `MAX_SHEET_ROWS = 10,000,000` (`server/rust/src/config.rs`).
Regression test: `server/rust/tests/criteria_mask_scale.rs`. Fork tests:
`tests_tall_criteria_masks` in the same file, plus a one-line edit to upstream's
`criteria_mask_memo_is_lazy_and_bounded` (it removes the retained oversized mask
before measuring the 1 MiB table).

Why 16 MiB: it matches upstream's cross-formula `criteria_mask_cache::MAX_BYTES`.
A mask is rows/8 bytes: 1.25 MB at 10M rows, 2.5 MB at 20M. The budget holds 13
full-height criteria at 10M, 6 at 20M, or one mask up to about 134M rows, per
call, and is freed on return. Why a 16 KiB floor: masks up to about 126k rows
are cheap to rebuild and stay on upstream's path, which bounds thousands of tiny
wide-COUNTIF masks. Masks that fit 1 MiB behave as upstream.

Ceiling: past 16 MiB the extra masks rebuild per chunk, quadratic as upstream.
Upgrade path: raise the constant or make it an `EvalConfig` budget. Delete this
entry and the hunk when upstream retains tall masks.

Upstream check, 2026-11-29: v0.16.0 `2b5cbc36` has the block identical. No
upstream PR (user decision).

Before (0.15 fork, release, 32,768-row chunks): 10M rows 1 text criterion 12.5 s,
2 criteria 17.3 s; 20M rows 51 s / 74 s; 8M rows with 2 criteria 3.8 s; COUNTIFS
10M 13.7 s; SUMIF 10M 12.4 s. Regression test unpatched (debug, 400k rows,
1,024-row chunks, 8 vs 22 criteria): t_ref 293 ms, t_over 27.05 s, ratio 92.2.

After (patched, same harness and machine, 2026-11-29; first formula / a second
formula that reuses the lowercased text): 10M rows 1 text criterion 358 / 249 ms,
2 criteria 544 / 94 ms; 20M rows 680 / 182 ms and 1,150 / 253 ms; 8M rows with
2 criteria 423 / 75 ms; COUNTIFS 10M 259 / 47 ms (2 criteria 493 / 66 ms); SUMIF
10M 289 / 74 ms. One run each; every value matched a plain loop. Regression test
patched (debug): t_ref 294 ms, t_over 752 ms, ratio 2.6.
