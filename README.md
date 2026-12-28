<h1 align="center">Celeste Opus TAS</h1>

<p align="center">
  Celeste 100% (1:08:36.958, -273 novel frames), Sub-21:20 Any% (21:19.811, -21 frames), and 24 chapter improvements, found by Opus 5.6
</p>

<p align="center">
  <img src="docs/7c-preview.png" width="420" alt="Celeste 7C Minimum Dashes: standing TAS WR on top vs Opus 5.6 TAS on bottom finishing 1.63 seconds earlier">
</p>

## Results

Every file was played end-to-end in a licensed Steam copy of Celeste 1.4.0.0 (`Everest 6771`, `CelesteTAS 3.47.1`) with the CelesteTAS sync checker.

### Standard (`VampireFlower/CelesteTAS @ a78f65e` / `5d91730`)

Full-game `0 - 100%.tas` drops from `1:08:41.718 (242,454)` at `a78f65e` (`1:08:41.599 / 242,447` at upstream HEAD `5d91730`) to **`1:08:36.958 (242,174)`** (**-273 novel frames / -4.641s** under `5d91730`, **-280 frames / -4.760s** vs `a78f65e`, verified from a new save file with all 176 berries, 24 hearts, 8 cassettes, and 27 completed sides matching the baseline save ID-for-ID).

Full-game `0 - Any%.tas` drops from `21:20.168 (75,304)` to **`21:19.811 (75,283)`** (**-21 frames / -0.357s**, completing from a new save file to `OuiJournal`).

| Run | Standing WR | New | Saved | File | Where |
|---|---|---|---|---|---|
| **100%** | `1:08:41.599(242447)`* | **`1:08:36.958(242174)`** | **-273f novel** (-4.641s) | [`0 - 100%.tas`](tas/standard/hundred_percent_overlay/0%20-%20100%25.tas) | Core `8AC d-11` cassette cutscene death-cancel (-156f) + 15 other chapters (-117f) |
| **Any%** | `21:20.168(75304)` | **`21:19.811(75283)`** | **-21f** (-0.357s) | [`0 - Any%.tas`](tas/standard/any_percent_overlay/0%20-%20Any%25.tas) | 3A -1f, 4A -1f, 5B -12f, 6AC -1f, 6B -5f, 7A -1f |
| **3A** | `3:13.239(11367)` | **`3:13.222(11366)`** | **-1f** (-0.017s) | [`3A.tas`](tas/standard/3A.tas) | room 08-c |
| **4A** | `1:46.318(6254)` | **`1:46.301(6253)`** | **-1f** (-0.017s) | [`4A.tas`](tas/standard/4A.tas) | rooms a-04, a-05 |
| **5B** | `1:39.093(5829)` | **`1:38.889(5817)`** | **-12f** (-0.204s) | [`5B.tas`](tas/standard/5B.tas) | rooms c-01, c-02 |
| **6A** | `4:29.535(15855)` | **`4:29.433(15849)`** | **-6f** (-0.102s) | [`6A.tas`](tas/standard/6A.tas) | rooms 02b, 11, 20, b-02 |
| **6B** | `3:13.953(11409)` | **`3:13.868(11404)`** | **-5f** (-0.085s) | [`6B.tas`](tas/standard/6B.tas) | b-03 -1, b-05 -1, c-01/c-02 -1, d-02 -2 |
| **7A** | `6:37.545(23385)` | **`6:37.528(23384)`** | **-1f** (-0.017s) | [`7A.tas`](tas/standard/7A.tas) | room g-01 |

\*`100%` starts from `a78f65e` (`242,454`) and merges upstream `5d91730` (`8B` -7f, credited to upstream and excluded from the -273f novel count).

<details>
<summary>All 17 chapters improved in 100% (-280f vs a78f65e, -273f novel vs 5d91730)</summary>

| File | Saved vs `a78f65e` | Notes |
|---|---|---|
| [`8AC.tas`](tas/standard/hundred_percent_overlay/8AC.tas) | **-156f** (-2.652s) | `d-11`: room-entry save-and-quit resets update order, touching cassette on exact ceiling-lava death tick registers cassette without playing its ~320f cutscene |
| [`7B.tas`](tas/standard/hundred_percent_overlay/7B.tas) | **-24f** (-0.408s) | `b-00`/`b-01`, `c-02`/`c-03`, `d-00`/`d-01`/`d-02`/`d-03`, `f-00`/`f-03`, `g-00`/`g-01`/`g-02` |
| [`7SHC.tas`](tas/standard/hundred_percent_overlay/7SHC.tas) | **-19f** (-0.323s) | `b-03`..`b-08`, `c-05`, `c-06b`/`c-06c`, `c-07`/`c-07b`, `d-01c`..`d-03`, `d-08`/`d-10`/`d-10b`, `e-00`/`e-01`, `f-00`, `g-01` |
| [`4SHC.tas`](tas/standard/hundred_percent_overlay/4SHC.tas) | **-13f** (-0.221s) | `a-02`..`a-05`, `b-00` (2nd visit), `b-02`, `b-08`/`c-00`/`c-01`, `c-05`, `d-04`..`d-07` |
| [`5B.tas`](tas/standard/hundred_percent_overlay/5B.tas) | **-13f** (-0.221s) | `c-01`, `c-02` |
| [`8B.tas`](tas/standard/hundred_percent_overlay/8B.tas) | **-10f** (-0.170s) | includes upstream `5d91730` (-7f, not counted as novel) + `c-01`/`c-02` (-3f) |
| [`9S.tas`](tas/standard/hundred_percent_overlay/9S.tas) | **-8f** (-0.136s) | Farewell post-gate: `j-16` -1, `j-19` (Moon Berry) -7 |
| [`6HC.tas`](tas/standard/hundred_percent_overlay/6HC.tas) | **-6f** (-0.102s) | rooms `02b`, `20`, `b-00`/`b-01`, spinner wait |
| [`6B.tas`](tas/standard/hundred_percent_overlay/6B.tas) | **-6f** (-0.102s) | `b-03`, `b-05`, `c-01`/`c-02`, `d-02` |
| [`8S.tas`](tas/standard/hundred_percent_overlay/8S.tas) | **-5f** (-0.085s) | `b-07b`, `d-02`, `d-06` |
| [`5SHC.tas`](tas/standard/hundred_percent_overlay/5SHC.tas) | **-4f** (-0.068s) | `a-07` earlier map quit, `a-13`..`a-06`, `b-03`/`b-02` |
| [`2SHC.tas`](tas/standard/hundred_percent_overlay/2SHC.tas) | **-4f** (-0.068s) | rooms `3`/`4`, `9b`..`10` |
| [`8C.tas`](tas/standard/hundred_percent_overlay/8C.tas) | **-3f** (-0.051s) | room `01` |
| [`3SHC.tas`](tas/standard/hundred_percent_overlay/3SHC.tas) | **-3f** (-0.051s) | `10-d`, `10-y`, `11-x`..`10-z` |
| [`4B.tas`](tas/standard/hundred_percent_overlay/4B.tas) | **-3f** (-0.051s) | `a-03`, `c-00` |
| [`2B.tas`](tas/standard/hundred_percent_overlay/2B.tas) | **-2f** (-0.034s) | rooms `03`/`04`, `06` |
| [`1SH0.tas`](tas/standard/hundred_percent_overlay/1SH0.tas) | **-1f** (-0.017s) | room `8` |

</details>

`Any%` combines `3A` (-1f), `4A` (-1f), `5B` (-12f), `6AC`/`6HC` (-1f), `6B` (-5f), and `7A` (-1f). `6A` (-6f) is a standalone chapter improvement (`Any%` takes the `6B` cassette route instead of finishing `6A`).

### Minimum Dashes, Restricted (`Cr33pyCat/celeste-dashless @ 957be79`)

18 chapters improved, **590 frames (10.03s)** saved across them. Biggest gains:

| Chapter | Standing WR | New | Saved | File | Standing credit |
|---|---|---|---|---|---|
| **7A** | `10:45.830(37990)` | **`10:43.705(37865)`** | **-125f** (-2.12s) | [`D7A_R.tas`](tas/min_dashes/D7A_R.tas) | deliciousandnutritious (2026-10-13) |
| **7C** | `0:46.342(2726)` | **`0:44.710(2630)`** | **-96f** (-1.63s) | [`D7C_R.tas`](tas/min_dashes/D7C_R.tas) | xksb_p (2026-11-07) |
| **7B** | `6:33.550(23150)` | **`6:32.088(23064)`** | **-86f** (-1.46s) | [`D7B_R.tas`](tas/min_dashes/D7B_R.tas) | Snow (2026-10-26) |
| **4B** | `3:11.233(11249)` | **`3:10.077(11181)`** | **-68f** (-1.16s) | [`D4B_R.tas`](tas/min_dashes/D4B_R.tas) | RichConnerGMN (2026-10-31) |
| **3B** | `2:30.858(8874)` | **`2:29.974(8822)`** | **-52f** (-0.88s) | [`D3B_R.tas`](tas/min_dashes/D3B_R.tas) | RichConnerGMN (2026-10-30) |

<details>
<summary>All 18 Minimum Dashes chapters</summary>

| Chapter | Standing WR | New | Saved | File | Upstream commit |
|---|---|---|---|---|---|
| **1B** | `1:32.854(5462)` | **`1:32.735(5455)`** | **-7f** (-0.119s) | [`D1B_R_SR_U.tas`](tas/min_dashes/D1B_R_SR_U.tas) | `b840cbb` (exopta, 2026-03-22) |
| **1C** | `0:24.990(1470)` | **`0:24.905(1465)`** | **-5f** (-0.085s) | [`D1C_R_SR_U.tas`](tas/min_dashes/D1C_R_SR_U.tas) | `b03cb15` (RichConnerGMN, 2026-07-04) |
| **2A** | `2:29.736(8808)` | **`2:29.702(8806)`** | **-2f** (-0.034s) | [`D2A_R_SR_U.tas`](tas/min_dashes/D2A_R_SR_U.tas) | `4c5e3ab` (xksb_p, 2026-06-07) |
| **2B** | `1:38.753(5809)` | **`1:38.736(5808)`** | **-1f** (-0.017s) | [`D2B_R_SR_U.tas`](tas/min_dashes/D2B_R_SR_U.tas) | `815e6cc` (exopta, 2026-03-22) |
| **2C** | `0:21.760(1280)` | **`0:21.709(1277)`** | **-3f** (-0.051s) | [`D2C_R_SR_U.tas`](tas/min_dashes/D2C_R_SR_U.tas) | `8c4f5b2` (RichConnerGMN, 2026-07-04) |
| **3A** | `5:52.410(20730)` | **`5:51.866(20698)`** | **-32f** (-0.544s) | [`D3A_R.tas`](tas/min_dashes/D3A_R.tas) | `f3c023d` (xksb_p, 2026-11-01) |
| **3B** | `2:30.858(8874)` | **`2:29.974(8822)`** | **-52f** (-0.884s) | [`D3B_R.tas`](tas/min_dashes/D3B_R.tas) | `73f42aa` (RichConnerGMN, 2026-10-30) |
| **3C** | `0:33.524(1972)` | **`0:33.422(1966)`** | **-6f** (-0.102s) | [`D3C_R_SR_U.tas`](tas/min_dashes/D3C_R_SR_U.tas) | `796328c` (xksb_p, 2026-11-08) |
| **4A** | `3:51.574(13622)` | **`3:51.115(13595)`** | **-27f** (-0.459s) | [`D4A_R.tas`](tas/min_dashes/D4A_R.tas) | `caed3d9` (RichConnerGMN, 2026-08-12) |
| **4B** | `3:11.233(11249)` | **`3:10.077(11181)`** | **-68f** (-1.156s) | [`D4B_R.tas`](tas/min_dashes/D4B_R.tas) | `772c1e5` (RichConnerGMN, 2026-10-31) |
| **4C** | `0:31.501(1853)` | **`0:31.382(1846)`** | **-7f** (-0.119s) | [`D4C_R.tas`](tas/min_dashes/D4C_R.tas) | `2c8d204` (Cr33pyCat, 2026-08-09) |
| **5C** | `0:21.063(1239)` | **`0:20.978(1234)`** | **-5f** (-0.085s) | [`D5C_R.tas`](tas/min_dashes/D5C_R.tas) | `3aed481` (Snow, 2026-08-09) |
| **6A** | `7:15.540(25620)` | **`7:14.775(25575)`** | **-45f** (-0.765s) | [`D6A_R.tas`](tas/min_dashes/D6A_R.tas) | `b8721e8` (RichConnerGMN, 2026-09-27) |
| **6B** | `4:18.825(15225)` | **`4:18.451(15203)`** | **-22f** (-0.374s) | [`D6B_R.tas`](tas/min_dashes/D6B_R.tas) | `8346792` (xksb_p, 2026-10-31) |
| **6C** | `0:31.331(1843)` | **`0:31.314(1842)`** | **-1f** (-0.017s) | [`D6C_R.tas`](tas/min_dashes/D6C_R.tas) | `fb9dd42` (RichConnerGMN, 2026-07-04) |
| **7A** | `10:45.830(37990)` | **`10:43.705(37865)`** | **-125f** (-2.125s) | [`D7A_R.tas`](tas/min_dashes/D7A_R.tas) | `ce1c335` (deliciousandnutritious, 2026-10-13) |
| **7B** | `6:33.550(23150)` | **`6:32.088(23064)`** | **-86f** (-1.462s) | [`D7B_R.tas`](tas/min_dashes/D7B_R.tas) | `0ba8777` (Snow, 2026-10-26) |
| **7C** | `0:46.342(2726)` | **`0:44.710(2630)`** | **-96f** (-1.632s) | [`D7C_R.tas`](tas/min_dashes/D7C_R.tas) | `58a9228` (xksb_p, 2026-11-07) |

</details>

## What these are

- **Built on community routes:** Each file starts from the public community TAS file listed above and optimizes specific rooms using automated C++ search written and run by Opus 5.6. Original authors are credited per file, and unified diffs against upstream live in [`tas/standard/diffs/`](tas/standard/diffs), [`tas/standard/diffs_100pct/`](tas/standard/diffs_100pct), and [`tas/min_dashes/diffs/`](tas/min_dashes/diffs).
- **Legal inputs only:** No ACE, no RAM edits, zero opposite-direction inputs (`L+R` or `U+D`) across every modified file, zero added pauses (`S`) or `SaveAndQuitReenter` commands on Minimum Dashes, and identical in-game dash counts on every Minimum Dashes chapter. The `100%` run uses legal vanilla movement and save-and-quit mechanics (including a new cutscene death-cancel in Core `d-11`).
- **Unreviewed:** Sync-checked locally in Steam Celeste 1.4.0.0 against `VampireFlower/CelesteTAS @ a78f65e` (`9fb92c6`, 2026-12-23; `8B` rebased to `5d91730` for `100%`) and `Cr33pyCat/celeste-dashless @ 957be79`, not yet submitted to or reviewed by community verifiers.

## Verify

1. Install Celeste 1.4.0.0, Everest 6771, and CelesteTAS 3.47.1.
2. For full-game `100%` (`1:08:36.958`), check out `VampireFlower/CelesteTAS` at `a78f65e19025c57ed31089fdfc2025b38dc17524`, copy the 25 files from [`tas/standard/hundred_percent_overlay/`](tas/standard/hundred_percent_overlay) into the repo root (or apply [`tas/standard/diffs_100pct/`](tas/standard/diffs_100pct)), and run `0 - 100%.tas`. (Other category files in that checkout, such as `0 - All Chapters.tas` or `0 - Bny%.tas`, are not updated.)
3. For full-game `Any%` (`21:19.811`), check out `VampireFlower/CelesteTAS` at `a78f65e19025c57ed31089fdfc2025b38dc17524`, copy the nine files from [`tas/standard/any_percent_overlay/`](tas/standard/any_percent_overlay) into the repo root (or apply [`tas/standard/diffs/`](tas/standard/diffs)), and run `0 - Any%.tas` to `OuiJournal`.
4. For any standalone chapter (`tas/standard/3A.tas`, `4A.tas`, `6A.tas`, `6B.tas`, `7A.tas`, or anything in `tas/min_dashes/`), load the `.tas` file directly in CelesteTAS. (`5B.tas` uses `SaveAndQuitReenter` and should be run inside a full-game bundle.)

Check file integrity:

```sh
shasum -a 256 -c verification/SHA256SUMS.txt
```

<details>
<summary>Verification logs &amp; notes</summary>

- [`verification/sync_100pct_242174.json`](verification/sync_100pct_242174.json): full-game `0 - 100%.tas` sync check at `1:08:36.958 (242,174)` returning `status: "success"`.
- [`verification/sync_100pct_wrongtime_control.json`](verification/sync_100pct_wrongtime_control.json): negative control where the sync checker rejected a falsified `FileTime` (`1:08:36.975 / 242,175`) with `wrongTime` and reported `1:08:36.958 (242,174)`.
- [`verification/100pct_save_and_legality.txt`](verification/100pct_save_and_legality.txt): exact save-file collectible check (`176` berries, `24` hearts, `8` cassettes, `27` sides, `same collectibles as the reference: True`) and full 61-file legality audit (`problems: 0`, zero opposite-direction frames).
- [`verification/sync_anypct_75283.json`](verification/sync_anypct_75283.json): full-game `0 - Any%.tas` sync check at `21:19.811 (75,283)` returning `status: "success"` at `OuiJournal`.
- [`verification/sync_anypct_wrongtime_control.json`](verification/sync_anypct_wrongtime_control.json): negative control where the sync checker rejected a stale `FileTime` (`21:20.100`) and reported the measured in-game time.
- [`verification/sync_celeste_mega.json`](verification/sync_celeste_mega.json): single Steam sync-check pass covering `6A` (-6f) and 17 of 18 Minimum Dashes chapters (`status: "success"`) plus `control_6A_old_time.tas` (`wrongTime`).
- [`verification/sync_d2a_standalone.log`](verification/sync_d2a_standalone.log): `D2A_R_SR_U.tas` aborted mid-batch on `SaveAndQuitReenter` when run sequentially after `1C`, and passed `success [AreaComplete]` standalone.
- [`verification/audit_report.json`](verification/audit_report.json): automated check of times and opposite-direction inputs across all published files.

</details>
