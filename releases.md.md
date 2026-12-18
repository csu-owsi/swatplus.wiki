# CSU-OWSI/swatplus (formerly odav/swatplus) — Source and Reference-Data Changes by Release

**Releases 61.0.2.60-odav through 61.0.2.112-odav**

| | |
|---|---|
| Repository | `github.com/CSU-OWSI/swatplus` (moved from `github.com/odav/swatplus`; tags keep the `-odav` suffix) |
| Range | `61.0.2.60-odav` (2025-10-14) … `61.0.2.112-odav` (2026-12-18) |
| Releases covered | 55 (`.60`, the `.60.1`/`.60.2` hotfixes, `.61`–`.112`) |
| Pull requests | 114 CSU-OWSI PRs (#75–#159, #161–#177, #183–#186, #188–#190 and #192–#197; #91, #160, #178–#182, #187 and #191 never reached `main`), plus 121 swat-model/swatplus PRs that reached `main` through syncs (59 to `.106`, 37 in `.107`, 19 in `.108`, none in `.109` or `.110`, 6 in `.111`, none in `.112`), four direct swat-model `dev` commits in `.107` and one in `.112` |
| History | `main` was rebuilt on swat-model `dev` before `.107` (swat-model PR #380). Tags `.60`–`.106` are unchanged, but `.91`–`.106` are no longer ancestors of `main`. See §4 `.107` |
| Scope | `src/` and `refdata/` (named `data/` before `.61`) only |
| Compiled | 2026-12-18 (`.112` section; `.111` compiled 2026-12-17; `.110` compiled 2026-12-14; `.109` compiled 2026-12-11; `.108` compiled 2026-12-10; `.60`–`.107` compiled 2026-12-04; `.60`–`.106` compiled 2026-10-05; `.90`–`.105` first compiled 2026-09-04) |

**Two numbering spaces.** "PR #n" with no qualifier is a CSU-OWSI (ex-odav) pull request.
Pull requests from `github.com/swat-model/swatplus` are always written "swat-model PR #n" or
"swat-model #n" and linked there. The two ranges overlap (both have a #130–#161), so the
qualifier matters.

**Branch names.** From `.107` (PR #162) on, each CSU-OWSI PR is followed by the branch it came
from in backticks, e.g. PR #173 / #176 (`fix_soil_zmx`). A paired PR (contributor PR into a
CSU-OWSI branch, then that branch into `main`) uses the same branch name for both. Earlier PRs
all came from `fgeter:main`, so they carry no branch name.

**`cswat` numbering changed twice in this range.** Each release section uses the numbering that
was live at that release. The `codes.bsn` key is `carbon`; the code variable is `bsn_cc%cswat`.

| Releases | `carbon = 0` | `carbon = 1` | `carbon = 2` | `carbon = 3` |
|---|---|---|---|---|
| `.60`–`.69` | static | C-FARM partial stub (fertilizer, manure, grazing, burn blocks; no decomposition) | CENTURY (original port) | — |
| `.70`–`.78` | static | C-FARM stub | CENTURY (original port) | **CSU CENTURY** (new at `.70`) |
| `.79`–`.105` | static | **CSU CENTURY** (was 3) | silently no carbon model | silently no carbon model |
| `.106`–`.112` | static | C-FARM, reserved, silently no carbon model | **CENTURY** (swat-model/dev numbering) | — |

A deck that does not change `carbon` across `.79` or `.106` still runs to completion, with no
error message, but without the carbon model it was written for. See §3.A.

**"Still present at `.106`"** in the release sections and §2 is as written for the `.60`–`.106`
edition of this document. §4 `.107`, part 6, gives the status of each of those defects at `.107`.

---

## 1. Summary

| Release | Date | PRs | src files | src ±| refdata files | refdata ± | Moves output | Headline |
|---|---|---|---|---|---|---|---|---|
| **[.112](#6102112-odav--2026-12-18)** | 2026-12-18 | #193–#197 | 18 | +324 / −215 | 2 | +2 / −2 | Code | **Aeration stress scaled by root-zone soil temperature; opt-in `thawed_gro` dormancy for cold annuals; Arnold's water-allocation and channel-erosion changes (with defects)** |
| **[.111](#6102111-odav--2026-12-17)** | 2026-12-17 | #188–#192 | 15 | +477 / −574 | 4 | +276 / −414 | Code + data | **`fertilizer.frt` `org_n` is urea-type N (no organic N/P double count); manure allocation works; `plants.plt` one 58-column layout, Osu_1hru plants load for the first time** |
| **[.110](#6102110-odav--2026-12-14)** | 2026-12-14 | #184–#186 | 2 | +35 / −5 | 0 | — | Code | **Leaf-area growth limited by the most limiting stress, not water alone; aeration stress from the root zone, layer by layer** |
| **[.109](#6102109-odav--2026-12-11)** | 2026-12-11 | #183 | 1 | +2 / −2 | 0 | — | Code | **Negative `days_mat` (heat units to maturity) honoured: such plants now grow; `pl_partition` divide-by-zero removed** |
| **[.108](#6102108-odav--2026-12-09)** | 2026-12-09 | #172–#177 | 59 | +1833 / −1341 | 0 | — | Code | **Root depth from `soils.sol dp_tot`; SWAT2012 water-uptake rules; gwflow heat transport; pesticide and pathogen indexing and output fixes** |
| **[.107](#6102107-odav--2026-12-04)** | 2026-12-04 | #162–#171 | 97 | +1997 / −919 | 5 | +343 / −335 | Code + data | **History rebuilt on swat-model dev; new C factor and plant partitioning (with defects); `plants.plt` 58-column layout; CENTURY manure N conserved** |
| **[.106](#6102106-odav--2026-09-29)** | 2026-09-29 | #161 | 127 | +4242 / −2590 | 51 (49 renamed) | +3 / −3 | Code + data | **swat-model dev sync: CENTURY becomes `carbon = 2`; `carbon = 1` silently runs nothing** |
| **[.105](#6102105-odav--2026-09-02)** | 2026-09-02 | #159 | 4 | +45 / −29 | 0 | — | Code | **Residue harvest targeted to one plant; residue creation below `bm_min` fixed** |
| **[.104](#6102104-odav--2026-09-02)** | 2026-09-02 | #158 | 4 | +45 / −8 | 0 | — | Code | **`soil%zmx` rooting-depth ratchet fixed** |
| **[.103](#6102103-odav--2026-08-31)** | 2026-08-31 | #157 | 3 | +217 / −3 | 1 | +6 / −0 | Code + data | **`soil_test.sol` reader restored** |
| **[.102](#6102102-odav--2026-08-28)** | 2026-08-28 | #156 | 2 | +10 / −6 | 0 | — | Code | **CENTURY nitrogen conservation restored** |
| **[.101](#6102101-odav--2026-08-20)** | 2026-08-20 | #155 | 44 | +4012 / −2829 | 17 | +93 / −84 | Code + data | **rel-62 merge; carbon input format replaced** |
| **[.100](#6102100-odav--2026-08-06)** | 2026-08-06 | #154 | 2 | +7 / −3 | 0 | — | Code | **Decision-table irrigation restored** |
| **[.99](#610299-odav--2026-07-31)** | 2026-07-31 | #151, #152, #153 | 19 | +172 / −77 | 0 | — | Code | **Three independent defect fixes** |
| **[.98](#610298-odav--2026-07-22)** | 2026-07-22 | #150 | 0 | — | 4 | +92 / −50 | **—** | Reference-data cleanup only |
| **[.97](#610297-odav--2026-07-20)** | 2026-07-20 | #149 | 36 | +420 / −491 | 58 | −59923 | Code | **Above/below-ground residue split** |
| **[.96](#610296-odav--2026-07-07)** | 2026-07-07 | #148 | 5 | +22 / −66 | 2 | +26 / −0 | Code | Grazing manure routed through `pl_manure` |
| **[.95](#610295-odav--2026-07-06)** | 2026-07-06 | #146, #147 | 10 | +67 / −12 | 0 | — | Code | **Non-lignin structural C was being added to a N field** |
| **[.94](#610294-odav--2026-07-03)** | 2026-07-03 | #145 | 1 | +1 / −1 | 0 | — | Code | **One line — first self-consistent Mathers release** |
| **[.93](#610293-odav--2026-07-02)** | 2026-07-02 | #139–#142, #144 | 6 | +62 / −49 | 49 | +21150 / −32 | Code + data | **Unit errors fixed**; IA-Clayton_Test_Case dataset added |
| **[.92](#610292-odav--2026-06-05)** | 2026-06-05 | #137, #138 | 1 | +44 / −28 | 1 | +10 / −2 | Code | **Mathers moved to passive pool; litter init 105% → 5%** |
| **[.91](#610291-odav--2026-05-28)** | 2026-05-28 | #136 | 3 | +22 / −23 | 2 | +3 / −3 | Code + data | **`frac_seq` dropped from every pool — not just a rename** |
| **[.90](#610290-odav--2026-05-22)** | 2026-05-22 | #135 | 3 | +40 / −7 | 1 | +8 / −1 | Code + data | **Mathers pool initialization introduced** (3 latent bugs) |
| **[.89](#610289-odav--2026-05-19)** | 2026-05-19 | #134 | 5 | +55 / −44 | 1 | +6 / −38 | Code | CENTURY `cs` cap 10 → 15; daily root-fraction refresh |
| **[.88](#610288-odav--2026-05-15)** | 2026-05-15 | #133 | 3 | +7 / −3 | 0 | — | Code | Biomix recovery restarts after freeze |
| **[.87](#610287-odav--2026-05-15)** | 2026-05-15 | #132 | 4 | +26 / −374 | 1 | +2 / −3 | Code | **`pl_manure` rate-squared structural C fixed** |
| **[.86](#610286-odav--2026-05-14)** | 2026-05-14 | #130, #131 | 77 | +854 / −810 | 0 | — | Code | **Non-lignin pool added; structural C rebuilt from lignin daily (until .93)** |
| **[.85](#610285-odav--2026-05-11)** | 2026-05-11 | #129 | 2 | +79 / −77 | 1 | +1 / −1 | — | N/P pool diagnostic output selection |
| **[.84](#610284-odav--2026-05-08)** | 2026-05-08 | #125–#128 | 89 | +9168 / −5292 | 9 | +1131 / −25 | Code + data | **swat-model sync (gwflow, channel temp) + CENTURY manure, consolidation, residue harvest** |
| **[.83](#610283-odav--2026-04-30)** | 2026-04-30 | #124 | 5 | +34 / −30 | 0 | — | Code | Biomix ramp capped at 30 days; `tmpf = 3` |
| **[.82](#610282-odav--2026-04-29)** | 2026-04-29 | #123 | 2 | +47 / −39 | 1 | +2 / −2 | Code | **Tillage factor decays daily with soil moisture** |
| **[.81](#610281-odav--2026-04-29)** | 2026-04-29 | #122 | 8 | +102 / −34 | 1 | +22 / −26 | Code + data | **Linear post-tillage biomix ramp; `tn`/`top`/`tx` honoured for the first time** |
| **[.80](#610280-odav--2026-04-27)** | 2026-04-27 | #121 | 4 | +41 / −18 | 0 | — | Code | Surface-residue N/P split made proportional; `exp_w` clamp |
| **[.79](#610279-odav--2026-04-24)** | 2026-04-24 | #119, #120 | 37 | +549 / −966 | 2 | +10 / −6 | Code + data | **`carbon` renumbered: CSU CENTURY 3 → 1; 2 and 3 silently run nothing; new USLE C factor** |
| **[.78](#610278-odav--2026-04-15)** | 2026-04-15 | #118 | 9 | +39 / −44 | 0 | — | Code | Debug line removed; title's surface-temperature trigger is comments only |
| **[.77](#610277-odav--2026-04-06)** | 2026-04-06 | #117 | 9 | +450 / −192 | 0 | — | Code | **New `mgt_biomix`; `cswat=2` reads an unallocated array** |
| **[.76](#610276-odav--2026-03-30)** | 2026-03-30 | #116 | 4 | +18 / −17 | 0 | — | Code | **`.75` repaired; `top` 35 → 30 forced on every CENTURY run; initial SOC doubled** |
| **[.75](#610275-odav--2026-03-27)** | 2026-03-27 | #114, #115 | 14 | +57 / −47 | 1 | +7 / −0 | Code + data | **Three tillage / residue defects ship (`tf` unset, stale `zz`, `rsd_tot` at kill)** |
| **[.74](#610274-odav--2026-03-18)** | 2026-03-18 | #110, #111 | 50 | +870 / −627 | 1 | +101 / −81 | Code + data | **Water-allocation / recall rewrite; decks without water allocation crash on day 1 until .84** |
| **[.73](#610273-odav--2026-03-06)** | 2026-03-06 | #109 | 15 | +160 / −112 | 0 | — | Code | `cswat=3` tillage routed to its own mixer; `snow_change` action |
| **[.72](#610272-odav--2026-03-04)** | 2026-03-04 | #108 | 2 | +24 / −4 | 0 | — | — | 300 mm total-carbon output column |
| **[.71](#610271-odav--2026-03-03)** | 2026-03-03 | #107 | 3 | +11 / −3 | 1 | +0 / −5 | — | Dead-store "uncomment" in `cbn_zhang2`; carbvar output |
| **[.70](#610270-odav--2026-02-27)** | 2026-02-27 | #105, #106 | 21 | +692 / −67 | 1 | +127 / −461 | — | **New carbon mode `cswat=3` (CSU CENTURY, above/below-ground lignin)** |
| **[.69](#610269-odav--2026-02-24)** | 2026-02-24 | #104 | 4 | +8 / −7 | 0 | — | Code | **Initial soil-carbon double-`cbn` defect from .67 fixed** |
| **[.68](#610268-odav--2026-02-20)** | 2026-02-20 | #103 | 3 | +15 / −12 | 3 | +4 / −5 | Code + data | Surface `rsd_tot` bookkeeping; Ames_sub1 HRU 2 management changed |
| **[.67](#610267-odav--2026-02-18)** | 2026-02-18 | #100–#102 | 26 | +779 / −409 | 0 | — | Code | **swat-model sync: initial soil C ×cbn/58; CENTURY nitrate dumped into ammonium** |
| **[.66](#610266-odav--2026-02-10)** | 2026-02-10 | #99 | 1 | +1 / −1 | 0 | — | — | `hru_ls` field width |
| **[.65](#610265-odav--2026-02-10)** | 2026-02-10 | #95–#98 | 11 | +50 / −48 | 0 | — | Code | **`cswat=0` soil-residue mineralization fixed (wrong since .61)** |
| **[.64](#610264-odav--2026-01-30)** | 2026-01-30 | #94 | 6 | +151 / −156 | 1 | +11 / −5 | Code + data | **Soil-test input rewritten (old decks abort); CENTURY surface residue stops decomposing** |
| **[.63](#610263-odav--2026-01-28)** | 2026-01-28 | #92, #93 | 7 | +94 / −59 | 0 | — | Code | **Kill / tuber harvest act on the first growing plant, not the scheduled one** |
| **[.62](#610262-odav--2026-01-23)** | 2026-01-23 | #89, #90 | 2 | +53 / −23 | 0 | — | — | Divide-by-zero guard in `cbn_rsd_decomp`; dormant `table_reader` |
| **[.61](#610261-odav--2026-01-21)** | 2026-01-21 | #76–#88 | 381 | +5326 / −6148 | 240 (237 renamed) | +6 / −4360 | Code + data | **`data/` → `refdata/`; swat-model per-plant residue ships N-fabricating defects; `.wro` format break** |
| **[.60.2](#6102602-odav--2026-03-23)** | 2026-03-23 | #113 | 2 | +3 / −3 | 0 | — | Code | **Hotfix branch: soil-test carbon was scaled against sand** |
| **[.60.1](#6102601-odav--2026-03-23)** | 2026-03-23 | #112 | 1 | +8 / −3 | 0 | — | — | Hotfix branch: organic-pool mass initialized from SOM, not whole soil |
| **[.60](#610260-odav--2025-10-14)** | 2025-10-14 | #75 | 3 | +319 / −268 | 0 | — | — | Begin-of-simulation soil-property output; `carbon` column silently % → kg C/ha |

**Moves output** separates the two independent reasons a run can change. **Code** — a
`src/` change alters results for *any* deck meeting the stated condition, including yours.
**Data** — a `refdata/` change alters the *inputs* of a shipped fixture, so that fixture's
results and regression baselines move even under identical code, while your own decks are
untouched. A **—** means neither: output files, logging, formatting, comments, or a new mode no
deck selects (`.60`, `.60.1`, `.62`, `.66`, `.70`–`.72`, `.85`, `.98`). Section 2 gives both in
full; §2.2 flags fixture retunes (`.61`, `.64`, `.74`, `.79`, `.84`, `.93`) that the
`refdata ±` counts hide.

`.107` has no executables attached (§4). Releases are listed newest first; each version links to its section in §2. `.60.1` and `.60.2` were published on 2026-03-23, between
`.74` and `.75`, from a hotfix branch (`60b`) cut from `.60`. No later tag contains them; their
fixes reached `main` independently (§4).

---

## 2. What moves model output — and why

Two independent mechanisms, and some releases carry both.

**Code** — a `src/` change alters results for *any* deck that meets the stated condition,
including decks you maintain yourself. §2.1.

**Reference data** — a `refdata/` change alters the *inputs* of a shipped fixture, so that
fixture's results and its regression baselines move even under byte-identical code. Your
own decks are untouched by these. §2.2.

The distinction matters when a fixture comparison comes out different and you need to know
whether the model changed or the deck did. It also matters in the other direction: a
`refdata/` line count says nothing about whether anything in it is read. Of the 27
releases in this range that touch `refdata/`, 16 change an input the model actually
consumes.

### 2.1 Source changes that move output

`cswat` values are in the numbering live at that release (see the table at the top).
"swat-model #n" rows arrived through a sync, usually inside the CSU PR named with it.

| Release | PR | Affected datasets | Effect |
|---|---|---|---|
| [.112](#6102112-odav--2026-12-18) | #195 `fix_aeration_soil_temp` | Decks with crops under aeration stress | Aeration stress × 1 − 1/(1 + exp((T − 10)/2)), T the root-zone soil temperature: none at or below 0 °C, half at 10 °C. Clayton corn +0.09%, aeration-stress days 1.47 → 1.42 a year; Goodwater wheat 1.42 → 1.43 t/ha; Ames_sub1, Osu_1hru, Mead and Riesel unchanged (comparison run) |
| [.112](#6102112-odav--2026-12-18) | #194 `fix_cold_annual_dormancy` | Cold annuals with `gro_trig` = `thawed_gro` (opt-in; no shipped HRU) | Dormant on days with air ≤ 0 °C or frozen soil above 50 mm, not by day length; heat units never reset. Goodwater winter wheat 1.43 → 2.37 t/ha, NSE −0.77 → −0.03 (comparison run) |
| [.112](#6102112-odav--2026-12-18) | swat-model dev (Arnold `c48007c`) | SWAT-deg channel decks | Bank-erosion critical velocity from `vcr_coef` (KD-109); input `w_yr` used (was 0.02); bed erosion 0.00001·v/v_cr over half the length. Osu_1hru bank erosion 6.9e-5 → 2.1e-4 t/yr, channel sediment out +0.03% (comparison run) |
| [.112](#6102112-odav--2026-12-18) | swat-model dev (Arnold `c48007c`) | Decks with `irr_demand` actions or water allocation | `irr_demand` sets applied water and runoff from the demand for every source (KD-111); channel-to-HRU irrigation moved to `wallo_withdraw` (KD-112); outside sources read their own `om_osrc.wal` row. No shipped deck reaches it |
| [.112](#6102112-odav--2026-12-18) | swat-model dev (Arnold `c48007c`) | Transplanted plants | Initial LAI from `transplant.plt` (was 0) |
| [.111](#6102111-odav--2026-12-17) | #189/#190 `fix_pl_fert` | Decks whose `fertilizer.frt` rows have `org_n` or `org_p` > 0 | `org_n` is urea-type N: to ammonium on the day applied for every `carbon`, no `rtof`; under `carbon = 2` its carbon (C:N 0.43) to soil CO₂. `org_p` to stable humus P (`carbon = 0`) or `tot%p` (`carbon = 2`). Removes the `.107` 1.5× organic N and P under `carbon = 2` (KD-107). Warnings for `org_n` > 0.466 and any `org_p`. Shipped decks and CSU validation decks unchanged (none applies such a row) (comparison run) |
| [.111](#6102111-odav--2026-12-17) | #190 `fix_pl_fert` | Ponded HRUs, wetlands and paddies fertilized under `carbon ≠ 2` | `pl_fert_wet` adds fertilizer to ponded water for every `carbon` (was `carbon = 2` only, KD-035) |
| [.111](#6102111-odav--2026-12-17) | #192 `fix_pl_manure` | Decks using manure allocation (`manure_allo.mnu`) | Decision-table demand no longer reads out of bounds or crashes on `mgt_out`; storage kept between days (`stor_init`, `stor_max` used), tons and kg/ha consistent, `const2` counts applications; end-of-period storage in monthly/yearly output (KD-106) |
| [.111](#6102111-odav--2026-12-17) | swat-model #387 | Every deck (input format); Osu_1hru | `plants.plt` in one 58-column layout for every `carbon`; a line that does not read stops the run. Osu_1hru plants load for the first time (KD-103): rice 0.79 → 1,826 kg/ha a year, plant transpiration 167 → 380 mm/yr, water yield 640 → 560 mm (comparison run, code and deck together) |
| [.111](#6102111-odav--2026-12-17) | swat-model #368, #370 | Decks printing channel sediment budgets | `ob_days` labelled in `ch_sedbud`/`chanbud_order` headers (KD-072); basin sediment budget only with channels (no stray `fort.3152`–`3155`). Output files only |
| [.110](#6102110-odav--2026-12-14) | #184 `fix_leaf_gro_stress` | All decks with growing plants | Daily LAI growth is reduced by Sqrt of the most limiting stress (water, temperature, N, P, aeration, salt), as in SWAT2012, not water stress alone. Shipped decks: corn −0.6% (Ames_sub1) to −1.1% (Clayton); Osu_1hru rice 4.10 → 0.77 kg/ha (its plants run on defaults, KD-103) (comparison run) |
| [.110](#6102110-odav--2026-12-14) | #185, #186 `fix_aeration_root_zone` | Decks where part of the profile is wet and part is not | Aeration stress from the root-weighted saturation of each rooted layer (0–1), not whole-profile water above field capacity; water below the roots and dry layers no longer count. Clayton corn −1.5%, soybean +4%; Goodwater wheat (with #184) 0.35 → 1.42 t/ha, aeration-stress days 49 → 3; Mead and Riesel nearly unchanged (comparison run) |
| [.109](#6102109-odav--2026-12-11) | #183 `fix_days_mat` | Plants with a negative days_mat (heat units to maturity) in plants.plt | phumat is now −days_mat (was left at 0), so these plants develop and yield; removes the pl_partition divide-by-zero (Debug SIGFPE, Release NaN). Goodwater winter wheat 0 → 0.35 t/ha; shipped decks, Mead and Riesel unchanged (comparison run) |
| [.108](#6102108-odav--2026-12-09) | #176 (#173) `fix_soil_zmx` | HRUs whose soils.sol dp_tot is above the profile bottom (0 < dp_tot < bottom) | dp_tot is now kept as soil%zmx (was overwritten with the profile bottom), so roots stop at min(rt_dp_max, dp_tot); on tiled HRUs it also becomes the impermeable-layer depth for the shallow water table and tile flow. No change where dp_tot equals the bottom (Ames_sub1, Clayton) |
| [.108](#6102108-odav--2026-12-09) | #177 (#174) `fix_pl_waterup` | All decks with plants | pl_waterup: each layer compensates epco times the demand the layers above failed to supply (was all unsupplied demand; layer-2 full compensation removed), and uptake from a layer below 25% of its available water is reduced by exp(5·(4·st/fc − 1)). Less transpiration, more soil evaporation, lower yields under water stress |
| [.108](#6102108-odav--2026-12-09) | swat-model #389 (#364) | gwflow decks with heat transport (gw_heat_flag = 1) | Channel temperature mixes land-phase heat into the gwflow channel heat; ch_watqual4 and sd_channel_control3 use ch_temp's temperature instead of the air-temperature estimate. Other decks keep 5 + 0.75·tave |
| [.108](#6102108-odav--2026-12-09) | swat-model #389 | gwflow decks | gwflow output rewritten for consistent daily/monthly/yearly rows; solute zeroing loop indexed correctly; grid solute totals allocated; print.prt switches for gwflow obs/heat/solute per period |
| [.108](#6102108-odav--2026-12-09) | swat-model #395 | Decks whose aquifer numbers differ from their aquifer.aqu record numbers | Initial aquifer storage uses the aquifer's own water table (was another aquifer's, zero, or out of bounds) |
| [.108](#6102108-odav--2026-12-09) | swat-model #396 | Same, with pesticides or pathogens | Initial aquifer pesticide and pathogen values read from the aquifer's own record |
| [.108](#6102108-odav--2026-12-09) | swat-model #308 | carbon = 0 decks with pesticides or depressional storage; carbon = 2 likewise | pest_pesty kd and swr_depstor organic matter use percent carbon cbn(1). Under carbon = 0 kd was 0, so no pesticide left HRUs on sediment; under carbon = 2 a kg/ha mass was used as a percent |
| [.108](#6102108-odav--2026-12-09) | swat-model #341, #325 | Reservoirs with pesticides | Pesticide mixing velocity uses the documented formula MW^−2/3·φ·69.35/365 (was MW·φ, orders of magnitude too fast) and the reservoir's own sediment record (was the record at the reservoir number; out of bounds past the end of sediment.res) |
| [.108](#6102108-odav--2026-12-09) | swat-model #329 | Channels with initial pesticide or pathogen sets | Bed active depth from the pesticide's own pesticide.pes record; pathogen initial set by its own index |
| [.108](#6102108-odav--2026-12-09) | swat-model #348, #355 | Decks with pathogens | Each pathogen's own parameters used (was the record at the HRU's path_hru.ini set number); runoff no longer removes the whole surface-layer store every day; sediment term floored at 0 |
| [.108](#6102108-odav--2026-12-09) | swat-model #333 | Pesticide decks with multi-plant communities | HRU pesticide balance sums foliar and in-plant stocks and wash-off over all plants (was last plant only). Output only |
| [.108](#6102108-odav--2026-12-09) | swat-model #307, #357, #347, #332 | Pesticide and pathogen output | Yearly accumulators reset after each yearly row (channel yearly values compounded ~365× a year and overflowed after 13–15 years); pathogen flux columns no longer print 0 in monthly/yearly/average-annual rows; two pesticide header names no longer run together. Output only |
| [.107](#6102107-odav--2026-12-04) | swat-model dev (Arnold `def20c0`/`d40ccc4`) | All decks | New USLE C factor: exp(−2·ero_rsdfac·(residue+1)/1000)·exp(−ero_biofac·above-ground biomass/1000), per plant; usle_c removed |
| [.107](#6102107-odav--2026-12-04) | swat-model dev (Arnold `def20c0`/`d40ccc4`) | All decks | pl_partition rewritten: leaf fraction from lmf_mat (read from the wrong plant row, pldb(ipl); annual term ≈ lmf_mat all season; perennial term integer-divided); N/P fill seed→leaf→root→stem; seed P target uses cnyld |
| [.107](#6102107-odav--2026-12-04) | swat-model dev (Arnold `9360565`/`d40ccc4`) | All decks with perennials | Leaf senescence moves 60% of leaf N/P to stem daily; dormancy drops seed only; root depth from rt_depco; new herb_perennial type; swat-model #382 caps LAI at lai_min at dormancy (dormant ET down); #381 resets igrow per plant |
| [.107](#6102107-odav--2026-12-04) | swat-model dev (Arnold `def20c0`) | carbon = 0 | rsd_decomp: surface residue decays at flat decr_min (0.01/day) above 0 °C — computed rate overwritten |
| [.107](#6102107-odav--2026-12-04) | swat-model dev (Arnold `9360565`) | Curve-number decks (gampt = 0) | Canopy interception no longer simulated |
| [.107](#6102107-odav--2026-12-04) | swat-model dev (Arnold `9360565`) | Penman-Monteith decks (pet = 1) | LAI-based ep_max no longer overrides et_pot's value |
| [.107](#6102107-odav--2026-12-04) | swat-model dev (Arnold) | SWAT-deg channel decks | New bank-erosion model; full channel length erodes; Hill-curve overbank fraction; cov = 1.0 and w_yr = 0.02 hard-coded every call |
| [.107](#6102107-odav--2026-12-04) | swat-model dev (Arnold `9360565`) | Decks with reservoirs | br1 = psa/pvol^0.9 (was (psa/pvol)^0.9); lnvol real |
| [.107](#6102107-odav--2026-12-04) | swat-model #300 | Decks with exco point sources | Point sources deliver their loads again (nothing delivered .101–.106) |
| [.107](#6102107-odav--2026-12-04) | swat-model #297 | Decks with reservoirs or wetlands | Sediment released when storage is at or below nsed |
| [.107](#6102107-odav--2026-12-04) | swat-model #316, #320, #354, #315 | Tile drains below the profile; decision-table tile_install, manure and tillage actions | Lost tile water stops; installed tiles drain; dtbl manure applies nutrients; dtbl `tillage` mixes |
| [.107](#6102107-odav--2026-12-04) | swat-model #302, #303, #304, #306, #330, #338, #351, #295 | Channel temperature, gwflow calibration, pesticide sets, pathogens, decks without om_water.ini sets, channel algae | Out-of-bounds reads and silently skipped inputs fixed (see §4 .107, part 4) |
| [.107](#6102107-odav--2026-12-04) | #167 `fix_pl_manure` | CENTURY (carbon = 2) with manu, dtbl manure or grazing | hs+meta+str receive the applied organic N once (was 1.5× at rtof 0.5); metabolic N no longer scaled by fcbn |
| [.107](#6102107-odav--2026-12-04) | #166 `fix_pl_fert` | CENTURY with organic fertilizer.frt entries | No carbon added (was 10:1 C:N into hs/meta/str/lig/nonlig); organic N/P to slow humus only |
| [.107](#6102107-odav--2026-12-04) | #166 `fix_pl_fert` | carbon = 0 with organic-P fertilizer | Active humus P no longer replaced by stable humus P at each application |
| [.107](#6102107-odav--2026-12-04) | #167 `fix_pl_manure` | Decks using manure allocation | Feature runs for the first time; manure applied through pl_manure |
| [.106](#6102106-odav--2026-09-29) | #161 (swat-model #254) | All CENTURY (cswat=2) | nut_orgnc2 finding #7: layer-1 percolating microbial C no longer deleted; soil C up (contributor: +0.73% Clayton 18 yr, +0.07% Ames) |
| [.106](#6102106-odav--2026-09-29) | #161 (swat-model #254) | Decks with codes.bsn carbon = 1 (CENTURY at .101-.105) | Silently run with no residue decomposition, no N/P mineralization, uninitialized humus pools; must change to carbon = 2 |
| [.106](#6102106-odav--2026-09-29) | #161 (swat-model #252) | Any deck simulating pesticides | parameters.bsn exp_sed=1.0 now read as temp_decay -> Q10 temperature-adjusted decay everywhere (aquifer at 0 C); new aquifer, root-uptake, harvest, filter, tillage pesticide logic; CENTURY tillage inflates pesticide mass (csmix never reset) |
| [.106](#6102106-odav--2026-09-29) | #161 (swat-model #259) | SWAT-deg channel decks | Rating-curve velocity; bed erosion no longer on meander velocity (Robit bed -61%, bank -23%); Manning n floor 0.05 -> 0.01; bankfull_flo/fp_inun_days/d50/bed_exp hard-coded |
| [.106](#6102106-odav--2026-09-29) | #161 (swat-model #264/#274) | Paddy/wetland HRUs | Soil evaporation skipped while ponded; pond evap no longer double-counted in ET output; seepage and weir-spill fixes |
| [.106](#6102106-odav--2026-09-29) | #161 (swat-model #267) | Calibrations of nperco_lchtile | Value now applied to nperco_lchtile instead of overwriting msk_x |
| [.106](#6102106-odav--2026-09-29) | #161 (swat-model #251) | Perennials growing at simulation start | phuacc_p initialized; root depth no longer floored at 25.4 mm |
| [.106](#6102106-odav--2026-09-29) | #161 (swat-model #254) | Soils with a lower layer at cbn = 0 | 0.001% carbon floor now applied to every layer, not just layer 1 |
| [.105](#6102105-odav--2026-09-02) | #159 | Multi-plant communities running a `residue` harvest; any residue harvest with the crop below `bm_min` | Residue no longer removed from — or created on — the wrong plant; pools below `bm_min` no longer inflated |
| [.104](#6102104-odav--2026-09-02) | #158 | Any multi-crop rotation | Corn +1.6 to +6.9%; ET up, percolation down |
| [.103](#6102103-odav--2026-08-31) | #157 | `Ames_sub1` only | Basin soil C +2.9%; baselines need regenerating |
| [.102](#6102102-odav--2026-08-28) | #156 | All `cswat=1` | Calibration-breaking; N creation +13,069 → −1.7 kg N/ha |
| [.101](#6102101-odav--2026-08-20) | #155 | All | Carbon input format replaced; legacy decks abort |
| [.100](#6102100-odav--2026-08-06) | #154 | `lum.dtl` with `irr_year` | Irrigation 1,066 → 22,352 mm / 36 yr (test case) |
| [.99](#610299-odav--2026-07-31) | #151 | Multi-graze-op, multi-day grazing | Biomass on grazed HRUs up to ~27% |
| [.99](#610299-odav--2026-07-31) | #153 | All `cswat=1` | Calibration-breaking; yields +39–80% |
| [.97](#610297-odav--2026-07-20) | #149 | All `cswat=1` | Less soil C sequestered; −5.9% top-300 mm by 2025 (Clayton) |
| [.96](#610296-odav--2026-07-07) | #148 | Any using `graz` | Grazing manure now from manure DB, surface-only |
| [.95](#610295-odav--2026-07-06) | #146, #147 | All `cswat=1` | Structural C no longer lost to a N field (~82.5% of manure/fertilizer structural C) |
| [.94](#610294-odav--2026-07-03) | #145 | All `cswat=1` with `mathers_method` on | Pool fractions now sum to 1 on the normal path |
| [.93](#610293-odav--2026-07-02) | #144 | All `cswat=1` with `mathers_method` on | Unit errors fixed; low-texture branch reachable for the first time |
| [.92](#610292-odav--2026-06-05) | #137 | All `cswat=1` with `mathers_method` on | Regression moved slow → passive pool; passive `%m`/`%n`/`%p` read a stale `hs%c` |
| [.92](#610292-odav--2026-06-05) | #138 | All `cswat=1` | Litter pools ~105% of layer carbon → 5% (factor ~21) |
| [.91](#610291-odav--2026-05-28) | #136 | All `cswat=1` | Every humus pool ~5.3% larger (`frac_seq` multiplier removed) |
| [.90](#610290-odav--2026-05-22) | #135 | All `cswat=1` with `mathers_method` on | Humus pools sized from soil texture instead of fixed fractions |
| [.89](#610289-odav--2026-05-19) | #134 | All cswat=1 (binding mainly after tillage) | Combined decomposition factor cs capped at 15 instead of 10 |
| [.89](#610289-odav--2026-05-19) | #134 | Plants with year-end die-off (ab_gr above bmx_peren) | Dead roots distributed by current root profile (pl_rootfr now called daily from pl_root_gro) |
| [.88](#610288-odav--2026-05-15) | #133 | cswat=1 with tillage and soil freezing inside till_eff_days | Frozen layer's stored bmix zeroed, so post-tillage biomix recovery restarts from 0 after thaw |
| [.87](#610287-odav--2026-05-15) | #132 | cswat=1 with manu operations | str_c no longer quadratic in application rate; meta_fr C:N-dependent; litter mass = C/0.58; meta_n = org_c*rtof*forgn*meta_fr (unit error, shifts N to structural; still at .106) |
| [.86](#610286-odav--2026-05-14) | #131 | All cswat=1 | str%c reset daily to 2*lig%c - lslncta (nonlig computed from lig): C created/destroyed without CO2 until .93 |
| [.86](#610286-odav--2026-05-14) | #131 | All cswat=1 | Non-lignin structural C now decomposes when N not limiting (lslncat typo fixed); co2fstr = lignin + non-lignin sum, passed to both structural nut_np_flow calls (double use fixed .102) |
| [.86](#610286-odav--2026-05-14) | #130 | All cswat=1 | Metabolic-litter potential transformation <= 1e-6 zeroed (negligible) |
| [.86](#610286-odav--2026-05-14) | swat-model #197 (direct merge 65e20a8) | lum.dtl decks with plant actions | num_actions <= const2 limit removed; plant action fires each time conditions hold |
| [.84](#610284-odav--2026-05-08) | swat-model #192 (via #125) | All decks with channels | Stream temperature from ch_temp component-mixing model instead of 5+0.75*tave |
| [.84](#610284-odav--2026-05-08) | swat-model #192 (via #125) | gwflow=1 | gwflow rewritten (27 files) |
| [.84](#610284-odav--2026-05-08) | swat-model #188 (via #125) | Reservoirs with days/weir release; all wetlands with release | Double outflow subtraction removed; wetland outflow now subtracted for all release types |
| [.84](#610284-odav--2026-05-08) | swat-model #190 (via #125) | Salt/constituent runs with fert ops | salt_fert/cs_fert calls commented out for fert ops (still at .106) |
| [.84](#610284-odav--2026-05-08) | swat-model #191 (via #125) | cswat=1 with grazing | Live CENTURY pl_graze block removed: mineral N/P from grazing manure no longer double-added; no man-pool additions |
| [.84](#610284-odav--2026-05-08) | swat-model #193 (via #125) | Water allocation from aquifers (gwflow=0) | Available water = 10*area*stor |
| [.84](#610284-odav--2026-05-08) | #125 | cswat=1 with manu ops | pl_manure rewritten on manure_om; str_c quadratic in rate (C fabrication) and meta_fr pinned at 0.01 until .87; liquid fraction added as soil water |
| [.84](#610284-odav--2026-05-08) | #125 | cswat=1 with organic fertilizer (fertilizer.frt forgn>0) | Applied organic C = 10*forgn*mass instead of 0.42*mass |
| [.84](#610284-odav--2026-05-08) | #127 | All cswat=1 (idc_till=3 default) | Tillage factor decays 5x faster (till_consf 0.10); shallow tillage zeroes deeper tillmix; boundary layer scaled by untilled fraction; biomix recovers via bio_consf (~7 d) instead of 30-d ramp |
| [.84](#610284-odav--2026-05-08) | #128 | Decks whose harv ops reach mgt_harvresidue | Removal = eff*harv_idx limited by bm_min; ships divide-by-zero, negative removal and wrong-plant stover C (fixed .105) |
| [.83](#610283-odav--2026-04-30) | #124 | cswat=1 with bmix_eff > 0 | Boundary-layer biomix efficiency uses the temperature of the layer above (stale stemp; all tmpf values; still at .106); ramp fixed at 30 days when till_eff_days differs; new tmpf=3 curve |
| [.82](#610282-odav--2026-04-29) | #123 | All cswat=1 with idc_till=3 (default) | tillagef_tillmix decays up to 2%/day (hard-coded consf) instead of holding until till_eff_days; biomix no longer zeroed at tillage; tillage on frozen layers no longer accumulates |
| [.81](#610281-odav--2026-04-29) | #122 | cswat=1 | Biomixing runs during tillage windows, ramped by tillage_days/till_eff_days; tillagef = tillmix + biomix parts |
| [.81](#610281-odav--2026-04-29) | #122 | cswat=1 with tillage deeper than bmix_depth | Probable defect: daily biomix zeroes combined tillagef below the biomix depth, so deep tillage stimulation lasts one day |
| [.81](#610281-odav--2026-04-29) | #122 | cswat=1 decks setting tn/top/tx in carb_coefs.cbn | Values now used (org_con reset removed); Ames tn -0.5 vs default -5 lowers cdg except at optimum |
| [.80](#610280-odav--2026-04-27) | #121 | cswat=1 (incl. Ames_sub1) | Layer-1 litter N/P from surface-residue decomposition partitioned like C (heuristic drove meta N/P negative) |
| [.80](#610280-odav--2026-04-27) | #121 | Any run where an exp_w argument exceeds 80 | Clamped to exp(80) with a warning |
| [.79](#610279-odav--2026-04-24) | #119 (swat-model #189) | All decks | USLE C factor reformulated (APEX biomass/ground cover); plants.plt usle_c unused; erosion output columns change |
| [.79](#610279-odav--2026-04-24) | #119 (swat-model #186) | All decks | pl_rootfr resets rtfr; zero-depth branch uses layer 1 (root fractions could previously sum > 1) |
| [.79](#610279-odav--2026-04-24) | #120 | cswat=0 decks fertilizing ponded HRUs/paddies | pl_fert_wet gate >=0 -> ==1: fertilizer never enters the water (still at .106 as ==2) |
| [.79](#610279-odav--2026-04-24) | #120 | Decks with carbon=2 or 3 | No organic cycling, no pool init, no organic N runoff, no carbon outputs - silently |
| [.79](#610279-odav--2026-04-24) | #120 | Decks with carbon=1 (meant C-FARM) | Now run CSU CENTURY |
| [.79](#610279-odav--2026-04-24) | #120 | cswat=1 with manure/grazing | C-FARM man-pool block now also fires: organic C/N/P duplicated into soil1%man (reported, nut_psed); grazing mineral N and labile P doubled until .84 |
| [.79](#610279-odav--2026-04-24) | #119/#120 | cswat=1 (former 3) | Humus x0.95 + 5% initial litter; proportional N/P split in cbn_rsd_transfer |
| [.78](#610278-odav--2026-04-15) | #118 | cswat=3 | Layer-3 -1 C override removed; layer straddling bmix_depth gets 1 + tillagef instead of a depth-scaled value |
| [.77](#610277-odav--2026-04-06) | #117 | cswat=2 (incl. shipped Ames_sub1) | Day-1 abort: cbn_rsd_decomp indexes cswat_3_part_fracs, allocated only for cswat=3 (.77–.78; confirmed by a run) |
| [.77](#610277-odav--2026-04-06) | #117 | cswat=3 | New daily biomixing (depth-averaged, stops at frozen layer); layer-3 soil temperature forced to -1 C on biomix days (this release only) |
| [.77](#610277-odav--2026-04-06) | #117 | cswat=3 | Tillage rewrite: soil residue pooled from the layer (not surface) but still non-conservative; stale-zz fixed; litter init back to 0 |
| [.76](#610276-odav--2026-03-30) | #116 | cswat=2/3 (incl. Ames_sub1) | Initial litter pools = 100% of layer C on top of humus (initial SOC x2); this release only |
| [.76](#610276-odav--2026-03-30) | #116 | cswat=2/3 | Decomposition temperature optimum 35 -> 30 C regardless of carb_coefs.cbn (org_con reset to defaults each layer until .81) |
| [.76](#610276-odav--2026-03-30) | #116 | cswat=2/3 idc_till=3; all runs with kills | Tillage effect restored; .75 rsd_tot inflation ended |
| [.75](#610275-odav--2026-03-27) | #114 | All runs (any cswat) with kill operations | pl_mass%rsd_tot inflated at each kill (albedo, soil evaporation, erosion); this release only |
| [.75](#610275-odav--2026-03-27) | #114 | cswat=2/3 with idc_till=3 (incl. Ames_sub1) | till_eff stuck at 1 (tf never assigned); fixed .76 |
| [.75](#610275-odav--2026-03-27) | #114 | cswat=2/3 | Tillage path inverts tillagef with stale zz (0/0 if first call); per-layer clay in zz; fixed .77 |
| [.75](#610275-odav--2026-03-27) | #114 | cswat=3 | meta_frac = 1 - str_frac (lignin share no longer lost); tilled surface residue routed to soil1%pl%rsd |
| [.74](#610274-odav--2026-03-18) | #111 (swat-model #178) | Every deck without water-allocation treatment/use inputs (incl. shipped Ames_sub1), gfortran builds | Day-1 segfault: unallocated wtp_om_out / wuse_om_out / res_ob reset daily (.74–.83; confirmed by a run; fixed .84, d7ecb7a) |
| [.74](#610274-odav--2026-03-18) | #111 | cswat=2 and 3 (incl. Ames_sub1) | tillagef recomputed from scratch on biomix days and zeroed below the mixing depth |
| [.74](#610274-odav--2026-03-18) | #111 | cswat=3 | 1%/day of surface residue removed by photodegradation (C, N, P not routed anywhere) |
| [.74](#610274-odav--2026-03-18) | #111 (swat-model #178) | Decks with >=2 recall objects | Day-1 crash: recall_read self-compare skips reading all but the first object (fixed .99, PR #152) |
| [.74](#610274-odav--2026-03-18) | #111 (swat-model #178) | Water-allocation decks | New actions (irr_wallo, divert, transfer), new readers, water_allocation.wro layout change |
| [.74](#610274-odav--2026-03-18) | #111 (swat-model #179) | Soils whose top two layers lie within 20 mm | Layer 1 no longer forced to 20 mm |
| [.73](#610273-odav--2026-03-06) | #109 | cswat=3 | Scheduled and decision-table tillage use mgt_newtillmix_3; biomixing x fcgd(soil temp); biomix skipped while tillage_switch=1 |
| [.73](#610273-odav--2026-03-06) | #109 | cswat=2/3 decks setting till_eff_days != 30 | hru_control tillage window uses till_eff_days |
| [.73](#610273-odav--2026-03-06) | swat-model #171 | Decision tables using snow_change | New action changes HRU snow parameters |
| [.69](#610269-odav--2026-02-24) | #104 | All carbon models | Initial organic C/N/P restored to pre-.67 magnitude (x58/cbn vs .67/.68) |
| [.69](#610269-odav--2026-02-24) | #104 (swat-model #165) | All (output column only) | hru_ls usle column populated (was always 0; shadowed local) |
| [.68](#610268-odav--2026-02-20) | #103 | cswat=2 | pl_mass%rsd_tot now tracks surface decomposition and tillage transfer (cover, C factor, residue N fraction) |
| [.67](#610267-odav--2026-02-18) | swat-model #161 | All carbon models | soil_nutcarb_init applies cbn twice: initial organic C/N/P x cbn/58 (~1/29 at 2% OC); fixed .69 |
| [.67](#610267-odav--2026-02-18) | swat-model #161 | All cswat=2 | cbn_zhang2 moves (no3 - rnmn) from NO3 to NH4 on every net-mineralizing day; fixed .99 (#153) |
| [.67](#610267-odav--2026-02-18) | swat-model #161 | All cswat=2 | Surface residue decomposes again (new cbn_surfrsd_decomp; rsd_tot not updated until .68) |
| [.67](#610267-odav--2026-02-18) | swat-model #161 | All cswat=2 | nut_orgnc2: layer-1 leached microbial C lost (c_vert=0; fixed .106), runoff/lateral C uses vertical conc (still at .106), stale c_microb_sed drains microbial C (fixed .97) |
| [.67](#610267-odav--2026-02-18) | swat-model #161 | cswat=0 with pesticides / DRAINMOD depstor | soil1%tot zeroed at init for cswat=0; restored only if carbon output printed (pest_pesty kd, swr_depstor) — still at .106 |
| [.67](#610267-odav--2026-02-18) | swat-model #161 | Perennials with die-off; tuber harvest; kills | Per-plant rtfr; computed only at init/kill/tuber; perennials planted mid-run lose dead roots (mass leak); tuber dead roots to soil layers not surface (fixed .79/.89) |
| [.67](#610267-odav--2026-02-18) | swat-model #161 | All models with tillage | Tillage transfers emix*frac_dep of surface residue to soil residue |
| [.67](#610267-odav--2026-02-18) | swat-model #160/#161 | Decision-table reservoirs | pvol/evol targets no longer halved: reservoirs hold more water |
| [.67](#610267-odav--2026-02-18) | swat-model #161 | Water-allocation objects with cha_ob='n' | wallo_control never called (.67-.73; restored .74) |
| [.67](#610267-odav--2026-02-18) | swat-model #161 | Paddy wetlands | Weir release only (was decision-table release plus weir) |
| [.67](#610267-odav--2026-02-18) | swat-model #163 | HRUs with filter strips | sed_remove2 uses surq_remove2 |
| [.65](#610265-odav--2026-02-10) | #96 (swat-model #155) | All cswat=0 runs with soil residue | Soil-layer residue decomposition/mineralization now computed from each layer's own residue (was: last surface decomp subtracted from every layer-plant, NO3 credited per layer, clamps created mass) — defect present .61-.64 |
| [.65](#610265-odav--2026-02-10) | #96 (swat-model #155) | gwflow with solutes | hru_soil reset daily; aquifer->soil solute transfer accumulated |
| [.65](#610265-odav--2026-02-10) | #97 (swat-model #156) | Sub-daily Green-Ampt runs | hru_hyds and ru_control flow conversions divided by step length; the two disagree by 3600x (m3/h vs m3/s) |
| [.64](#610264-odav--2026-01-30) | #94 | All cswat=2 | rsd_decomp skipped for cswat=2 with no replacement: surface residue never decomposes (.64-.66; restored .67) |
| [.64](#610264-odav--2026-01-30) | #94 | cswat=2 decks with soil_test rows | Test rows become per-layer values instead of profile weighted averages (old carbon branch used sand by mistake); old nmbr_soil_tests decks abort |
| [.64](#610264-odav--2026-01-30) | swat-model #152 | cswat=2, layer-days with meta%c <= 1e-12 | Decomposed N/P routed to structural instead of metabolic (.62 guard) |
| [.63](#610263-odav--2026-01-28) | #92 | Multi-plant communities with kill or tuber harvest; perennials with die-off; cswat=2 runs printing hru_rsdc_stat | Kill/tuber harvest act on first growing plant (ipl overwritten by pl_rootfr; ipl=0 if none growing); daily root distribution; hru_rsdc_stat.txt write aborts (format 10 has 8 F for 10 reals; fixed .65) |
| [.61](#610261-odav--2026-01-21) | swat-model #145 | All cswat=0 | nut_nminrl uses a stale module-level decomp: surface-residue N/P credited to NO3/labile P in every unfrozen layer daily (even fallow); soil residue debited by the wrong amount. Fixed .65 |
| [.61](#610261-odav--2026-01-21) | swat-model #145 | All cswat=0 | Duplicate daily nut_nitvol call removed (nitrification/volatilization was run twice per day through .60) |
| [.61](#610261-odav--2026-01-21) | swat-model #145 | All tillage; cswat=2 daily biomix (bmix_eff default 0.2) | Tillage/biomix copies surface residue into soil layers without debiting the surface pool; mixed share of soil residue dropped. Persists in cswat=0 tillage through .95 |
| [.61](#610261-odav--2026-01-21) | swat-model #145 | All cswat=2 | Surface residue decomposed EPIC-style by rsd_decomp, its C never enters meta/str/lig (fixed .67); cbn_rsd_decomp N/P split dimensionally wrong (live to .79); nut_orgnc2 residue-N erosion mis-indexed (to .97) and layer-1 meta/str/lig C no longer eroded |
| [.61](#610261-odav--2026-01-21) | swat-model #145 | All | Per-plant residue decay rate pldb%rsdco_pl replaces community average rsdco_plcom |
| [.61](#610261-odav--2026-01-21) | #79 / swat-model #130 | All sd_ch channels | Floodplain area, duration scaling and meander arc-length coefficients changed; bed erosion (previously zeroed) now adds sediment |
| [.61](#610261-odav--2026-01-21) | #79 / swat-model #130 | Subdaily (Green-Ampt) runs | CN updated within the day; rainfall test sign fix (> -12 -> > 12); infiltration indexing reworked |
| [.61](#610261-odav--2026-01-21) | #79 / swat-model #130 | Water-allocation users | Rewritten allocation (demand -> transfer); .wro format change and seven new .wal input files (compatibility break) |
| [.61](#610261-odav--2026-01-21) | #79 | cswat=2 with biomix | Rock fraction no longer mixed by biological mixing |
| [.61](#610261-odav--2026-01-21) | swat-model #135 | Calibration of perco in (1e-9, 1e-6] | perco_lim = 0 instead of NaN |
| [.60.2](#6102602-odav--2026-03-23) | #113 | Any deck with soil_test rows in carb_coefs.cbn, any cswat (incl. shipped Ames_sub1, HRUs 1 and 3) | Tested-layer carbon was multiplied by test_cbn / weighted mean SAND; fixed to weighted mean carbon. Ames_sub1 topsoil C rises ~14x (HRU 3) and ~29x (HRU 1) vs .60; main already had the fix from .64 |

**Almost none of these effects was quantified by its PR.** Of the 85 CSU PRs, only a handful
from `.97` onward state a measured output change; everything else above was derived from the
diffs, and the effect sizes are unknown. The releases most likely to invalidate an older CENTURY
calibration are those that change the *initial* pool sizes (§3.B: `.67`–`.69`, `.76`–`.77`,
`.79`, `.84`, `.90`–`.94`) and the two nitrogen-creation defects (§3.H: `.67`–`.98`,
`.86`–`.101`), because they change where a run starts or what it conserves rather than a single
daily rate.

### 2.2 Reference-data changes

Twenty-seven releases touch `refdata/` (or `data/`). The column that matters is **Input?** —
whether the model actually reads what changed. Where it is *no*, the fixture's output is
unaffected however large the diff.

| Release | Files | Deck(s) | Input? | What it does |
|---|---|---|---|---|
| [.112](#6102112-odav--2026-12-18) | Ames_sub1/plants.plt; Clayton/plants.plt (#194 `fix_cold_annual_dormancy`) | Ames_sub1, Clayton | No (in practice) | Winter wheat (`wwht`) `gro_trig` `temp_gro` → `thawed_gro`. No HRU in either deck plants it: output identical (comparison run) |
| [.111](#6102111-odav--2026-12-17) | Ames_sub1/fertilizer.frt; Clayton/fertilizer.frt (#189/#190 `fix_pl_fert`) | Ames_sub1, Clayton | No (in practice) | Manures removed (fertilizer.frt is mineral fertilizer only); `urea`, `46_00_00` as `org_n` 0.46 (were `min_n`); `uan_28`/`uan_30`/`uan_32` added (Ames); `10_10_10` `min_p` 0.44 → 0.044; Clayton `or_n`/`or_p` removed. Ames `fert` lines name `null` (KD-074) and Clayton applies only `mi_n`/`mi_p`, so no output moves |
| [.111](#6102111-odav--2026-12-17) | Ames_sub1/management.sch (#189/#190) | Ames_sub1 | No | `8_46_00` → `18_46_00` in schedule `mgt_05`, which no land use runs; the name sits in the application-method column (KD-074) |
| [.111](#6102111-odav--2026-12-17) | Osu_1hru/plants.plt (swat-model #387) | Osu_1hru | **Yes** | Rewritten in the 58-column layout with whole-number `days_mat`; columns 50/52/53 set to the `plant_db` defaults (rt_depco 0.2, rsd_cov 0.75, bio_cov 0.2), lignin 0.12, class `none`. Required by the new reader, and the plants load for the first time (KD-103) |
| [.107](#6102107-odav--2026-12-04) | Ames_sub1/plants.plt; Clayton/plants.plt (swat-model #293) | Ames_sub1, Clayton | Yes | 57 → 58 columns (class added); columns 28/50/52/53 reinterpreted: corn/soyb lmf_mat and rt_depco 0 (defaults 0.03, 0.2 apply), rsd_cov 0.34–0.53 → 0.75, bio_cov 0.05 → 0.1. Required: the .106 layout no longer loads |
| [.107](#6102107-odav--2026-12-04) | Ames_sub1/exco.exc, exco_om.exc (swat-model #300) | Ames_sub1 | No | New example files, not referenced by file.cio |
| [.107](#6102107-odav--2026-12-04) | Ames_sub1/manure_db.frt (#162 `fix_manu_db`) | Ames_sub1 | No (in practice) | 80 names lose a trailing underscore (np_, nw_, se_, sp_, sw_ regions); none used by the deck |
| [.106](#6102106-odav--2026-09-29) | IA-Clayton_Test_Case/* -> Clayton/* (49, rename); Ames_sub1/codes.bsn; Clayton/codes.bsn; Osu_1hru/lum.dtl | Ames_sub1, Clayton | Yes (codes.bsn) / no (lum.dtl comment, rename) | carbon 1 -> 2 in both carbon fixtures to stay on CENTURY under the new numbering; deck directory renamed with 48 of 49 files byte-identical; Osu_1hru lum.dtl typo in a header comment (read-inert) |
| [.103](#6102103-odav--2026-08-31) | `Ames_sub1/soil_test.sol` (new) | Ames_sub1 | **Yes** | The fixture now supplies measured soil test data, so the reader restored by the same PR fires and `soils_test_adjust` overwrites `bd`, `cbn` and texture over the tested depths. Quantified in §4: basin soil C +2.9%, corn yield −0.06% |
| [.101](#6102101-odav--2026-08-20) | 17 files across all three decks | all three | **Yes — format replacement** | `carb_coefs.cbn` deleted; `carbon.bsn` and `carbon_lyr.bsn` added for `Ames_sub1` and `IA-Clayton_Test_Case`; `codes.bsn`, `file.cio`, `parameters.bsn` and `print.prt` edited. `Osu_1hru` additionally gains `om_water.ini` and `plant.ini`, with `cal_parms.cal` and `wetland.wet` edited. Every deck's carbon inputs are re-expressed |
| [.98](#610298-odav--2026-07-22) | `Ames_sub1/.testfiles.tst` (new), `Ames_sub1/manure_om.frt`, `IA-Clayton_Test_Case/fertilizer.frt`, `IA-Clayton_Test_Case/manure_om.frt` | — | No | `Northern Plains_…` → `Northern_Plains_…` and similar, in the **trailing description column only**. Read-inert both ways: `fert_parm_read` does `read (107,*) fertdb(it)` into a six-field type and discards the rest of each record, so the description is never parsed at all; `manure_orgmin_read` does read it, but `manure_om%description` is assigned at `manure_orgmin_read.f90:50` and referenced nowhere else in `src/`. `.testfiles.tst` is the test-harness manifest, replacing the `.testfiles.txt` deleted in `.97` |
| [.97](#610297-odav--2026-07-20) | 58 deletions | — | No | 55 checked-in *model output* files under `Ames_sub1` (`basin_*.txt`, `hru_*.txt`, `*.out`), 2 under `Osu_1hru`, plus `IA-Clayton_Test_Case/READ.me.txt`. This is where the −59,923 lines come from. No input file is touched |
| [.96](#610296-odav--2026-07-07) | `Ames_sub1/manure_db.frt`, `Ames_sub1/manure_om.frt` | — | No, in practice | Twelve `*_fr` fresh-manure rows **appended** to each, so `graze.ops` names crosswalk to the manure database. Purely additive, and neither shipped deck runs a `graz` operation — `management.sch` contains no `graz` line in `Ames_sub1` or `IA-Clayton_Test_Case` — so no fixture output moves |
| [.93](#610293-odav--2026-07-02) | `Ames_sub1/carb_coefs.cbn`; 48 new `IA-Clayton_Test_Case/*` | Ames_sub1 | **Yes — and easy to miss** | See the note below |
| [.92](#610292-odav--2026-06-05) | `Ames_sub1/carb_coefs.cbn` | — | No | Comment-only. Ten lines of explanation added for `org_frac` and the consolidation factors, and "slow pool" corrected to "passive pool" in the `mathers_method` note to match the code change. No value changes |
| [.91](#610291-odav--2026-05-28) | `Ames_sub1/carb_coefs.cbn`, `Ames_sub1/codes.bsn` | Ames_sub1 | **Yes** / no | The `.cbn` `org_frac` row is renamed `frac_seq` → `frac_litter` and its first value 0.95 → 0.05 — the companion edit the new reader requires, not an independent retune. The `codes.bsn` edit (`cn` 2 → 0) is **inert**: `bsn_cc%cn` is declared `!! not used` at `basin_module.f90:42` and appears nowhere else in `src/` |
| [.90](#610290-odav--2026-05-22) | `Ames_sub1/carb_coefs.cbn` | Ames_sub1 | **Yes** | Adds `mathers_method 1`, switching the fixture onto the new texture-driven pool initialization introduced by the same PR. The header comment is also corrected from `cswat == 2 or cswat == 3` to `cswat == 0 or cswat == 1` |
| [.89](#610289-odav--2026-05-19) | Ames_sub1/print.prt | Ames_sub1 | Output selection only | use_obj_lbls y; basin/region/lsu/channel/etc. rows dropped (default n); hru_wb/nb/pw daily; hru_cb and hru_cb_vars added as daily-by-layer. Output file set changes; simulated values do not |
| [.87](#610287-odav--2026-05-15) | Ames_sub1/carb_coefs.cbn | — | No | Comment-only: cbn_diagnostics 1 file list updated |
| [.85](#610285-odav--2026-05-11) | Ames_sub1/carb_coefs.cbn | — | No | Comment-only: documents that hru_n_p_pool_stat is printed when cbn_diagnostics = 0 |
| [.84](#610284-odav--2026-05-08) | Ames_sub1/carb_coefs.cbn, harv.ops, manure_db.frt, manure_om.frt; Osu_1hru/management.sch, manure_db.frt, manure_om.frt, print.prt, mgt_out.txt | Ames_sub1, Osu_1hru | Yes (carb_coefs org_frac swap 0.54/0.44 -> 0.44/0.54, till_eff_days 30 -> 100); no (manure files unused, harv.ops rename unreferenced, cbn_diagnostics output-only); Osu mgt_out.txt is model output | Ames initial humus pools change via org_frac swap; harvest ops in Ames reference op 'residue' absent from harv.ops so are no-ops; Osu gains manu op from swat-model #190 |
| [.82](#610282-odav--2026-04-29) | Ames_sub1/carb_coefs.cbn | — | No | Comment-only: tmpf option 3 listed; trailing comment on cbn_factor_approaches row, which list-directed read ignores. No value changes |
| [.81](#610281-odav--2026-04-29) | Ames_sub1/carb_coefs.cbn | Ames_sub1 | Yes | soil_test rows + nmbr_soil_test_layers deleted (soils_test_adjust no longer applied to HRUs 1 and 3); zz_emix_coefs c -5.5 -> -3.5; cbn_factor_approaches 2 1 (= defaults); header says 'cswat == 2 or cswat == 3' (wrong for this numbering, not parsed) |
| [.79](#610279-odav--2026-04-24) | Ames_sub1/codes.bsn, Ames_sub1/carb_coefs.cbn | Ames_sub1 | Yes | carbon 2 -> 1 (original port -> CSU CENTURY); zz_emix b 10 -> 15 and photo_degrade_factor .01 -> .001 active; org_frac row = defaults; top 35 -> 30 inert (tn/top/tx reset to defaults in cbn_zhang2 until .81) |
| [.75](#610275-odav--2026-03-27) | Ames_sub1/carb_coefs.cbn | Ames_sub1 | Yes (zz_emix_coefs) / no (others) | Adds zz_bmix_coefs (= defaults), zz_emix_coefs 3 10 -5.5 (b differs from default 5 -> active), photo_degrade_factor .01 (= default; cswat=3 only, Ames is 2) |
| [.74](#610274-odav--2026-03-18) | Ames_sub1/tillage.til | Ames_sub1 | Yes | Wholesale replacement: chisplow 0.30/150 -> 0.65/225, fldcult 0.30 -> 0.50, biomix 0.20 -> 0.01 (daily cswat=2 biomixing), 21 new ops; title line missing so the first row (bedderd) is read as the header and lost (inert for Ames; still at .106) |
| [.71](#610271-odav--2026-03-03) | Ames_sub1/carb_coefs.cbn | — | No | Removes meta_frac/str_frac/lig_frac lines that the reader stopped reading in .70 |
| [.70](#610270-odav--2026-02-27) | Ames_sub1/plants.plt | Ames_sub1 | No (in practice) | Cut from 460 to 125 plants, reformatted, three lignin columns added; corn/soyb values unchanged and carbon=2 discards the new columns; agrr/sbaf/upwn removed but unused by any HRU |
| [.68](#610268-odav--2026-02-20) | Ames_sub1/hru-data.hru, landuse.lum, management.sch | Ames_sub1 | Yes | HRU 2 switched from cosy_lum (mgt_01) to new mntill_corn_lum (corn_comm, mgt_08); duplicate cosy_lum and dangling corn_lum (CORN_rot) rows removed; mgt_02 op count 245->246 (mgt_02 now unreferenced) |
| [.64](#610264-odav--2026-01-30) | Ames_sub1/carb_coefs.cbn | Ames_sub1 | Yes | Soil-test block converted to nmbr_soil_test_layers format and expanded to 4 layer rows for soil_01-h1 (0-150, 150-250 mm) and soil_03-h3 (0-125, 125-150 mm); HRUs 1 and 3 get new bd/cbn/texture |
| [.61](#610261-odav--2026-01-21) | data/ -> refdata/ rename (237 files); data/hru-data.hru, landuse.lum, management.sch deleted; Ames_sub1/carb_coefs.cbn; Ames_sub1/parameters.bsn | Ames_sub1 | Yes (2 files); rename and deleted root files no | Rename is content-neutral (235 of 237 byte-identical). The 3 deleted files were stray copies at the data/ root, not a deck. carb_coefs.cbn adds tn -0.5 / top 35 / tx 50 (tn is 1/10 of the code default -5: CENTURY decomposition factor down to 0.49x at 5 C); parameters.bsn sw_init 0 -> 0.5 (initial soil water fixed at half FC instead of precipitation-derived) |

No `refdata/` change at all in `.60`, `.60.1`, `.60.2`, `.62`, `.63`, `.65`–`.67`, `.69`, `.72`,
`.73`, `.76`–`.78`, `.80`, `.83`, `.86`, `.88`, `.94`, `.95`, `.99`, `.100`, `.102`, `.104`,
`.105` or `.108`. Those releases move output through code alone.

> **Fixture retunes hidden in small diffs.** Six releases change `Ames_sub1`'s model inputs in
> ways no PR title mentions: `.61` (`tn −0.5` in `carb_coefs.cbn`, one tenth of the code default,
> and `sw_init` 0 → 0.5 in `parameters.bsn`); `.64` (soil-test block rewritten and expanded);
> `.74` (wholesale `tillage.til` replacement — and the missing title line means `bedderd` is read
> as the header and lost, still at `.106`); `.79` (`carbon` 2 → 1, `zz_emix` and
> `photo_degrade_factor` changes); `.84` (`org_frac` slow/passive swap, `till_eff_days` 30 → 100);
> and `.93`, below. A baseline regenerated at any one of these releases is not comparable with
> one from before it, even for code that did not change.

> **`.93` deserves its own note.** The summary table shows `refdata` +21,150 / −32, and
> almost all of that is the 48-file `IA-Clayton_Test_Case` deck being added — a new dataset,
> not a change to an existing one, and pure addition: **every one of the release's 32 deleted
> `refdata/` lines comes from the one file that is not the new deck.** That file is
> `Ames_sub1/carb_coefs.cbn`, at +21 / −32, and it carries a **wholesale retune of
> `Ames_sub1`'s carbon parameters**: `org_frac` 0.05 / 0.02 / 0.44 /
> 0.54 → 0.01 / 0.02 / 0.30 / 0.68, `a1co2` 0.60 / 0.55 → 0.688 / 0.784, `asco2`
> other-layers 0.55 → 0.664, `abco2` other-layers 0.0 → 0.55, `hp_rate` other-layers
> 1.2e-05 → 1.212e-05, `microb_rate` other-layers 0.02 → 0.02213, `hs_hp` 0.05 → 0.059868,
> `tx` 50.0 → 45.0, `photo_degrade_factor` 0.001 → 0.0001, and both `zz_bmix_coefs` /
> `zz_emix_coefs` rows. `cbn_diagnostics` also goes 0 → 1, which changes what is printed
> rather than what is computed. None of this is mentioned in any PR title or body in the
> release, and it moves `Ames_sub1` output independently of the source changes shipped
> alongside it. **Treat `.93` as a fixture recalibration as well as a code release.**
---

## 3. Cross-cutting themes

The 51 releases group into eleven threads. Threads A–D run through the whole range; E–K are
narrower.

**A. Carbon-mode numbering** *(.70, .79, .106; PRs #105, #106, #120, #161)*
CSU's CENTURY work began as a new mode, `cswat = 3`, at `.70`, beside the original CENTURY port
(`2`) and a partial C-FARM stub (`1`). `.79` renumbered it to `1` and deleted the other two.
`.106`, the swat-model/dev sync, moved CENTURY to `2`. **None of the three changes validates the
input**: a `codes.bsn` left on the old value runs to completion with no organic cycling, no pool
initialization and no carbon output — `carbon = 2`/`3` from `.79`, `carbon = 1` from `.106`. The
shipped fixtures were updated each time (`.79`: Ames_sub1 2 → 1; `.106`: Ames_sub1 and Clayton
1 → 2); user decks were not. `.79` also let leftover C-FARM blocks fire under CENTURY, duplicating
manure into the `man` pool (to `.105`) and doubling grazing mineral N and labile P (to `.84`).

**B. Initial soil-carbon pool sizes** *(.60.1, .67, .69, .76, .77, .79, .84, .89, .90–.94, .101)*
The startup pool sizes in `soil_nutcarb_init` changed in more than ten releases, and some of the
changes were defects. **`.67`** (swat-model #161) applied `cbn` twice, so initial organic C, N and P
were `cbn/58` of the intended value (about 1/29 at 2% OC) for every carbon model; `.69` fixed it.
`.76` set initial litter to 100% of layer carbon on top of the humus pools (initial SOC doubled);
`.77` reverted it. `.79` added the ×0.95 humus / 5% litter split that `.91` removed. `.84`
swapped Ames_sub1's slow/passive `org_frac`. The Mathers arc (`.90`–`.94`, below) then reworked
the method, and `.101` replaced the input file. **Any `cswat` CENTURY result is tied to the
initialization of the release that produced it**; initial pools did not have a stable definition
before `.94`.

**C. Residue, decomposition and the per-plant residue model**
*(.61, .64, .65, .67, .68, .80, .86, .93, .95, .97, .105, .107)*
swat-model #145 (in `.61`, in no CSU PR) moved residue to a per-plant model and shipped five
defects: `cswat = 0` mineralization credited surface-residue N/P to every soil layer daily
(fixed `.65`); tillage and biomix copied surface residue into the soil without debiting the
surface (persisting in the `cswat = 0` tillage path to `.95`); CENTURY surface residue stopped
entering the litter pools; a dimensionally wrong N/P split; and a mis-indexed residue-N erosion
line (to `.97`). `.64` then stopped CENTURY surface-residue decomposition entirely until `.67`. From
`.86` the structural pool was rebuilt from lignin every day, creating and destroying carbon with
no CO₂ flux until `.93`. `.95` (non-lignin tracking) and `.97` (above/below-ground split) finished
the rework, and `.105` targeted residue harvest to one plant. `.107` brings swat-model's
rewrite of plant partitioning, leaf senescence and dormancy, which changes what reaches the
residue pools for every deck and carries several defects (§4 `.107`). It also brings a debug
line that pins `cswat = 0` surface-residue decay to `decr_min`.

**D. swat-model/swatplus synchronisation** *(.61, .67, .74, .79, .84, .86, .101, .106, .107)*
Nine releases carry large swat-model syncs, and **most of the non-carbon behaviour change in
the range came in this way, often under a CSU PR title that does not mention it**. Notable
contents: water allocation rewritten twice (`.61` `.wro` format break; `.74` new actions and readers;
`.106` new file names); recall rewritten (`.74`, which shipped the day-1 recall crash that `.99`
fixed); gwflow rewritten (`.84`, 27 files); stream temperature from a new `ch_temp` model (`.84`);
the USLE C factor reformulated for every deck (`.79`); SWAT-deg channel, pesticide and paddy
rewrites (`.106`); the C factor reformulated again, a new channel bank-erosion model and the
58-column `plants.plt` (`.107`). `.101` is the rel-62 merge, `.106` the dev big-sync and `.107`
a rebuild of `main` on swat-model `dev`; all three are compatibility breaks. In `.107` none of
the synced work is named in the release body.

**E. Tillage and biological mixing** *(.73–.89; PRs #109–#111, #114, #116–#118, #122–#124, #127, #133)*
A continuous rework of how tillage and earthworm mixing scale CENTURY decomposition. It started
with `mgt_newtillmix_3` (`.73`) and went through a new `mgt_biomix` (`.77`), a linear post-tillage
ramp (`.81`), soil-moisture decay of the tillage factor (`.82`), consolidation factors (`.84`) and
freeze handling (`.88`). Several intermediate releases shipped short-lived defects: `tf` never
assigned (`.75`), stale `zz` (`.75`–`.76`), a debug line forcing layer 3 to −1 °C (`.77`), and a
deep-tillage effect zeroed after one day (`.81`, probable). The boundary-layer stale-temperature
read introduced at `.83` is still present at `.107`.

**F. Carbon-pool initialization rework — Mathers** *(.90 → .94; PRs #135, #136, #137, #138, #144, #145)*
Not six independent changes but **one feature introduced and then debugged over five
PRs** — the Mathers humus-pool initialization in `soil_nutcarb_init.f90`. Along the way:
the `frac_seq` multiplier is dropped from every pool (+5.3%), litter-pool initialization is
corrected from ~105% of layer carbon to 5%, the regression is moved from the slow pool to
the passive pool, and two unit errors plus a stale-variable read are fixed. `.94` is the
first internally consistent version. Every PR in the arc has an empty body; §4 opens that
stretch with a reconstruction.

**G. Manure and grazing** *(.79, .84, .87, .95, .96, .98, .107; PRs #120, #125, #132, #146–#148, #150, #166, #167)*
`pl_manure` was rewritten on `manure_om` at `.84`, where structural C was quadratic in the
application rate; `.87` fixed that and introduced a `meta_n` unit error, together with a
structural-N line that credited 1.5× the applied organic N; PR #167 fixed both at `.107`, and
PR #166 stopped `pl_fert` inventing carbon for organic fertilizer. In `pl_graze`, `pl_manure` and `pl_fert`, non-lignin structural C went into a nitrogen
field, losing ~82.5% of it, until `.95`. From `.96` the `graz` operation routes through
`pl_manure` with the manure databases, surface-only. swat-model #191 (`.84`) removed a
"`cswat == 1` C-FARM" block from `pl_graze` that under CSU numbering was live CENTURY code.

**H. CENTURY nitrogen conservation** *(.67 → .99, .86 → .102, .87 → .107; PRs #153, #156, #167)*
The two defects that minted nitrogen in decomposition were introduced inside this range. `.67` (swat-model #161)
started moving the whole net-mineralization excess from nitrate to ammonium every day; `.99`
fixed it. `.86` introduced the `co2fstr` lignin + non-lignin sum that was passed to both
structural flows; `.102` fixed it together with the `EFCO2` typo and the s1→s3 C:N. A third,
on the input side, came from `pl_manure` at `.87`: applied organic N reached the soil pools
1.5 times over until PR #167 (`.107`).
Together these are the most calibration-significant work in the range.

**I. Soil-test input** *(.60.2, .64, .81, .101, .103)*
The measured soil-test path has been broken, rewritten or removed five times. Until `.63` on
`main` (and on `.60` until the `.60.2` hotfix), tested-layer carbon was scaled against weighted
*sand*. `.64` rewrote the input — new keyword, `-1` sentinel, per-layer rows — so old decks abort.
`.81` removed Ames_sub1's soil-test rows, `.101` lost the reader in the rel-62 merge, and `.103`
restored it as `soil_test.sol`.

**J. Robustness for large watersheds and decision tables** *(.74 → .84, .99, .100, .104; PRs #128, #151, #152, #154, #158)*
Two day-1 crashes shipped with `.74`'s water-allocation rewrite: every deck without water-allocation inputs segfaulted (gfortran) until `.84`, and decks with two or more recall objects until `.99`. Also: zero-flow floating-point exceptions, channel-P
ill-conditioning, a shared-state grazing bug, decision-table irrigation latching off, and the
`soil%zmx` rooting-depth ratchet. `.106`'s merge dropped the `.99` zero-residence-time guards in
`wq_k2m`/`wq_semianalyt`, and PR #161 restored them in the same release.

**K. Per-plant harvest targeting** *(.84 → .105; PRs #128, #159)*
`mgt_harvresidue` was rewritten at `.84` with no plant index, looping over the whole community.
`.105` removed the loop and, with it, a divide-by-zero, a negative `reduction_frac` that created
residue instead of removing it, and a harvested-stover carbon figure that reported the wrong
plant. A fourth fix clamped an unguarded `Exp()` in `pl_leaf_gro` whose underflow trap had masked
all three.

---

## 4. Release-by-release detail

### [61.0.2.112-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.112-odav) — 2026-12-18

**[PR #193](https://github.com/CSU-OWSI/swatplus/pull/193)** (`merge_dev_main`) — *Water Allocation Issue fixes* (swat-model `dev` sync) ·
**[PR #194](https://github.com/CSU-OWSI/swatplus/pull/194)** (`fix_cold_annual_dormancy`) — *Cold annual dormancy: use air temperature and frozen surface soil, not day length* ·
**[PR #195](https://github.com/CSU-OWSI/swatplus/pull/195)** (`fix_aeration_soil_temp`) — *pl_waterup: scale aeration stress by root-zone soil temperature* ·
**[PR #196](https://github.com/CSU-OWSI/swatplus/pull/196)** (`fix_check_inputs2`) — *check_inputs.py: count formatted reads as one record* ·
**[PR #197](https://github.com/CSU-OWSI/swatplus/pull/197)** (`fix_pl_fert`) — *fert_parm_read: manure warnings name manure_db.frt (KD-108)*

**Executables**: six zips, the same set as `.111`: Linux gnu and ifx, Windows gnu and ifx, and
macOS x86_64 gnu and ifort.

`.112` descends from `.111` (`main` at `e42aa44`). Net tag diff: **18 source files, +324 / −215;
2 `refdata/` files, +2 / −2**. `test/check_inputs.py` also changed, but it is outside this
document's scope. PR #193 brought swat-model `dev` up to `c48007c` (2026-12-17). That is one
direct commit by Jeff Arnold, with no swat-model pull requests (part 2). The CSU branches are
not yet in swat-model `dev`. `fix_pl_fert` is still open there as
[#402](https://github.com/swat-model/swatplus/pull/402); its KD-108 commit (`91f7b75`) was pushed
to that PR as well. `fix_cold_annual_dormancy`, `fix_aeration_soil_temp` and
`fix_check_inputs2` have not been submitted there yet.

#### 1. CSU changes

- **Cold annuals can go dormant by temperature, not day length (PR #194, `hru_control`,
  `pl_dormant`; opt-in).** By default, a cold annual (fall-planted winter wheat, for example)
  goes dormant by day length, as in SWAT2012 `dormant.f`. The dates are the same every year
  whatever the weather, and when dormancy ends the fall heat units are reset to 0. A plant
  whose `plants.plt` `gro_trig` is the new value **`thawed_gro`** is handled in `hru_control`
  instead, each day:
  - It is dormant on any day the mean air temperature is ≤ 0 °C or a soil layer starting above
    50 mm is frozen, and active otherwise.
  - Dormancy can start and end several times in a winter.
  - Heat units are never reset.

  Cold annuals left at `temp_gro` behave as in `.111`. There is no new column: `gro_trig` is
  not validated, so the third value loads in every layout. Reference data: winter wheat
  (`wwht`) in Ames_sub1 and Clayton `plants.plt` set to `thawed_gro` (§2.2). No HRU in either
  deck plants it.
- **Aeration stress scaled by root-zone soil temperature (PR #195, `pl_waterup`).** The aeration
  (waterlogging) stress from `.110` (#185/#186) is multiplied by a logistic response to the
  root-zone soil temperature T: 1 − 1/(1 + exp((T − 10)/2)). The response is 0 at or below 0 °C
  and 0.5 at 10 °C. T is thickness-weighted over the rooted layers; layer 1 always counts, and
  the layer holding the root tip counts by its rooted thickness. The cause: cold waterlogged
  soil does roots little harm because root and microbial oxygen demand falls steeply with
  temperature. The constants (`aer_t50` 10 °C, `aer_w` 2 °C) are first estimates from
  Goodwater Creek Field 1 winter wheat. This applies to every crop and every `carbon` value.
- **KD-108 fixed (PR #197, `fert_parm_read`).** The `.111` warnings for a `fertilizer.frt`
  entry with `org_n` > 0.466 or any `org_p` now say to add it to `manure_db.frt`, with its
  composition (including `fcbn`) in the `manure_om.frt` row named in the `org_min` column, and
  to apply it with `manu`. The warning text was the only change.
- **`check_inputs.py` (PR #196; `test/` only).** Formatted reads (`'(a)'` title and header
  lines) count as one record, so `carbon.bsn` and `plants.plt` no longer get false warnings.
  `carbon_lyr.bsn`, whose name the code builds from `carbon.bsn`'s, is now found.

#### 2. swat-model `dev`, 2026-12-14 to 2026-12-17: Jeff Arnold `c48007c`

The commit message reads: *"Many of the water allocation issues that Inkyung found were fixed.
I am still working on irrigation in the water allocation routines. Channel sediment budget
algorithms were simplified and changes made to outputs."*

- **Irrigation demand sets the applied amount (`actions`, `irr_demand`).** Each `irr_demand`
  action now sets `irrig%applied` and `irrig%runoff` from the day's demand
  (demand mm × `eff` × (1 − `surq`), and × `surq` for runoff). Water allocation is meant to
  reduce these when less is delivered. Through `.111` only an `unlim` source set them, from
  `irr.ops` `amt_mm`. As written, an `irr_demand` naming any other source irrigates even when
  no water-allocation object withdraws the water; the `ponding` branch uses a stale `irrop`
  (KD-111).
- **Water allocation (`wallo_*`, `water_allocation_module`).** HRU irrigation delivery moves
  from `wallo_pou_deliv` to `wallo_withdraw`, which now irrigates each HRU of an irrigation
  POU fed from a channel until the duty is used up. `wallo_start_day` again sums the HRUs'
  decision-table demand. An outside source (`osrc`) now takes its flow and concentrations
  from its `om_osrc.wal` row (`conc(1)%om_num`), not from the row at the source's own number.
  Output files are reformatted. Several index errors remain in the new channel-to-HRU code
  (KD-112); the author says this work is unfinished.
- **Channel bank and bed erosion (`sd_channel_sediment3`).**
  - The critical velocity for bank erosion is `vcr_coef` × `cov` × 0.265·exp(0.021·clay),
    with `vcr_coef` read from `hyd-sed-lte.cha`. It was 0.8 × `cov` × 0.87·exp(0.0202·clay),
    which ignored `vcr_coef`. A `vcr_coef` of 0 or near 0 puts bank erosion at its maximum
    and stops a Debug run (KD-109).
  - The `w_yr` overwrite (0.02) is removed, so the input value is used (part of KD-066).
  - The bank-erosion flow ratio uses `bankfull_flo` × the bankfull rate (it used the bankfull
    rate alone).
  - Bed erosion is 0.00001 × v/v_cr over half the channel length. It was
    0.0001 × (v/v_cr)^`bed_exp` over the full length.
  - A commented-out table sets parameters by stream order.
- **Channel sediment-budget output (`ch_sedbud_output`, `chord_sedbud_output`).** Rows and
  headers gain `order`, drainage area, slope and critical velocity. The order-summed table
  gains the channel count. The yearly total no longer adds December twice. The average-annual
  row ends with an unlabelled `w_yr` that is always 0 (KD-113).
- **Transplant LAI (`mgt_transplant`).** A transplanted plant starts with the LAI from its
  `transplant.plt` row. The line had been commented out, so LAI started at 0.
- **Calibration condition `str_order` (`cal_conditions`).** Channel parameter changes in
  `calibration.cal` can be limited to channels of one stream order.

#### 3. Effect on output: measured

`.111` and `.112` were built from their tags (gfortran 15.2, Release). The shipped decks were
run three ways, to separate code from data: `.111` on `.111` data, `.112` on `.111` data, and
`.112` on `.112` data. A fourth build, `74a1b43` (`.111` plus the dev sync), splits the dev
sync from the CSU fixes. The CSU validation decks were run on the same inputs. Their
`plants.plt` was converted to the 58-column layout, as for `.111`. Output files were compared
with line 1 skipped.

| Deck | `.111` → `.112` |
|---|---|
| refdata Ames_sub1 | Identical (all 33 files), with either deck version |
| refdata Clayton | Dev sync: identical. PR #195: 17 of 31 files move, slightly. Corn 13.085 → 13.097 t/ha (+0.09%), soybean 3.456 → 3.457, aeration-stress days 1.47 → 1.42 a year, plant transpiration +0.02 mm/yr. The `.112` deck (`wwht` `thawed_gro`) gives the same output: no HRU plants wheat |
| refdata Osu_1hru (paddy rice) | Dev sync: 14 of 51 files move, all channel sediment and water-allocation output (`wallo_*` reformatted; the deck has no water allocation). Bank erosion 6.9e-5 → 2.1e-4 t/yr and channel sediment out +0.03% (KD-109, KD-110). CSU fixes: only `diagnostics.out` (KD-108 wording). Rice, water balance and HRU output identical |
| Mead US-Ne1, US-Ne2, US-Ne3 and Riesel (CSU validation decks, not shipped) | Identical (all 35, 35, 35 and 33 files). Riesel `diagnostics.out` differs in the KD-108 wording only |
| Goodwater Creek Field 1 (CSU validation deck, not shipped), wheat at `temp_gro` | Wheat 1.42 → 1.43 t/ha (r 0.60 → 0.59), aeration-stress days 2.9 → 2.0 a year (PR #195). Corn 4.56, soybean 1.97 and weir bias −5.4% unchanged |
| Same, wheat at `thawed_gro` (PR #194 opt-in) | Wheat 2.37 t/ha (r 0.16, NSE −0.78 → −0.03); fraction of maturity heat units reached 0.79 → 1.01. Weir bias −6.2%, daily NSE 0.648 → 0.647. Corn and soybean unchanged |

The `.111` runs reproduced the `.111` scores in §4 `.111` exactly.

**Debug builds.** A Debug build of `294fec7` (the `.112` source except PR #197's message text)
stops on Osu_1hru on the first day. The cause is a floating-point underflow trap in
`sd_channel_sediment3` (KD-109, KD-110). A Debug `.111` build
also stops on Osu_1hru, on 2010-07-26, from an underflow in `aqu_1d_control` (aquifer nitrate
concentration). So Osu_1hru has not run to completion under Debug since at least `.111`. Mead and Riesel run to completion under that
Debug build.

#### 4. Moving a deck from `.111` to `.112`

- No input format changed. Decks that load on `.111` load on `.112`.
- To use the new dormancy, set the cold annual's `gro_trig` to `thawed_gro`. Do not run such a
  `plants.plt` on `.111` or earlier: there, `pl_grow` calls `pl_dormant` only for `temp_gro`,
  so a `thawed_gro` crop never goes dormant.
- Decks with crops under aeration stress in cool soil see less of it (PR #195). Recheck yields
  calibrated on `.110` or `.111` where winter or early-spring waterlogging matters.
- SWAT-deg channel decks: check `vcr_coef` in `hyd-sed-lte.cha`. It now sets the bank-erosion
  critical velocity, and a 0 (or a file whose columns predate it) gives maximum bank erosion.
  The input `w_yr` is now used, not 0.02.
- `ch_sedbud`, `chanbud_order` and the `wallo_*` output files have new columns; scripts that
  read them by position need updating.
- Decks with `irr_demand` actions: compare irrigation amounts with `.111` (KD-111).

#### 5. Status at `.112` of defects open at `.111`

| Defect | Status at `.112` |
|---|---|
| KD-108 `fert_parm_read` warning names `manure_om.frt` only | Fixed (PR #197) |
| KD-066 `sd_channel_sediment3` overwrites | Partly: the `w_yr = 0.02` overwrite is removed (`c48007c`); `cov = 1.0` is still assigned every call |
| KD-073 `irr_wallo` water applied that was never withdrawn | Still present (`irr_wallo` block unchanged) |
| KD-109 (new) bank-erosion critical velocity from `vcr_coef`, unguarded | Entered here (`c48007c`) |
| KD-110 (new) Osu_1hru `hyd-sed-lte.cha` in the rev 60.5 column meanings | Found here; the deck file is older than `.60` |
| KD-111 (new) `irr_demand` sets applied water from demand for every source | Entered here (`c48007c`) |
| KD-112 (new) water-allocation channel irrigation index errors | Entered here (`c48007c`) |
| KD-113 (new) average-annual `ch_sedbud` unlabelled INTEGER `w_yr` | Entered here (`c48007c`) |
| Other Open and Unverified rows | Unchanged: none of their files changed |

---

### [61.0.2.111-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.111-odav) — 2026-12-17

**[PR #188](https://github.com/CSU-OWSI/swatplus/pull/188)** (`merge_dev_main`) — *Merge updates to swat-model dev into main* ·
**[PR #189](https://github.com/CSU-OWSI/swatplus/pull/189) / [#190](https://github.com/CSU-OWSI/swatplus/pull/190)** (`fix_pl_fert`, through the helper `fix_pl_fert_main`) — *pl_fert: org_n is urea-type N; fertilize ponded water for every `carbon`* ·
**[PR #192](https://github.com/CSU-OWSI/swatplus/pull/192)** (`fix_pl_manure`) — *mallo_control: fix the remaining manure-allocation defects (#403 review)*

**Executables** — six zips: linux gnu and ifx, windows gnu and ifx, mac x86_64 gnu and ifort.
There is no mac arm64 build this time.

`.111` descends from `.110` (`main` at `574878c`). Net tag diff: **15 source files, +477 / −574;
4 `refdata/` files, +276 / −414** (plus `CMakeLists.txt` and `test/check_inputs.py`, outside this
document's scope). PR #188 brought swat-model `dev` up to `5d5a7a5` (2026-12-14) with six swat-model pull
requests (part 2). The two fix branches were also sent to swat-model `dev` as
[#402](https://github.com/swat-model/swatplus/pull/402) (`fix_pl_fert`) and
[#403](https://github.com/swat-model/swatplus/pull/403) (`fix_pl_manure`); both changes here
answer their reviews, and both were still open there at this release. PR #189 is shown merged
only because #190, which held the same commits on a helper branch, merged them: GitHub saw false
conflicts in #189 (two merge bases). PRs #187 (an earlier `dev` → `main` attempt) and #191
(`fix_mallo`, whose fixes moved into #192) were closed without merging.

#### 1. CSU changes

- **`fertilizer.frt` is for mineral fertilizer; `org_n` is urea-type N (PRs #189/#190,
  `pl_fert`, `fert_parm_read`).** Through `.110`, `pl_fert` treated `org_n` and `org_p` as
  organic matter. Under `carbon = 2` it added the full amount to the slow humus pool `hs` and,
  in the same loop, the `rtof` share to `tot`, so the soil received 1.5× the organic N and P
  applied at the default `rtof` 0.5, and `hs` P is never mineralized (KD-107, from `.107`
  #166/#170; reported in the swat-model #402 review). Under `carbon = 0` the `rtof` share went
  to fresh residue and the rest to active humus. Now:
  - `org_n` is urea-type N (urea, the urea part of UAN). It is hydrolyzed to ammonium the day it
    is applied, for every `carbon` value; `rtof` is not used. Under `carbon = 2` the urea carbon
    (C:N 0.43) is added to the day's soil CO₂ (`hsc_d%rsp_c`).
  - `org_p` (it should be 0 for a mineral fertilizer) goes to stable humus P (`hsta%p`) under
    `carbon = 0` and to `tot%p` under `carbon = 2`.
  - `fert_parm_read` writes a warning to `diagnostics.out` for any entry with `org_n` above
    0.466 (more than urea's N fraction) or any `org_p`, and tells the user to move manures and
    organic fertilizers to `manure_om.frt` and apply them with `manu`. That advice is incomplete:
    `manu` finds its product by name in `manure_db.frt` (KD-108, open). The old warning (nutrient fractions
    summing below 0.999 means organic matter) is gone: a mineral fertilizer's fractions need not
    sum to 1.
  - Reference data: manures removed from both `fertilizer.frt` files; `urea` and `46_00_00`
    written as `org_n` 0.46; `uan_28`, `uan_30`, `uan_32` added; `10_10_10` `min_p` 0.44 →
    0.044 (part 3 of §2.2).
- **Ponded water gets fertilizer under every `carbon` value (PR #190, `pl_fert_wet`; KD-035).**
  A gate left from `.79` added fertilizer to ponded water (wetlands, paddies) only under
  `carbon = 2`. It now always does; `org_n` goes to ammonia N in the water, `org_p` to sediment P,
  and under `carbon = 2` the urea carbon to soil CO₂.
- **Manure allocation works (PR #192, `mallo_control` and three related files; KD-106).** The
  `.107` fix (#167/#171) made the feature apply manure for the first time; the rest is fixed
  here. A decision-table `manure_demand` action read the HRU's table slots with the `lum.dtl`
  position (out of bounds: Debug stops at once, Release segfaulted); the `mgt_out` line used a
  stale plant index (crash with `mgtout = y`); `stor_init` was read but unused, and storage was
  zeroed every day, so manure could only be applied on the 1st of a month; `stor_max` was not
  enforced; tons and t/ha were mixed (`app_t_ha × area` tons are now withdrawn from storage, and
  pl_manure gets kg/ha); the `const2` application limit never counted applications; and the
  monthly and yearly output now show end-of-period storage. Test deck (Clayton with one demand):
  10 t/ha on 1, 2 and 3 April, then the 5.63 t/ha left in storage on 4 April.

#### 2. swat-model `dev`, 2026-12-09 to 2026-12-14

- **`plants.plt` in one 58-column layout, stop on a bad line
  ([#387](https://github.com/swat-model/swatplus/pull/387), Taci Ugraskan).** The reader now
  expects the same 58 columns (1–53, three lignin columns, `class`, description) for every
  `carbon` value; the lignin columns are used only under `carbon = 2`. Through `.110` a
  `carbon ≠ 2` deck used a 55-column layout without lignin. A NAM deck (`codes.bsn event ≠ 0`)
  may still use the older 55-column NAM layout; it gets lignin 0.12 and `plant_db` defaults
  for columns 28, 50, 52 and 53. A line that does not read (wrong column count, text in a number
  column, or a decimal in `days_mat` or `yrs_mat`) now stops the run and names the plant; before,
  the read error was ignored and the plant ran on defaults from the failing column on. This
  fixes KD-103: `Osu_1hru/plants.plt` was rewritten in the new layout with whole-number
  `days_mat`, and its plants load for the first time (part 3). `class` is also stored as the
  plant class used by calibration conditions (`pl_class`) for every deck, not only NAM decks.
- **Output guards per table ([#398](https://github.com/swat-model/swatplus/pull/398), Yoel
  Sevi; comments by Celray James Chawanda).** `lsu_output`, `hru_carbon_output` and
  `lsu_carbon_output` sum each table's totals only when that table is printed. No output change
  intended; none seen (part 3).
- **Channel sediment-budget output (Taci Ugraskan,
  [#368](https://github.com/swat-model/swatplus/pull/368),
  [#370](https://github.com/swat-model/swatplus/pull/370); merged as direct commits).** The
  `ch_sedbud` and `chanbud_order` headers gain the `ob_days` column that `.107` added to the
  rows (KD-072): from `ebank_t` on, every column was under the wrong label. `basin_sedbud_output`
  now runs only when the model has channels, so a deck without channels no longer writes stray
  `fort.3152`–`fort.3155` files.
- **Build ([#367](https://github.com/swat-model/swatplus/pull/367), Elio-SiChien).** The
  floating-point trap and run-time check flags of the Windows GNU build move to Debug, as on
  Linux and macOS. The Windows gnu Release zip no longer stops on a floating-point exception.
- [#401](https://github.com/swat-model/swatplus/pull/401) is CSU's `fix_check_inputs` (in `main`
  since `.107`); its two review commits (`glob.escape`, `--self-test`) arrive here. `test/` only.

#### 3. Effect on output: measured

`.110` and `.111` were built from their tags (gfortran 15.2, Release). The shipped decks were
run three ways, to separate code from data: `.110` on `.110` data, `.111` on `.110` data, and
`.111` on `.111` data. The CSU validation decks were run on the same inputs (their `plants.plt`
converted to the 58-column layout, as for `.110`). Output files were compared with line 1
skipped.

| Deck | `.110` → `.111` |
|---|---|
| refdata Ames_sub1 | Identical (all 25 files), with either deck version. Its `fert` lines name `null` (KD-074), so no `fertilizer.frt` row is read; the renamed `18_46_00` is in schedule `mgt_05`, which no land use runs. `diagnostics.out` loses the 11 old "fractions sum to" warnings |
| refdata Clayton | Identical (all 23 files), with either deck version. It applies only `mi_n` and `mi_p` (pure mineral N and P) |
| refdata Osu_1hru (paddy rice) | `.111` code cannot run the `.110` deck (55-column `plants.plt`), nor `.110` code the `.111` deck, so code and data move together. 30 of 43 files differ. The rice parameters load for the first time (KD-103): average yield 0.79 → 1,826 kg/ha a year (1.3–3.5 t/ha per harvest), plant N uptake 0.1 → 22.9 kg/ha, aeration-stress days 113 → 0, N-stress days 0 → 33, temperature-stress days 31 → 13. Plant transpiration 167 → 380 mm/yr, soil evaporation 291 → 197, surface runoff 639 → 559, water yield 640 → 560. Most harvests still come at 5–19% of heat units, several on 1 January, and the decision table still issues a planting every day of the season (about 2,058, as in `.110`): the deck's management needs review now that its plants load |
| Mead US-Ne1, US-Ne2, US-Ne3 and Riesel (CSU validation decks, not shipped) | Identical (all 27, 27, 27 and 25 files) |
| Goodwater Creek Field 1 (CSU validation deck, not shipped) | Identical scores (wheat 1.42, corn 4.56, soybean 1.97 t/ha; weir bias −5.4%). It applies only pure mineral N and P |

The `.110` runs reproduced the `.110` scores in §4 `.110` exactly.

#### 4. Moving a deck from `.110` to `.111`

- **`plants.plt` must have 58 columns for every `carbon` value** (swat-model #387). A
  `carbon = 0` deck in the `.110` 55-column layout stops with "plants.plt could not be read":
  add `avg_lig_frac`, `ab_lig_frac` and `bg_lig_frac` after column 53 (any value; read but not
  used unless `carbon = 2`). Write `days_mat` and `yrs_mat` as whole numbers. A deck that ran
  before may have been running on default plant parameters (KD-103); compare its results.
- **`fertilizer.frt` `org_n` is now urea-type N.** It reaches the soil as ammonium the day it is
  applied, under every `carbon` value. A deck whose own `fertilizer.frt` carries manures or other
  organic fertilizers with `org_n` or `org_p` gets a warning for each such row, and that organic
  N now acts as ammonium: move those entries to `manure_db.frt` (with their `manure_om.frt`
  composition) and apply them with `manu`.
  Urea written as `min_n` with `nh3_n` 1 gives the same N as `org_n` 0.46; `org_n` adds the CO₂.
- Decks fertilizing ponded water under `carbon = 0` now add that fertilizer (KD-035).
- Decks using manure allocation (`manure_allo.mnu`): results before `.111` should not be used
  (crashes, and manure only on the 1st of a month); set `stor_init` and `stor_max` deliberately,
  as both now apply.
- `ch_sedbud` and `chanbud_order` files have one more labelled column; scripts that read them by
  position were reading mislabelled columns before.

#### 5. Status at `.111` of defects open at `.110`

| Defect | Status at `.111` |
|---|---|
| KD-035 `pl_fert_wet` gate | Fixed (PR #190) |
| KD-072 `ch_sedbud` header one column short | Fixed (swat-model #368) |
| KD-103 `Osu_1hru` plants never load | Fixed (swat-model #387: the deck in the 58-column layout, and the reader stops on a read error) |
| KD-106 manure allocation | Fixed (PR #192) |
| KD-107 (new) organic N and P from `fertilizer.frt` added 1.5× under `carbon = 2` | Entered `.107` (#166/#170), fixed here (PRs #189/#190) |
| KD-074 Ames_sub1 `fert` lines name `null` | Still present. `.111` renamed `8_46_00` to `18_46_00` in `mgt_05`, but that name sits in the application-method column and the schedule is unused |
| KD-104 `pl_manure` `rtof` share to `tot` under `carbon = 0` | Still present (`pl_manure` unchanged) |
| KD-108 (new) `fert_parm_read` warning names `manure_om.frt` only | Entered here (PR #190) |
| Other Open and Unverified rows | Unchanged: none of their files changed |

---

### [61.0.2.110-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.110-odav) — 2026-12-14

**[PR #184](https://github.com/CSU-OWSI/swatplus/pull/184)** (`fix_leaf_gro_stress`) — *pl_leaf_gro: limit leaf-area growth by the most limiting stress*
**[PR #185](https://github.com/CSU-OWSI/swatplus/pull/185)** (`fix_aeration_root_zone`) — *pl_waterup: compute aeration stress from the root zone, not the whole profile*
**[PR #186](https://github.com/CSU-OWSI/swatplus/pull/186)** (`fix_aeration_root_zone`) — *pl_waterup: describe the per-layer aeration method, drop the EXPERIMENT label* (comments only)

**Executables** — seven zips: linux gnu and ifx, windows gnu and ifx, mac x86_64 gnu and
ifort, and **mac arm64 gnu**, which is back for the first time since `.106`.

`.110` descends from `.109` (`main` at `e2b60cb`). The tag diff is exactly the three PRs:
**2 source files, +35 / −5** (`pl_leaf_gro.f90`, `pl_waterup.f90`); no `refdata/` change. The
two fixes ship together: the leaf fix alone lowered Goodwater winter wheat (see part 2), and
the aeration fix is what lets it help. No swat-model `dev` work arrived. swat-model `dev` has
moved from `6afbde2` to `07c72ce`, but what it gained is CSU's own `fix_manu_db`, `fix_prf_swc`
and `fix_pl_waterup` (swat-model #399, #400, #405, all in `main` since `.107`/`.108`) and two
commits by Taci Ugraskan on the channel sediment-budget output (`ob_days` in its headers;
`basin_sedbud` printed only when channels exist). Those two are not in `.110`.

#### 1. CSU changes

- **Leaf-area growth limited by the most limiting stress (PR #184, `pl_leaf_gro`; KD-101).**
  The daily LAI increment was multiplied by `Sqrt(strsw)`, water stress only, so temperature,
  N, P, aeration and salt stress slowed biomass but never leaf growth. It now uses
  `Sqrt(reg)`, as SWAT2012 `grow.f` did; `reg` is the minimum of the six stresses, set by
  `pl_biomass_gro` earlier the same day. Present from the initial import (`df07e3f`,
  2024-03-05).
- **Aeration stress from the root zone, layer by layer (PRs #185, #186, `pl_waterup`;
  KD-102).** Aeration stress was computed from the whole profile's water above field
  capacity, `(sw − sumfc)/(sumul − sumfc)`. Water below the roots counted, and a dry layer
  could cancel a saturated one. It is now the root-weighted mean of each rooted layer's own
  saturation `(st − fc)/(ul − fc)`, limited to 0–1; the layer holding the root tip counts
  for its rooted thickness, and layer 1 always counts. The stress formula and each plant's
  `aeration` threshold are unchanged. Present from the initial import. PR #186 only rewrites
  the comment.

#### 2. Effect on output: measured

`.109` and `.110` were built from their tags (gfortran 15.2, Release), plus `b33e608` (`.109`
with PR #184 only) to separate the two fixes, and run on the same inputs. Output files were
compared with line 1 skipped.

| Deck | `.109` → `.110` (leaf fix alone, `b33e608`, in brackets) |
|---|---|
| refdata Ames_sub1 | Corn 14.35 → 14.26 t/ha (all from the leaf fix; no aeration stress). Plant transpiration 589 → 585 mm/yr, soil evaporation 463 → 466 |
| refdata Clayton | Corn 13.43 → 13.09 t/ha (13.28), soybean 3.50 → 3.46 (3.33). Plant transpiration 412 → 407 mm/yr |
| refdata Osu_1hru (paddy rice) | Rice 4.10 → 0.79 kg/ha (0.77; corrected 2026-12-17 from t/ha, the `hru_pw` yield column is kg/ha), peak LAI 4.87 → about 0.5. Plant transpiration 491 → 167 mm/yr, soil evaporation 165 → 291, water yield 548 → 640. **Not a test of rice:** this deck's `plants.plt` rows never load (KD-103), so the rice runs on `plant_db` defaults, including `aeration` 0.2 instead of the file's 1.0. Flooded, it is near total aeration stress (strsa ≈ 0.01) for about 100 days a season in every version. Before `.110` that stress cut only biomass; now it also stops leaf growth |
| Mead US-Ne1, US-Ne2, US-Ne3 and Riesel (CSU validation decks, not shipped) | Small changes (21 of 26 files differ, 20 of 24 at Riesel). Soil-water RMSE .0492/.0459/.0492 → .0492/.0458/.0490; ET bias +.455/+.307/+.123 → +.451/+.304/+.122; corn −0.01 to −0.06 t/ha; Riesel runoff 188.9 mm/yr unchanged |
| Goodwater Creek Field 1 (CSU validation deck, not shipped) | Wheat 0.35 → 1.42 t/ha (r with observed .76 → .60); corn 4.08 → 4.56 (r .78 → .84); soybean 1.46 → 1.97 (r .71 → .64). Aeration-stress days 49 → 3 a year. Weir runoff bias −6.4% → −5.4%; NSE yearly .713 → .718, monthly .794 → .796, daily .648 → .648. ET 702 → 700 mm/yr |

The `.109` runs reproduced the `.109` scores in §4 `.109` exactly. The Goodwater values
match those measured on the merge branch before the PRs (2026-12-10). There, the leaf fix
without the aeration fix dropped wheat to 0.15 t/ha, which is why the two ship together.

#### 3. Moving a deck from `.109` to `.110`

- No input-format change; `.109` decks run unchanged.
- Every deck with growing plants can change. Expect slightly lower yields and transpiration
  where N, P or temperature stress is common (shipped decks: −0.6% to −2.5% corn), and higher
  yields where wet subsoil caused aeration stress before (Goodwater). A crop under sustained
  aeration stress (flooded crops with a low `aeration` threshold) now also loses leaf area,
  and much more yield: check `aeration` for paddy and wetland crops.
- Recalibrate plant parameters calibrated against `.109` or earlier, especially `lai_pot`,
  `bm_e` and `aeration`.

#### 4. Status at `.110` of defects open at `.109`

Only `pl_leaf_gro.f90` and `pl_waterup.f90` changed: KD-101 and KD-102 are fixed, and no
Open or Unverified row is in those files. KD-103 was found while measuring this release.
It is open, and it affects the shipped Osu_1hru deck.

---

### [61.0.2.109-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.109-odav) — 2026-12-11

**[PR #183](https://github.com/CSU-OWSI/swatplus/pull/183)** (`fix_days_mat`) — *Use a negative days_mat as heat units to maturity, as documented*

**Executables** — six zips: linux gnu and ifx, windows gnu and ifx, mac x86_64 gnu and ifort.
As at `.108`, there is no mac arm64 build.

`.109` descends from `.108` (`main` at `d0ecbb5`). The release has one PR, and the tag diff is
exactly that PR: **1 source file, +2 / −2** (`plant_init.f90`); no `refdata/` change. No
swat-model `dev` work arrived: swat-model `dev` is still at `6afbde2`, which `.108` already
contains. PR #183 went straight from its branch into `main`; PR #178, an earlier PR for the
same branch from the `fgeter` fork, was superseded and never reached `main`.

#### 1. CSU change

- **Negative `days_mat` honoured (PR #183, `plant_init`; KD-100).** A negative `days_mat` in
  `plants.plt` is documented as heat units to maturity (−`days_mat`, °C·days). `plant_init`
  set `phumat = -pcom%plcur%phumat`, but `phumat` is still 0 at that point, so it stayed 0.
  `pl_nut_demand` adds heat units only when `phumat > 0.1`, so the plant never developed: no
  growth stages and no yield. `pl_partition` also divides `phuacc` by `phumat` (line 47) on
  every day the plant grows; Debug builds stop there with SIGFPE, and Release continues with a
  NaN. `phumat` is now `-Real(days_mat)`. The defect was present from the initial import
  (`df07e3f`, 2024-03-05). Plants with `days_mat` ≥ 0 are unchanged, and none of the three
  shipped decks has a negative value.

#### 2. Effect on output: measured

This is the first release in this document checked by a comparison run of consecutive tags.
`.108` and `.109` were built from their tags (gfortran 15.2, Release) and run on the same
inputs; output files were compared with line 1 (the version stamp) skipped.

| Deck | `.108` → `.109` |
|---|---|
| refdata Ames_sub1, Clayton, Osu_1hru | Identical (all 25, 23 and 43 output files) |
| Mead US-Ne1, US-Ne2, US-Ne3 and Riesel (CSU validation decks, not shipped) | Identical (all 27, 27, 27 and 25 output files) |
| Goodwater Creek Field 1 (CSU validation deck, not shipped; winter wheat `days_mat` −2300) | Wheat 0 → 0.35 t/ha (r with observed yields .76), fraction of heat units at harvest 0 → 0.79. Plant transpiration 288 → 331 mm/yr, soil evaporation 407 → 372, ET 696 → 702. Weir runoff bias −4.1% → −6.4% (daily NSE .647 → .648). Corn unchanged; soybean 1.45 → 1.46 t/ha |

The `.108` runs reproduced the scores recorded for `.108` on 2026-12-10 exactly. Wheat reaches
only 0.79 of its heat units because `pl_dormant` resets a cold annual's accumulated heat units
to 0 when winter dormancy ends, and its yield stays well below the observed ~2.5 t/ha.

#### 3. Moving a deck from `.108` to `.109`

- No input-format change; `.108` decks run unchanged.
- Output changes only for decks with a negative `days_mat` in `plants.plt`. Those plants now
  grow; before `.109` they never developed, and a Debug build stopped in `pl_partition`.
  Results from such decks before `.109` should not be used.
- A fall-planted crop given heat units this way reaches about 0.8 of them by harvest (see
  part 2): calibrate with that in mind.

#### 4. Status at `.109` of defects open at `.108`

Unchanged: only `plant_init.f90` changed, and it fixes KD-100, which was not yet recorded.

---

### [61.0.2.108-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.108-odav) — 2026-12-09

**[PR #172](https://github.com/CSU-OWSI/swatplus/pull/172)** (`ci/release-per-build`) — *CI: release each build's zip from its own matrix job* ·
**[PR #175](https://github.com/CSU-OWSI/swatplus/pull/175)** (`ci/macos15-win-ifx`) — *CI: re-enable Windows ifx, macOS runners macos-26 + macos-15-intel* ·
**[PR #173](https://github.com/CSU-OWSI/swatplus/pull/173) / [#176](https://github.com/CSU-OWSI/swatplus/pull/176)** (`fix_soil_zmx`) — *Honour dp_tot in soils.sol as the soil's root-restricting depth* ·
**[PR #174](https://github.com/CSU-OWSI/swatplus/pull/174) / [#177](https://github.com/CSU-OWSI/swatplus/pull/177)** (`fix_pl_waterup`) — *pl_waterup: SWAT2012 uptake compensation and 25%-of-AWC low-water reduction*

**Executables** — six zips: linux gnu and ifx, windows gnu and ifx, mac x86_64 gnu and ifort.
There is no mac arm64 build: the `macos-26` jobs again got no runner, and PR #175 added the
`macos-15-intel` jobs so that a release still gets macOS zips when that happens. The Windows
ifx build returns (PR #175), with the Intel and MSVC runtimes linked statically.

`.108` descends from `.107` (`main` at `54d790d`). The release lists five PRs; #172 and #175
change only `.github/workflows/build.yml`. The two fix PRs, #173 and #174, were merged into
same-named CSU-OWSI branches that #176 and #177 then merged into `main`. Each fix branch had
swat-model `dev` merged in up to `6afbde2` (2026-12-09), so they also carry **19 swat-model
pull requests** that no PR in the release body names. Net tag diff: **59 source files,
+1,833 / −1,341**; no `refdata/` change.

#### 1. CSU changes

- **`dp_tot` honoured (PR #173/#176, `hydro_init`).** `soils.sol dp_tot` is read into
  `soil%zmx`, but `hydro_init` overwrote it with the profile bottom for every HRU, so only
  `plants.plt rt_dp_max` limited roots. It is now kept when 0 < `dp_tot` ≤ profile bottom, and
  `pl_root_gro` caps roots at the lesser of the two. On tiled HRUs `soil%zmx` is also the
  impermeable-layer depth used by `swr_percmain` and `swr_drains`, so a shallower `dp_tot` moves
  that reference too. No change where `dp_tot` equals the profile bottom, which is the case
  for all three shipped fixtures; Mead and Riesel ran byte-identical. In CSU validation on the
  Goodwater deck, with its restrictive layer entered, runoff bias went from −39.6% to −4.2%.
- **Plant water uptake (PR #174/#177, `pl_waterup`).** Restores the SWAT2012 (`swu.f`) rules:
  a layer compensates `epco` times the demand the layers above *failed to supply* (the old
  form compensated for all demand above whatever was supplied, so `epco` had almost no effect
  above ~0.05, and layer 2 had full compensation); and uptake from a layer below 25% of its
  available water is multiplied by `exp(5·(4·st/fc − 1))` (0.37 at 20%, 0.0067 at wilting
  point). No input change. Moves output for every deck with plants: in the PR's test deck
  transpiration fell 28 mm/yr, soil evaporation rose 26 mm/yr, corn −5%, soybean −10%.

#### 2. swat-model `dev`, 2026-12-02 to 2026-12-09

**gwflow heat transport ([#389](https://github.com/swat-model/swatplus/pull/389), R. Bailey's
[#364](https://github.com/swat-model/swatplus/pull/364)).** Most of the line count
(`gwflow_output` alone is +992 / −617). #389 applies #364 and then re-applies five `dev`
commits #364 would have reverted: aquifer delay in days (`gw_delay_days`), `ch_temp` summing
over all routing units with a per-channel shade factor, average-annual gwflow output when the
run ends on day 0, storage change divided by years, and `print.prt` switches applied before
files open. It also fixes the solute zeroing loop index and allocates the grid solute totals.
**Temperature:** with gwflow and `gw_heat_flag = 1`, `ch_temp` mixes land-phase heat into the
gwflow channel heat, and `ch_watqual4` and `sd_channel_control3` use that temperature. All
other decks keep the air-temperature estimate `5 + 0.75·tave` in water quality; `ch_temp`
still runs for them.

**Aquifer indexing ([#395](https://github.com/swat-model/swatplus/pull/395),
[#396](https://github.com/swat-model/swatplus/pull/396), merged through `main` and #397).**
`aqu_initial` took the starting water table from `aqu_d(iaqdb)` — indexed by aquifer but
given the `aquifer.aqu` record number — and `aqu_read_init_cs` read pesticide and pathogen
starting values from `aqudb(iaq)`, the reverse mistake. Any deck whose aquifer numbers and
record numbers differ started aquifers from the wrong record (or out of bounds).

**Pesticides (Vahid Rafiei).**
- [#308](https://github.com/swat-model/swatplus/pull/308): `pest_pesty` kd and `swr_depstor`
  organic matter read `soil1%tot(1)%c`, which is 0 under `carbon = 0` (KD-018) and a kg/ha
  mass under `carbon = 2`. Both now use `cbn(1)`. Under `carbon = 0` no pesticide left an HRU
  on sediment before this.
- [#341](https://github.com/swat-model/swatplus/pull/341),
  [#325](https://github.com/swat-model/swatplus/pull/325): the reservoir pesticide mixing
  velocity was `MW·φ`; it is now the documented `MW^−2/3·φ·69.35/365`, as in channels — about
  five orders of magnitude slower — and uses the reservoir's own `sediment.res` record.
- [#329](https://github.com/swat-model/swatplus/pull/329): channel initial bed pesticide takes
  its active depth from the pesticide's own record; the pathogen initial set uses its own index.
- [#333](https://github.com/swat-model/swatplus/pull/333),
  [#307](https://github.com/swat-model/swatplus/pull/307),
  [#332](https://github.com/swat-model/swatplus/pull/332) (output only): balance stocks and
  wash-off summed over all plants; five yearly accumulators reset after each yearly row (the
  two channel ones compounded about 365-fold a year and overflowed in 13–15-year runs); two
  header names separated.

**Pathogens (Vahid Rafiei).**
- [#348](https://github.com/swat-model/swatplus/pull/348): the land routines read parameters
  from the record at the HRU's `path_hru.ini` set number instead of the pathogen's own.
- [#355](https://github.com/swat-model/swatplus/pull/355): `path_ls_runoff` removed the whole
  surface-layer store every day, with or without runoff; the sediment term is floored at 0.
- [#347](https://github.com/swat-model/swatplus/pull/347),
  [#357](https://github.com/swat-model/swatplus/pull/357) (output only): flux columns no longer
  print 0 in monthly/yearly/average-annual rows; the yearly balance is reset after its row.

**Performance, no output change intended (Yoel Sevi, [#374](https://github.com/swat-model/swatplus/pull/374)–[#377](https://github.com/swat-model/swatplus/pull/377)).**
Early return from carbon/LSU output routines whose tables are all off; incoming-hydrograph
resets only for objects with inflows; empty residue pools skipped in `cbn_rsd_transfer` and
`cbn_surfrsd_decomp`; the underflow guards in the mass and hydrograph `*` operators inlined.
The PRs report identical output on their test models.

[#386](https://github.com/swat-model/swatplus/pull/386) (reservoir surface area at principal
volume) reached `main` here too, but `res_initial` already had that change from `dev` in
`.107`; it adds nothing.

#### 3. Moving a deck from `.107` to `.108`

- No input-format change; `.107` decks run unchanged.
- Expect output to move for every deck with plants (water uptake), and for decks with
  `dp_tot` above the profile bottom, gwflow heat transport, pesticides, pathogens, or aquifer
  numbers that differ from their record numbers.
- Pesticide and pathogen yearly and average-annual output from `.107` and earlier is not
  comparable: several columns were cumulative, zero, or truncated.
- Check `dp_tot` in `soils.sol`: placeholder values now limit rooting (one CSU watershed
  deck has seven soils at 25.4 mm).

#### 4. Status at `.108` of defects open at `.107`

| Defect | Status at `.108` |
|---|---|
| `carbon = 0`: `soil1%tot` zero after initialization unless carbon output printed (`.67`, KD-018) | Still present, but `pest_pesty` and `swr_depstor` no longer read it (swat-model #308) |
| Other rows of the `.107` table | Unchanged: none of their files changed |

---

### [61.0.2.107-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.107-odav) — 2026-12-04

**[PR #162](https://github.com/CSU-OWSI/swatplus/pull/162) / [#163](https://github.com/CSU-OWSI/swatplus/pull/163)** (`fix_manu_db`) — *Fixed manure_db names and removed unneeded document* ·
**[PR #164](https://github.com/CSU-OWSI/swatplus/pull/164) / [#168](https://github.com/CSU-OWSI/swatplus/pull/168)** (`fix_prf_swc`) — *Correct the calculation of prf_swc in hru_cpool_stat* ·
**[PR #165](https://github.com/CSU-OWSI/swatplus/pull/165) / [#169](https://github.com/CSU-OWSI/swatplus/pull/169)** (`fix_check_inputs`) — *check_inputs.py runs from anywhere* ·
**[PR #166](https://github.com/CSU-OWSI/swatplus/pull/166) / [#170](https://github.com/CSU-OWSI/swatplus/pull/170)** (`fix_pl_fert`) — *fix_pl_fert calculation and assignments* ·
**[PR #167](https://github.com/CSU-OWSI/swatplus/pull/167) / [#171](https://github.com/CSU-OWSI/swatplus/pull/171)** (`fix_pl_manure`) — *fix_pl_manure to handle manure through pl_manure instead of pl_fert*

**Executables** — none. The release workflow run for the tag
([47367081365](https://github.com/csu-owsi/swatplus/actions/runs/47367081365)) built
linux/gnu, linux/ifx, mac arm64/gnu and windows/gnu successfully, but the mac x86_64/ifort job
was never picked up by a GitHub-hosted runner ("not acquired … after multiple attempts"), the
run failed, and the Release job that uploads assets was skipped. At the time of writing the
release page has no downloads. Re-running the failed job should publish them.

The release lists ten CSU PRs. They account for **7 source files**. The net tag diff is
**97 source files, +1,997 / −919**, and 5 `refdata/` files (+343 / −335). The other 90
source files are swat-model `dev` work from 2026-09-30 to 2026-11-28, and **none of it is
named in the release body**. It includes a new USLE C factor, rewritten plant partitioning,
senescence and dormancy, a new channel bank-erosion model, and a `plants.plt` layout that
`.106`-era files no longer satisfy. This is the second consecutive release in which most of
the change arrived through a sync rather than the PRs listed.

#### 1. How the release was built: the history rewrite

`.107` is not descended from `.106`. Between the two releases the repository's `main` was
rebuilt on swat-model's history:

1. **The big sync was squashed upstream.** `.106`'s content came from `393a3e3`, the head of
   swat-model PR #254, which swat-model squash-merged as `23861d3` (identical tree; §4 `.106`).
   The CSU fork's own history, including 1,097 rewritten copies of swat-model commits made
   during earlier syncs, therefore stayed outside swat-model `dev`.
2. **[swat-model PR #380](https://github.com/swat-model/swatplus/pull/380)** (Celray James
   Chawanda, merged 2026-11-17, "Merge the csu-owsi fork history without duplicated
   commits", replacing the closed [#365](https://github.com/swat-model/swatplus/pull/365))
   merged the fork's `main` at `dae283f` (the `.106` tag) into `dev`, with each duplicate
   replaced by its original and Frank Geter's late-May commits, which appeared twice, kept
   once. It adds 157 of Frank's commits with original authorship and dates, plus 44 merges.
   Its net change to `dev` is the two `wq_*` zero-residence guards (the PR #161 change that
   `dev` lacked; §4 `.106`) and three notebook metadata lines.
3. **csu-owsi `main` was reset to swat-model `dev`** at `43ce545` (2026-11-28), and the five
   CSU PR pairs were merged on top (2026-12-02 to 2026-12-04). The tag commit is `2031db8`,
   the merge of PR #171.

Consequences for anyone working with the repository:

- **The tags `.60`–`.106` are unchanged** (same commits as in §5). The tag commits of
  `.60`–`.90` are ancestors of `.107`; those of `.60.1`, `.60.2` and `.91`–`.106` are not. Their
  content is in `.107`, but through rewritten commits with different hashes (for example the
  `.99` nitrate/ammonium fix is `5aa6ab1` under `.106` and `c4b4287` under `.107`).
- **`git log 61.0.2.106-odav..61.0.2.107-odav` is misleading** (315 commits, most of them
  Frank's July–September commits under their new hashes), and GitHub's compare view reports
  the two tags as *diverged*, 315 ahead and 1,326 behind. The release body's "Full
  Changelog" link compares against `.90`, the last tag that is an ancestor. **Only the tree
  diff `.106` → `.107` is meaningful**, and it is what this section describes.
- A clone that has `.106`-era branches will see them as unrelated to the new `main`. Rebase
  or re-branch from `.107` rather than merging.

Attribution of the net diff: `61.0.2.106-odav` → `43ce545` is swat-model's work (90 source,
4 `refdata/` files); `43ce545` → `61.0.2.107-odav` is exactly the CSU PRs (7 source files,
1 `refdata/` file, `test/check_inputs.py`, `sub_dict.txt`).

#### 2. CSU changes: five fixes, each merged as a pair of PRs

Each change was merged twice. First a contributor PR from `fgeter` went into a same-named
branch on csu-owsi (#162, #164–#167). Then an `odav` PR merged that branch into `main`
(#163, #168–#171). The second PR of each pair adds nothing beyond the first. Together they
change **7 source files (+162 / −68)**, **1 `refdata/` file (±80)** and `test/check_inputs.py`, and
delete the stray `sub_dict.txt` (599 lines) from the repository root.

**[PR #166](https://github.com/CSU-OWSI/swatplus/pull/166) → [PR #170](https://github.com/CSU-OWSI/swatplus/pull/170)** (`fix_pl_fert`) — *fix_pl_fert calculation and assignments*

`pl_fert` (the `fert` operation, the decision-table fertilizer action and continuous fertilization) changes in two ways.

- **CENTURY (`carbon = 2`): no more invented carbon.** For a `fertilizer.frt` entry with
  `forgn > 0` or `forgp > 0`, `.106` assumed a 10:1 C:N (`org_frt%c = forgn · frt_kg · 10`).
  It put (1 − `rtof`) of that organic matter into slow humus and a second (1 − `rtof`) into the
  metabolic and structural litter pools. The structural share was further copied 17.5% into
  `lig` and 82.5% into `nonlig`. So the organic N and P credited to `hs` + `meta` + `str` was
  2(1 − `rtof`) of the amount applied. That equals the application only at the default
  `rtof = 0.5`, and `lig` received extra on top. The carbon had no source in the input,
  because `fertilizer.frt` has no carbon column. From `.107` the organic N and P go to
  **slow humus only** (`hs%n`, `hs%p`), and no carbon is added. Decks that apply manure-like
  entries from `fertilizer.frt` with `fert` lose the carbon those applications used to add.
- **Static carbon (`carbon = 0`): active humus P was being overwritten.** The line

  ```fortran
  -          soil1(j)%hact(l)%p = soil1(j)%hsta(l)%p + (1. - rtof) * fr_ly * frt_kg * fertdb(ifrt)%forgp
  +          soil1(j)%hact(l)%p = soil1(j)%hact(l)%p + (1. - rtof) * fr_ly * frt_kg * fertdb(ifrt)%forgp
  ```

  replaced the active humus P of layers 1–2 with the *stable* humus P plus the new organic P,
  every time a fertilizer with `forgp > 0` was applied. It dates from 2024-12-09 (`191fbcb`)
  and is present at every release from `.60` to `.106`. Its effect depends on how far apart
  the two pools are, but stable humus is normally the larger one, so labile organic P was
  inflated at each organic-P application.

The companion change is in `fert_parm_read`. It writes a warning to the diagnostics file for
any `fertilizer.frt` entry that has `forgn > 0` and nutrient fractions summing to less than
0.999. Such an entry is probably a manure, and its carbon is now not represented. The warning
says to move it to `manure_om.frt` and apply it with `manu`. A pure synthetic fertilizer sums
to 1.0, and a mineral blend has `forgn = 0`, so neither warns.

**[PR #167](https://github.com/CSU-OWSI/swatplus/pull/167) → [PR #171](https://github.com/CSU-OWSI/swatplus/pull/171)** (`fix_pl_manure`) — *fix_pl_manure to handle manure through pl_manure instead of pl_fert*

Three commits, all dated 2026-09-22.

- **`pl_manure` conserves organic N (CENTURY).** This is the `meta_n` defect `.87` introduced
  (§4, `.87`). `.106` set `meta_n = org_c · rtof · forgn · meta_fr`, kilograms of *carbon* times
  a per-kilogram-of-*manure* fraction, and gave structural litter `fr_mass · forgn − meta_n`, the
  whole application minus `meta_n`. Slow humus had already received (1 − `rtof`) of it. So
  `hs` + `meta` + `str` received (2 − `rtof`) of the applied organic N, **1.5× at the default
  `rtof = 0.5`**, and the metabolic share was shrunk by the factor `fcbn`. `.107` computes
  `fresh_n = rtof · org_n`, gives `meta` `fresh_n · meta_fr` and `str` the rest of `fresh_n`.
  The commit message's example (`mw_bf_sd`) gives 4.40 kg N/ha into the metabolic pool before
  and 21.65 after. This moves output for **every CENTURY deck with a `manu` operation, a
  decision-table `manure` action, or grazing** (grazing has gone through `pl_manure` since
  `.96`). §4 `.87` described the `meta`/`str` split as N-conserving and listed the `hs`
  credit separately as carried over. Taken together, `hs` + `meta` + `str` received 1.5× the
  applied organic N at the default `rtof` from `.87` to `.106`. (The `man` pool is credited
  with the full organic N as well, before and after, as a separate record.)
- **Manure allocation goes through `pl_manure`.** `mallo_control` applied manure drawn from a
  manure-allocation source with `pl_fert`, using the source's `fertilizer.frt` entry.
  `manure_allocation_read` now also resolves the source name to a `manure_om.frt` entry
  (through `manure_db.frt`'s `org_min` column, or directly), stops the run if it can't, and
  `mallo_control` calls `pl_manure`. An unset application method now defaults to surface
  application, where `chemapp_db(0)` would have buried it all in layer 2.
- **Manure allocation could not run at all.** In `mallo_control`, both the first-of-month
  production step and the availability test read `src(isrc)` while `isrc` was still 0. The
  first manure transfer therefore stopped with an array-bound error on a bounds-checked build
  (and read out of bounds otherwise). Later passes compared the previous demand's amount with
  the previous source's storage. Production also added January's amount every month and
  credited only one source. The rewrite loops over every source, uses `prod_mon(time%mo)`,
  takes `min(demand, storage)`, and accumulates `withdr` across demands. No shipped deck has a
  `manure_allo.mnu`, so only decks using manure allocation are affected.

**[PR #164](https://github.com/CSU-OWSI/swatplus/pull/164) → [PR #168](https://github.com/CSU-OWSI/swatplus/pull/168)** (`fix_prf_swc`) — *Correct the calculation of prf_swc in hru_cpool_stat*

Output only. The profile row (`soil_lyr = −1`) of `hru_cpool_stat.txt`/`.csv` summed each
layer's `tot_sw` (mm/mm) and divided by profile depth (mm), so `prf_swc` came out near 10⁻³.
It is now thickness-weighted, giving the depth-averaged volumetric water content (wilting
point included).

**[PR #162](https://github.com/CSU-OWSI/swatplus/pull/162) → [PR #163](https://github.com/CSU-OWSI/swatplus/pull/163)** (`fix_manu_db`) — *Fixed manure_db names and removed unneeded document*

`refdata/Ames_sub1/manure_db.frt`: 80 rows, the 16 entries each of regions `np`, `nw`, `se`,
`sp` and `sw`, had a trailing underscore in their name (`np_bf_lq_`), so a `manu` operation or
grazing record naming `np_bf_lq` matched nothing. Data only. Ames_sub1 grazes with
`dairy_fr`/`beef_fr` and uses none of the renamed entries, so its output does not move. The "unneeded document" is `sub_dict.txt`,
a Python-dict listing of subroutine file names in the repository root.

**[PR #165](https://github.com/CSU-OWSI/swatplus/pull/165) → [PR #169](https://github.com/CSU-OWSI/swatplus/pull/169)** (`fix_check_inputs`) — *check_inputs.py can run from anywhere*

Tooling only. `test/check_inputs.py --repo` now defaults to the repository the script lives in
instead of the current directory.

#### 3. swat-model `dev`: Jeff Arnold's direct commits and swat-model PR #293

Four commits were pushed straight to swat-model `dev` by Jeff Arnold, with no PR and no
description beyond the subject line: **`def20c0`** "C factor and water allocation bug fixes"
(2026-09-30, 32 files), **`9360565`** "11/10 updates" (28 files), **`e8cbd13`** "Update
sd_channel_module.f90" and **`d40ccc4`** "Bug fixes and plant partition updates" (2026-11-18,
13 files). `def20c0` was made from an older copy of several files. It did not compile, and it
undid swat-model #259's sediment-budget fixes. **[swat-model PR #293](https://github.com/swat-model/swatplus/pull/293)**
(Taci Ugraskan, 2026-10-06) made `dev` compile again, restored #259, removed a `pk_rto = 1.`
debug override that had come back (peak flow equal to the daily mean; the PR's Osu_1hru
average-annual channel `sed_out` went 185 → 646 t/yr), added Jeff's `irr_wallo` decision-table
action, and introduced the new `plants.plt` reader. The content below was reconstructed from
the diffs and checked at `43ce545`. Several intermediate states were replaced by later
commits; only what survives is described.

**USLE C factor (all decks).** `ero_cfactor` drops both earlier methods (the `cvm_com`/`usle_c`
minimum-C method and the cover/height method) and computes, per plant,

```fortran
rsd_sumfac = rsd_sumfac + 2. * pldb(idp)%ero_rsdfac * (pl_mass(j)%abg_rsd(ipl)%m + 1.) / 1000.
ab_gr_t    = ab_gr_t    + pldb(idp)%ero_biofac * pl_mass(j)%ab_gr(ipl)%m / 1000.
c          = Exp(-rsd_sumfac) * Exp(-ab_gr_t)
```

This is the third C-factor formulation in this series (`.79` was the second). The sub-daily
path, `ero_ovrsed`, uses 1× `ero_rsdfac` where `ero_cfactor` uses 2×. `usle_c` is gone from
`plants.plt` and from the calibration parameters (`cal_parm_select`'s `usle_c` is now `lmf_mat`).

**Static-carbon residue decay (`carbon = 0`).** `rsd_decomp` now ends with

```fortran
          decr = pldb(idp)%rsdco_pl * ca * csf
          decr = Max(bsn_prm%decr_min, decr)
          decr = bsn_prm%decr_min
```

so **surface residue decays at the flat `decr_min` (default 0.01/day) on every day the soil
is above 0 °C**, whatever the plant's `rsdco_pl`, C:N, temperature or moisture. The new
temperature factor `cdg` above it is computed and overwritten. This looks like a debug line
that was left in. It moves output for every `carbon = 0` deck, and through residue cover it
also moves the new C factor. The CENTURY decomposition path (`cbn_surfrsd_decomp`) is not
touched.

**Plant partitioning, senescence and dormancy (all decks).**

- `pl_partition` takes the leaf share of vegetative mass from a new parameter, `lmf_mat`
  (`plants.plt` column 28, default 0.03), instead of the fixed 0.02 (perennial) and 0.30
  (annual). Daily N and P uptake now fills seed first, then leaf (to twice the plant
  concentration), then root, and the rest goes to stem. The proportional split of total N and P
  is deleted.
- In `pl_leaf_senes`, perennials move 60% of leaf N and P to stem, and leaf drop takes its N and
  P from the leaf pool. At dormancy, perennials now drop only seed (`pl_dormant`).
- A new plant type, **`herb_perennial`**, sends all above-ground mass to residue at dormancy
  and 60% of its N and P to roots. No shipped deck uses it.
- Perennial rooting depth (`pl_root_gro`) is now `1000 · rdmx · (1 − exp(−rt_depco · curyr_mat))`,
  with new column `rt_depco` (column 50, default 0.2).
- `plant_init` caps initial LAI at the `plants.plt` `blai`.
- Community totals (`*_com`) are no longer updated in `mgt_killop`, `pl_burnop`,
  `pl_leaf_senes` or `pl_dormant`. `pl_community` recomputes them daily.

**Channel sediment (decks with SWAT-deg channels).** `sd_channel_sediment3` takes velocity from
the rating curve (`rcurv%vel`). It adds a new bank-erosion model with critical velocity
`0.8 · cov · 0.87 · exp(0.0202 · clay)`, `e_max = w_yr · chw / 3.65`, and logistic terms in
v/v_cr and Q/Q_bf. Eroded length becomes the full channel length (was 0.25 · `chl`). The
overbank fraction becomes `0.8 · Q³/(Q³ + Q_bf³)`. Sediment-budget output was reworked (see
#269 below), and `channel_morphology_output` gained `ob_days`.

**Hydrology and reservoirs (all decks).**

- Canopy interception (`sq_canopyint`) now runs only under Green-Ampt (`gampt = 1`), so
  curve-number decks have none.
- In `et_act`, the LAI-based `ep_max` is computed only when `pet ≠ 1`, so Penman-Monteith
  decks use `et_pot`'s value again. The soil/plant ET rescale uses a saved `et_max`.
- In `res_initial`, the reservoir shape coefficient is `br1 = psa/pvol**0.9`
  (was `(psa/pvol)**0.9`) and `lnvol` is real, not integer. swat-model fixed the same lines on
  `main` as #386.

**Time.**

- The `print.prt` multi-interval average-annual printing (`aa_numint`/`aa_yrs`) is removed.
  The count is still read, so old files load.
- The average-annual divisor becomes `365 + num_leap/(nbyr − nyskip)` in real arithmetic.
- The year-end `irr_yr` reset gains a southern-hemisphere (day 181) block; #384 fixed its
  index.

**Water allocation** (decks using `water_allocation.wro` only). Loop bounds in
`wallo_transfer` are fixed. A premature `exit` in `water_use_read` is removed. Other-source
withdrawals are converted to m³/day. The new `irr_wallo` action sums HRU demand per POU and
checks it against the daily duty and the water available. **`water_allocation.wro` changes
format**: the POD record's per-POU list loses its `pod_num` column, so older files are
misread. No shipped fixture uses water allocation.

**`plants.plt` format (compatibility break).** The reader went through two rewrites (#293,
then `9360565`). At `.107`:

| Deck | Columns accepted | Notes |
|---|---|---|
| `carbon = 2` | **58**: lignin `avg_lig_frac`, `ab_lig_frac`, `bg_lig_frac` in 54–56, `class` in 57 | Anything else stops the run, naming the plant |
| `carbon ≠ 2` | 55 (with `class`); 54 (old editor layout) accepted with a `diagnostics.out` warning, `class = none` and default `lmf_mat`, `rt_depco`, `ero_rsdfac`, `ero_biofac` | A number in column 54 stops the run |

Four columns change meaning: 28 `usle_c` → `lmf_mat` (labelled `leaf_bm_fr`), 50
`frac_sw_gro` → `rt_depco`, 52 `rsd_pctcov` → `ero_rsdfac` (`rsd_cov`), 53 `rsd_covfac` →
`ero_biofac` (`bio_cov`). **The `.101`–`.106` CENTURY layout (57 columns: lignin, no
`class`) no longer loads with either `carbon` value.** A 55-column file written for the old
meanings loads silently with the new ones; `plant_parm_read`'s own comments say so. #293's
check that stopped the run on any short line was commented out again by `9360565` for
`carbon ≠ 2`.

Shipped fixtures: `Ames_sub1` and `Clayton` were converted to 58 columns. In the conversion,
corn and soybean `lmf_mat` and `rt_depco` were set to 0, so `plantparm_init`'s defaults
(0.03, 0.2) apply, and `rsd_cov`/`bio_cov` went 0.34–0.53/0.05 → 0.75/0.1. `Osu_1hru` was not
converted. It is still 54 columns with `carbon = 0`, and it now goes through the
old-layout path with a warning. *(Corrected at `.110`: every one of its rows still fails to
read, on the decimal `days_mat`, so its plants run on defaults; KD-103.)*

`#293` also reads the lignin columns into `res_part_fracs` (structural = lignin/0.8,
metabolic = the rest) for `cbn_rsd_transfer`. That is the only CENTURY-facing change in
this part of the release. No `cbn_*`, `soil_nutcarb_init`, `pl_manure`, `pl_fert`,
`pl_graze` or `mgt_harvresidue` code changed between `.106` and `43ce545`.

**Defects confirmed by code reading at `.107`.** Items 1–4 and 6 were also checked
independently against the source for this document.

1. **`pl_partition` reads the wrong plant's parameters.** It uses `pldb(ipl)%lmf_mat` and
   `pldb(ipl)%mat_yrs`, where `ipl` is the plant's position in the HRU's community and not its
   `plants.plt` row (`idp`). So every plant's leaf fraction is computed from the parameters of
   `plants.plt` rows 1 and 2.
2. **`pl_partition`, annual leaf fraction.** `phuacc` (a fraction of maturity) is divided by
   `phumat` (heat units), so the term is near zero. The annual leaf fraction is therefore close
   to `lmf_mat` (0.03 by default) all season, where `.106` used 0.30. The formula also rises
   toward 0.5, while its comment says it declines from 0.5.
3. **`pl_partition`, perennial age term.** `curyr_mat / mat_yrs` is integer by integer, so
   it is 0 until maturity, then 1.
4. **`pl_partition`, seed P uses the N parameter.** The P branch sets
   `mass_opt = pldb(idp)%cnyld · seed%m`; it should use `cpyld`.
5. `pl_partition`'s initialization/transplant branch sets organ masses only, so organ N and P
   start at zero.
6. **`sd_channel_sediment3` overwrites inputs.** `sd_ch(ich)%cov = 1.0` and
   `sd_ch(ich)%w_yr = 0.02` are assigned on every call, so the channel-cover input and the
   `w_yr` calibration parameter (renamed from `bank_exp`) have no effect.
   `vel_rch = 0.33 · vel_bend + 0.66 · vel` adds a dimensionless `sinu**0.38` to a velocity.
   Suspected: `e_max` is labelled m/yr but applied per event; `/365` may have been intended
   where the code has `/3.65`.
7. `rsd_decomp`'s `decr_min` override (above).
8. `pl_leaf_senes` moves 60% of the whole leaf N and P to stem on every day the block runs,
   not just the dropped fraction. In the temperature-driven block, the dropped leaf's carbon is
   computed from a different quantity than its mass, so residue C:mass is inconsistent. Under
   `carbon = 2` this residue enters CENTURY's surface pools.
9. `herb_perennial` dormancy adds above-ground mass to residue without removing it from the
   plant (latent; no shipped deck uses the type).
10. `plantparm_init` defaults `ero_rsdfac` twice; the second line was meant for `ero_biofac`,
    which is never defaulted.
11. `time_control`: the leap-year and `ndays` logic runs only after the warm-up years
    (`if (time%yrs > pco%nyskip)`), so warm-up years keep a stale month-day table.
12. The `ch_sedbud` header is one column short of the data (`ob_days` has no label).
13. `irr_wallo`: when POU demand reaches the daily duty, the HRU's irrigation is not zeroed,
    so `hru_control` can apply water that was never withdrawn.

#### 4. swat-model pull requests, 2026-10-08 to 2026-11-29

Thirty-six swat-model PRs besides #293 reached `dev` between the big sync and `43ce545`
(#299 duplicates #300, and #314's commit arrived inside #320). Most are small, self-contained defect fixes by
Vahid Rafiei, each with a precise body. Grouped by effect:

**Compatibility and input-format changes**

- **[#300](https://github.com/swat-model/swatplus/pull/300)** (Taci Ugraskan; twin of
  [#299](https://github.com/swat-model/swatplus/pull/299) on `main`) — *Restore original
  exco.exc / exco_om.exc input format.* `exco_db_read` and `exco_read_om` go back to the pre-rel-62
  layout: `exco.exc` has a title, one header and one row per point source (no id, `constit` or
  description columns), and `exco_om.exc` has one header line. **Rel-62-layout `exco` files from
  `.101`–`.106` must be rewritten.** More importantly, rel 62 had commented out the loop that
  copies each point source's hydrograph into its object (`ob(iob)%hd(1) = exco(iexco_om)`), so
  from `.101` to `.106` **every `exco` point source silently added nothing** to the object it
  fed. The loop is back. Example `exco.exc`/`exco_om.exc` files are added to `refdata/Ames_sub1`
  (not referenced by its `file.cio`).
- **[#312](https://github.com/swat-model/swatplus/pull/312)** — *Climate paths longer than 80
  characters.* Climate-file path fields go from 80 to 256 characters and are read as whole
  lines (quoted values keep blanks). Before, a longer path was cut silently, an empty file was
  created at the cut path, and the run later segfaulted. **A missing climate file now stops the
  run by name** (`status='old'`), as do a path over 256 characters and an unclosed quote.
- **[#305](https://github.com/swat-model/swatplus/pull/305)** (Celray James Chawanda) — *gwflow
  output follows its print.prt and codes.gw switches.* Average-annual files used to be
  header-only unless `day_end = 0`. Monthly, yearly and average-annual observation-well output
  was off whenever daily was off. `hydsep_day` was always written. The `gwflow_heat` and
  `gwflow_solute` rows of `print.prt` were read and ignored. Values are unchanged. A deck that
  sets the heat or solute rows to `n` stops getting those files.

**Changes that move output**

- **[#297](https://github.com/swat-model/swatplus/pull/297)** — `res_sediment`: a reservoir or
  wetland at or below `nsed` released **no sediment** while water flowed out. This was a
  regression from swat-model #296. Outflow sediment is now computed in both cases and capped at
  storage (the PR's test case: 57.44 → 59.83 t). Moves output for any deck with reservoirs or
  wetlands.
- **[#382](https://github.com/swat-model/swatplus/pull/382)** (Taci Ugraskan) — `pl_dormant`:
  if day-length dormancy began before the 15-day senescence finished, a `perennial` plant's
  LAI stayed high all winter, so dormant trees kept transpiring. LAI is now capped at
  `lai_min` when dormancy starts. In the PR's Ames_sub1 forest test, ET 927 → 871 mm and water
  yield 21 → 53 mm. `herb_perennial` is not affected; stock Ames_sub1 (corn/soybean) is
  identical.
- **[#381](https://github.com/swat-model/swatplus/pull/381)** (MR-Eini) — `plant_init`: the
  saved local `igrow` let a `perennial` with `days_mat > 0` inherit the start day of the
  previous plant or HRU, so its `phumat` depended on HRU order (in the reporter's deck, PHU
  fraction at harvest 0.49 in one group and 48 in another). `igrow` is reset per plant and
  `perennial` heat units start at the 0.15 base-0 value. The body says it was tested on 62.0.0,
  not compiled on `dev`.
- **[#302](https://github.com/swat-model/swatplus/pull/302)** — `ch_temp` read `hin_d(0)` for a
  channel whose first inflow is a channel. Bounds-checked builds stopped on day 1, and release
  builds gave nondeterministic mixed temperatures (up to 18 °C run-to-run differences).
  [#328](https://github.com/swat-model/swatplus/pull/328) fixes a second out-of-bounds read in
  `ch_temp` (a channel with no inflows) and
  [#363](https://github.com/swat-model/swatplus/pull/363) adds attribution comments.
- **[#354](https://github.com/swat-model/swatplus/pull/354)** — decision-table `manure` actions
  had no crosswalk and silently applied manure entry 0 (no nutrients). They now look up the
  named manure and write a diagnostics line if it is missing.
- **[#315](https://github.com/swat-model/swatplus/pull/315)** — a decision-table `tillage` action
  (the keyword SWAT+ Editor writes) ran with a blank, zero-depth implement. The second such
  tillage crashed (`mix_org` already allocated, fixed separately by
  [#326](https://github.com/swat-model/swatplus/pull/326)).
- **[#320](https://github.com/swat-model/swatplus/pull/320)**, carrying the commit of closed
  [#314](https://github.com/swat-model/swatplus/pull/314) — `actions` read an unallocated `sdr`
  array, so the `tile_install`, `septic_install`, `fstrip_install`, `grassww_install`/`uninstall`
  and `user_def_bmp` decision-table actions segfaulted. Also, a tile installed by
  `tile_install` never drained because `hru%tiledrain` was not set.
- **[#316](https://github.com/swat-model/swatplus/pull/316)** — a tile drain at or below the
  bottom of the soil profile left `ldrain = 0` and still removed soil water, which reached no
  output (up to 726 mm/yr). Tile flow now requires `ldrain > 0`, and `ldrain` is reset before
  each search (`mgt_sched`'s `dwm` case and `structure_set_parms`).
- **[#303](https://github.com/swat-model/swatplus/pull/303)**,
  **[#304](https://github.com/swat-model/swatplus/pull/304)**,
  **[#306](https://github.com/swat-model/swatplus/pull/306)** (Celray James Chawanda; merged to
  `main` and brought into `dev` by `a011e64`). gwflow `aquifer_delay` calibration applied a
  day-valued change to the decay coefficient (0.970 became 8.61, and recharge was zero all run).
  `stream_K`, `stream_thk` and `stream_bed` calibration rows matched no objects and were
  skipped. The average-annual storage change counted the last day twice and was not divided by
  years (−1012 instead of −252.9 mm). These affect gwflow decks only.
- **[#338](https://github.com/swat-model/swatplus/pull/338)** (initial soil pathogen zeroed in
  layer 1 instead of layer *i*), **[#330](https://github.com/swat-model/swatplus/pull/330)**
  (`pest_hru.ini` with three or more sets silently dropped the last ones),
  **[#351](https://github.com/swat-model/swatplus/pull/351)** (with no `om_water.ini` sets,
  reservoirs, wetlands and channels started from out-of-bounds memory),
  **[#295](https://github.com/swat-model/swatplus/pull/295)** (`ch_watqual4` reused a stale
  algal growth rate `gra`) and **[#294](https://github.com/swat-model/swatplus/pull/294)**
  (`varinit` reset a local `enratio` that shadowed the module variable). These move output only
  for decks using those features. #294 was byte-identical on the three stock decks.
- **[#384](https://github.com/swat-model/swatplus/pull/384)** (Taci Ugraskan) —
  `time_control`'s day-181 block, restored by Jeff Arnold's `d40ccc4` (below), reset `irr_yr`
  through a stale `j`: `hru(0)` in year 1, then `hru(n+1)`. Now it uses `hru(ihru)`.
  **Southern-hemisphere HRUs get the `irr_yr` reset for the first time in this series**,
  closing the gap §4 `.106` noted.
- **[#269](https://github.com/swat-model/swatplus/pull/269)** (Celray James Chawanda) — the
  monthly, yearly and average-annual rows of `ch_sedbud_*` and `chanbud_order_*` printed width,
  depth and floodplain area as sums (average-annual width 9,885 m instead of 27.2 m). Only
  part of this survives. Jeff Arnold's `9360565` reworked the same output: at `43ce545` the
  morphology output prints the current `sd_ch` geometry, and the width/depth averaging lines
  are commented out. The per-order channel count survives.

**Crash and startup fixes (no output change for decks that already ran)**

[#301](https://github.com/swat-model/swatplus/pull/301) (`area_calc.out` record length:
an object with thousands of inflows stopped the run), [#321](https://github.com/swat-model/swatplus/pull/321)
(`pest.com` recall loop), [#322](https://github.com/swat-model/swatplus/pull/322)
(`pest_metabolite.pes` loop), [#313](https://github.com/swat-model/swatplus/pull/313) (salt
module with or without a pesticide), [#324](https://github.com/swat-model/swatplus/pull/324)
(pathogens and constituents without a pesticide), [#339](https://github.com/swat-model/swatplus/pull/339)
(initial aquifer constituents read past their arrays), [#359](https://github.com/swat-model/swatplus/pull/359)
(H06 reservoir release divided by zero on its first day; four lines dropped by the
water-allocation rewrite restored), [#373](https://github.com/swat-model/swatplus/pull/373)
(channel order outside 1–12 wrote out of bounds), [#361](https://github.com/swat-model/swatplus/pull/361)
(five dangling `external` names broke the Windows ifort link).

**Diagnostics only:** [#349](https://github.com/swat-model/swatplus/pull/349) and
[#336](https://github.com/swat-model/swatplus/pull/336) write a `diagnostics.out` line for a
fertilizer or irrigation operation that names no database entry; both previously applied
entry 0 (nothing) in silence. #349's body reports that **every `fert` line in Ames_sub1 has
`null` in the fertilizer-name column (`op_data1`, with the fertilizer name in `op_data2`), so
the shipped Ames_sub1 deck applies no fertilizer**; on that deck the PR writes 1,670 warnings.
This is unchanged at `.107`.

**History only:** [#380](https://github.com/swat-model/swatplus/pull/380) (see "How the
release was built" above). Its net change to `dev` is the two `wq_*` guards and three notebook
metadata lines, and `.106` already had all of them, so it adds nothing at `.107`.

#### 5. Moving a deck from `.106` to `.107`: checklist

| Input | What to do |
|---|---|
| `plants.plt`, `carbon = 2` | Convert to 58 columns: add `class` after the three lignin columns, and set columns 28/50/52/53 for their new meanings (`lmf_mat`, `rt_depco`, `ero_rsdfac`, `ero_biofac`) or to 0 for the defaults. A `.106` file stops the run. |
| `plants.plt`, `carbon = 0` | A 54-column editor file loads with defaults and a warning. A 55-column file loads **silently with the new meanings** for columns 28, 50, 52 and 53, so check those four. |
| `exco.exc`, `exco_om.exc` | Rewrite rel-62-layout files in the original layout (#300). Point sources now deliver their loads; before, they delivered nothing. |
| `water_allocation.wro` | Remove the POD record's `pod_num` column. |
| `print.prt` | Turning off the gwflow heat or solute rows now suppresses those files. The multi-interval average-annual setting is ignored. |
| Climate file paths | Paths over 80 characters now work. A missing climate file stops the run by name. |
| `calibration.cal` | `usle_c` is now `lmf_mat`; `bank_exp` is now `w_yr`, which `sd_channel_sediment3` overwrites anyway (defect 6). |
| Organic entries in `fertilizer.frt` | Under `carbon = 2` they no longer add carbon. Check `diagnostics.out` for the new warning and move manures to `manure_om.frt` with `manu`. |
| `codes.bsn carbon` | Unchanged from `.106`: 2 = CENTURY. |

Expect output to move for **every deck**, through the C factor, plant partitioning and
senescence, the static-carbon residue decay override (`carbon = 0`) and canopy interception
(curve-number decks). Calibrations made on `.106` should be redone.

#### 6. Status at `.107` of defects open at `.106`

| Defect (introduced) | Status at `.107` |
|---|---|
| `pl_manure` `meta_n` unit error; `hs`+`meta`+`str` get 1.5× organic N (`.87`) | **Fixed**, PR #167 `fix_pl_manure` |
| `pl_fert` `hact%p` overwritten from `hsta%p`, `carbon = 0` (before `.60`) | **Fixed**, PR #166 `fix_pl_fert` |
| `pl_fert` invented carbon (10:1 C:N) for organic fertilizer, `carbon = 2` | **Removed**, PR #166 `fix_pl_fert` |
| Manure allocation: `src(0)` read, single source, January production (before `.60`) | **Fixed**, PR #167 `fix_pl_manure` |
| Southern-hemisphere `irr_yr` never reset (`.100` note) | **Fixed**, `d40ccc4` + swat-model #384 |
| Zero-depth tillage leaves `mix_org` allocated; next tillage aborts (`.106`) | **Fixed**, swat-model #326 |
| `wq_k2m`/`wq_semianalyt` guards missing from swat-model `dev` (`.106`) | **Fixed upstream**, swat-model #380. Already present in the `.106` binaries |
| `mgt_newtillmix_cswat1` never resets `csmix%pest`; tilled pesticide mass grows (`.106`) | Still present (file unchanged) |
| `mgt_newtillmix_cswat0` `npmx` never set; pesticides not mixed (`.106`) | Still present |
| `pl_manure` indexes `manure_om` by `manure_db` row for `manu`, decision-table `manure` and grazing (`.84`) | Still present. Manure allocation now uses the `iorg_min` crosswalk (PR #167 `fix_pl_manure`) |
| `salt_fert`/`cs_fert` commented out for `fert` operations (`.84`) | Still present |
| Boundary-layer biomix uses the layer above's temperature (`.83`) | Still present (`mgt_biomix` unchanged) |
| `frac_mixed` inverted in the tillage boundary layer (`.84`) | Still present (`mgt_tillfactor` unchanged) |
| `pl_fert_wet` adds nothing to ponded water unless `carbon = 2` (`.79`) | Still present |
| `Ames_sub1/tillage.til` has no title line; `bedderd` lost (`.74`) | Still present |
| `nut_orgnc2` runoff/lateral C uses the vertical concentration (`.67`) | Still present |
| `carbon = 0`: `soil1%tot` zero after initialization unless carbon output printed (`.67`) | Still present (`soil_nutcarb_init` unchanged) |

---

### [61.0.2.106-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.106-odav) — 2026-09-29

**[PR #161](https://github.com/CSU-OWSI/swatplus/pull/161)** — *Resolution of Big Sync*

**Executables** — [linux/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.106-odav/swatplus-61.0.2.106-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.106-odav/swatplus-61.0.2.106-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.106-odav/swatplus-61.0.2.106-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.106-odav/swatplus-61.0.2.106-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.106-odav/swatplus-61.0.2.106-odav-gnu-win_amd64-Rel.zip)

The release that brings swat-model/swatplus `dev` back into this repository. The net tag diff
covers **127 source files, +4,242 / −2,590**, the largest change in the series. It is also
51 `refdata/` files at +3 / −3. The PR title understates it, and the release body lists one
PR. Almost none of this code arrived through PR #161.

**How the change actually landed.** The release has two first-parent commits:

1. **`393a3e3` "Merge dev into #254 and resolve conflicts"** (Celray James Chawanda,
   2026-09-25). Its first parent is the `.105` tag commit, so it sits directly on this
   repository's `main`. It is the conflict-resolution merge on the head branch of
   **[swat-model PR #254](https://github.com/swat-model/swatplus/pull/254)** ("The big
   Sync"), which merged swat-model `dev` into the CSU tree. swat-model then squash-merged
   #254 as `23861d3`, and its tree is **byte-identical** to `393a3e3`. Every source,
   reference-data and CMake change in this release is in this commit, except two files.
2. **`dae283f`, the merge of PR #161** (fgeter/main). Measured against `393a3e3`, PR #161
   changes **two source files and nothing else**: it restores the zero-residence-time guards
   in `wq_k2m.f90` and `wq_semianalyt.f90` (see below). The other commits PR #161 carries
   (`8c3e0bd`, a re-merge of `23861d3`; `824625d`, dropping `IA-Clayton_Test_Case`; `f994bcc`,
   restoring the CMake flags) bring the contributor's fork up to the same tree `393a3e3`
   had already produced. They add nothing at the tag.

The swat-model work `393a3e3` brings in covers 47 non-merge commits. It includes
[swat-model PR #252](https://github.com/swat-model/swatplus/pull/252) (Jeff Arnold's
water-allocation, pesticide and manure work, 25 commits, branched from `dev` at `cb442f7`),
[#259](https://github.com/swat-model/swatplus/pull/259) (sediment budget),
[#264](https://github.com/swat-model/swatplus/pull/264) (rice paddy, Jaehak Jeong),
[#261](https://github.com/swat-model/swatplus/pull/261) and
[#262](https://github.com/swat-model/swatplus/pull/262) (recall, and four restored dev fixes),
[#274](https://github.com/swat-model/swatplus/pull/274) /
[#275](https://github.com/swat-model/swatplus/pull/275) (62.0.1 patch),
[#267](https://github.com/swat-model/swatplus/pull/267) (`nperco_lchtile` calibration),
[#251](https://github.com/swat-model/swatplus/pull/251),
[#234](https://github.com/swat-model/swatplus/pull/234),
[#236](https://github.com/swat-model/swatplus/pull/236),
[#220](https://github.com/swat-model/swatplus/pull/220),
[#238](https://github.com/swat-model/swatplus/pull/238),
[#235](https://github.com/swat-model/swatplus/pull/235) (typo fixes, a rebase of #212), and
[#265](https://github.com/swat-model/swatplus/pull/265) (dev→main). PR #252's body mentions a
"cswat=3: lignin-based 3-pool carbon cycling" mode. **No `cswat == 3` branch exists at
`.106`**, and none exists in swat-model `dev` (`cfa9693`) either.

PR #161's body lists outstanding work: two `dev` tillage defects merged in unfixed. Both are
confirmed below.

#### 1. `cswat` renumbering: CENTURY is `carbon = 2` again (compatibility break)

swat-model `dev` already used the legacy-SWAT numbering, and the merge adopts it. The
`basin_module.f90` comment says this was "aligned with legacy SWAT as directed by Srinivasan":
0 = static, **1 = C-FARM (reserved, not implemented)**, 2 = CENTURY. Every
`bsn_cc%cswat == 1` test in `src/` becomes `== 2`. That touches executable statements in 18
files, plus comments in `basin_module`. In nine of the 18 files the renumbering is the only
change: `mgt_sched`, `pl_fert`, `pl_fert_wet`, `pl_manure`, `pl_biomass_gro`,
`plant_parm_read`, `swr_subwq`, `output_landscape_init` and `carbon_legacy_module`. From `.106` onward this document describes CENTURY as
`cswat = 2`.

`.105`'s `carbon_bsn_read` enforced the old numbering with a discrete `select case`. Mode 2 was
a hard error ("carbon = 2 is the retired CENTURY code. Use carbon = 1"), and any unknown mode
was an error. `.106` replaces the whole block with:

```fortran
      if (bsn_cc%cswat /= 2) return
```

The consequence for user decks is **silent**. A deck built for `.101`–`.105` that sets
`codes.bsn carbon = 1` (CENTURY under the old numbering) now matches **neither** the
`cswat == 0` branches nor the `cswat == 2` branches anywhere. It runs to completion with no
message, and:

- `soil_nutcarb_init` initializes neither the static `hact`/`hsta` humus pools (the
  `cswat == 0` block) nor the CENTURY pools (the `cswat == 2` block). Only `soil1%tot` is set.
- `hru_control` calls neither `rsd_decomp` / `nut_nminrl` (the `== 0` block) nor
  `cbn_surfrsd_decomp` / `cbn_rsd_transfer` / `cbn_zhang2` (the `== 2` block). **No residue
  decomposes and no organic N or P mineralizes.** `nut_nitvol` still runs.
- Organic N in runoff comes from neither `nut_orgn` nor `nut_orgnc2`.
- `carbon.bsn` and `carbon_lyr.bsn` are never opened, and `soil_test.sol` is skipped by
  `soil_test_read`'s `case default`.
- Tillage in `mgt_sched` and `actions` is still a binary `if (cswat == 2) … else`, so these
  runs mix with `mgt_newtillmix_cswat0`, the static-carbon routine. The pools it mixes were
  never initialized.

`carbon = 2` decks, which errored at `.101`–`.105`, now run CENTURY. **Any deck maintained
for `.101`–`.105` must change `carbon = 1` to `carbon = 2`.** Nothing in the run output
tells the user that this went wrong. The reference decks were converted (see the table
below).

The `.103` soil-test reader survives with its gate moved: `select case` now continues on
`case (2)`. The `.103` and `.104` error-message fixes in `carbon_bsn_read`, which changed
"carbon = 2" to "carbon = 1", are reversed back to "carbon = 2". That is correct under the
new numbering.

#### 2. CENTURY transport, `nut_orgnc2`: finding #7 fixed, plus two other changes

`.105` computed layer 1's percolating microbial carbon into the wrong variable:

```fortran
c_horiz = vert_conc * soil(j)%ly(1)%prk        ! .105 — c_vert stays at the 0. set at entry
c_vert  = vert_conc * soil(j)%ly(1)%prk        ! .106
```

`c_microb_loss`, which includes the vertical share, was already subtracted from
`microb(1)%c`. With `c_vert = 0`, though, the vertical share never reached layer 2
(`c_microb_perc = microb(ly)%c + c_vert`) and `ly(1)%percc` reported zero. **Layer-1
percolating microbial carbon was deleted from the system.** `.106` carries it into the
profile. This is a mass-conservation fix, and it raises soil C. `c_horiz` is still
reassigned in the sediment branch below it, so sediment-bound loss is unchanged.

Two further edits in the same file:

- The layer ≥ 2 leaching exponent drops a `+ .0001 * koc * soil1(j)%water(1)%c` term. This
  is **output-neutral**: no statement in `src/` assigns `soil1%water` a nonzero value, so the
  term was always zero. It is only ever mixed with itself by `mgt_biomix` and `mgt_newtillmix_*`.
- Line wrapping and comments only, elsewhere in the file.

In `soil_nutcarb_init.f90` the `max(0.001, cbn)` floor on soil carbon used to apply to layer 1
only. It now applies to **every layer**. This moves output only for soils with a layer
below the first at `cbn = 0`. That layer now starts with 0.001% C, which feeds
`tot%c`/`%n`/`%p`, CENTURY pool sizes, `psp` (P sorption), denitrification (`cbn_zhang2`,
`nut_nminrl`) and pesticide `kd`. This applies to both carbon modes.

#### 3. Results of the `.99`–`.105` fixes, checked at the `.106` tree

The file-level net diff `.105` → `.106` is **empty** for `mgt_harvresidue.f90`,
`pl_leaf_gro.f90`, `mgt_plantop.f90`, `pl_root_gro.f90`, `nut_np_flow.f90`, `cbn_zhang2.f90`,
`res_nutrient.f90`, `res_sediment.f90`, `ch_watqual4.f90`, `wq_k2m.f90` and
`wq_semianalyt.f90`. So the following survive unchanged:

- the `.105` harvest-residue fixes and annual `Exp()` clamp;
- the `.104` `soil%zmx` ratchet fix;
- the `.102` CENTURY N-conservation fixes (`EFCO2`, the structural-CO₂ double count, s1→s3 C:N);
- the `.99` nitrate/ammonium fix;
- the `.99` reservoir underflow guards.

All six `mgt_harvresidue` call sites still pass `ipl`. In files the merge did touch:

| Fix | Status at `.106` |
|---|---|
| `.99` grazing `grz_dbid` (#151) | Present (`hru_control.f90:376`, `mgt_sched.f90:444`) |
| `.99` `fmul` underflow guards in `hydrograph_module` (#152) | Present (22 references) |
| `.99` `aqu_1d_control` NO₃ guards, `res_control` `prev_flo` flush, `sd_channel_sediment3` `exp_w` | Present. The `exp_w` survives inside a rewritten trap-efficiency expression |
| `.99` `recall_read` self-comparison fix (#152) | **Moot.** `recall_read` was restructured (§2), the deduplication loop no longer exists, and `iprev` is now an unused declaration |
| `.100` `irr_yr` year-end reset (#154) | Present (`time_control.f90:367`). The southern-hemisphere path is still not reset, as before |
| `.100` `plant_name_gro` uninitialized `ialt` (#154) | Present. Restructured: `ipl = 0` before the search, which now `exit`s on the **first** match instead of keeping the last |
| `.99` `wq_k2m`/`wq_semianalyt` zero-residence guards (#152) | **Lost in `393a3e3`, restored by PR #161.** Identical to `.105` at the tag |

On that last row: `393a3e3`, and therefore swat-model `dev` at `23861d3`, reverted both
functions to the unguarded form. Here is the `.105` → `393a3e3` diff of `wq_k2m`:

```fortran
-      if (t1 <= t2) then
-        wq_k2m = 0.
-      else
         h1 = wq_semianalyt (t1, t2, 0., 0., c1, c2)
         …
         tm = (h2 - c1 * help) / (t1 * (1. - help)) - c2 / t1
```

PR #161 (`17c548b`) puts the guards back, so the `.106` binaries are protected. **swat-model
`dev` still lacks them.**

#### 4. Themes in the swat-model code

*Water allocation — POU/POD/POR rework (swat-model #252)*: 37 files, +1,995 / −1,364. The
largest edits in the release are here: `water_allocation_module.f90` (+211 / −147),
`water_allocation_read.f90` (+205 / −141), `wallo_withdraw.f90` (+121 / −201),
`header_water_allocation.f90` (+176 / −62) and `wallo_control.f90` (+56 / −174).

- New: `wallo_start_day.f90` (+207), `wallo_pou_output.f90` (+225), `wallo_pou_deliv.f90`
  (+134), `wallo_wtps_wuses.f90` (+89), `wallo_return.f90` (+71), `water_hru_irr_read.f90`
  (+56).
- Deleted: `wallo_demand`, `wallo_allo_output`, `wallo_trn_output` (−116 / −124 / −124).
- Allocation moves out of the `command` loop into a start-of-day `wallo_start_day` and into
  POD hooks in `hru_control`, `res_control` and `aqu_1d_control`.

**This is an input-format break for any water-allocation deck:**

- `water_allocation.wro`, `element.wro` and `water_rights.wro` (`in_watrts`) are replaced by
  `place_of_use.wro` and `point_of_diver.wro` (`in_wallo`).
- New `wtps_wuses.wal` and `water_hru_irr.wal` files are added.
- Decision-table vocabulary changes:
  - the `irr_wallo`, `divert`, `transfer` and `res_demand` actions are removed;
  - the `duty_reset`, `wallo_dmd` and `duty_fr` actions are added;
  - the condition `irr_demand_wro` becomes `irr_pou_dmd`, and `wtow_vol` is added;
  - the reservoir release action `irrig_trn` is removed from `res_hydro`.

Two latent output defects ship in `header_water_allocation.f90`:

- the four `wallo_use_*.csv` files are all opened on unit 3122, but the monthly, yearly and
  average-annual headers are written to units 3123–3125;
- `wallo_treat_yr.csv` is opened on 3126 and written on 3136.

`cs_irrig.f90` comments out the constituent-irrigation lookup through the old `wallo`
structure.

*Sediment budget and SWAT-deg channels (swat-model #259)*: 10 files, +807 / −97.

- New: `basin_sedbud_output`, `ch_sedbud_output` and `chord_sedbud_output`. They write
  `sedbud_*`, `ch_sedbud_*` and `chanbud_order_*` at day, month, year and average-annual
  resolution, and only when `sp_ob%chandeg > 0`.
- `header_sd_channel.f90` +208, `sd_channel_module.f90` +217 / −13.
- The end-of-simulation block in `time_control.f90` that wrote unopened units 8000/8001
  (`fort.8000`, `fort.8001`) is removed.
- `bsn_sedbud` is retyped:
  - removed fields: `ch_ebank_t`, `up_ch_rto`, `ch_w_yr`, `fp_dep_t`, `fp_dep_mm`, `res_trap_eff`;
  - added fields: `ebank_t`, `ebtm_t`, `fp_t`, `wet_dep_t`;
  - reservoirs and wetlands now add to it daily.

Model changes in `sd_channel_sediment3.f90`:

- Channel velocity is now `rcurv%vel` from the rating curve instead of `peakrate / xsec_area`.
- Bed erosion uses that `vel` instead of the meander-bend `vel_rch`.
- Overbank volume is `rcurv%vol_fp` at peak rate rather than a triangular-hydrograph
  estimate.
- The floodplain width factor goes from 3 to 5 × `chw`.

The #275 body reports, on Robit: bed erosion −61%, bank erosion −23%, outlet sediment 0.2%.

**Two further changes are not mentioned in any PR body:**

- `sd_channel_sediment3` now **hard-codes** `sd_ch(ich)%bankfull_flo = 1.5`,
  `fp_inun_days = 1.0`, `d50 = 1.0` and `bed_exp = 1.0` on every call. Those columns of the
  user's channel input are silently overwritten.
- `sd_hydsed_init.f90` lowers the Manning's-n floor for SWAT-deg channels from **0.05 to
  0.01** (`if (chn < .01) chn = .01`). Every channel with `chn` between 0.01 and 0.05 now
  routes with its own, lower roughness, which changes its rating curve, velocity and
  travel time.

*Pesticides (swat-model #252, "Enhance pesticide modeling and fix mass balance issues")*:
17 files, +496 / −159, plus pesticide edits in `aqu_1d_control` and the tillage routines.
Many bodies are labelled "BUG FIX" in the code:

- `pest_lch` used layer 1's `bd`/`thick` for every layer's `kd` term.
- `pest_apply` now recomputes `lai_sum` locally and accumulates `apply_f`/`apply_s`.
- `pest_decay` accumulates foliar decay across plants and stops re-adding the cumulative
  `metab_f` to each plant.
- The `mgt_harvgrain` / `harvtuber` / `harvbiomass` formula kept the `yld_rto` fraction
  instead of removing it. Clippings are also now removed from the plant pool.
- `smp_filter`/`smp_grass_wway` return filtered mass to the soil instead of losing it.
- `ru_control` adds routed-in constituent mass.

`pest_pl_up` is rewritten. It now covers growing plants only, applies a sorption correction,
and has optional Lamshoeft and skip-layer-1 variants (both hard-wired `.false.`). The old
code ran only when **foliar** pesticide was ≥ 0.0001.

`pesticide_db` gains `harvest_sink` and `resistance_n` (both default 1.0). The `pest_pl_up`
header comment says `resistance_n` defaults to **0.0**, which contradicts the type default
of 1.0.

The aquifer pesticide model in `aqu_1d_control` is replaced:

- decay now uses the **aquatic** survival factor (`decay_a`) where it previously used the
  **soil** one (`decay_s`);
- Koc sorption and the solubility cap are gone;
- concentration is mass / (`stor × pestgwfact` + flow + revap + seep).

**Two silent input reinterpretations ship with this:**

1. **`parameters.bsn` columns 6–7 change meaning.** The `basin_parms` fields
   `spcon`/`spexp`, documented as "not used", are renamed in place to `pestgwfact` and
   `temp_decay`. The file is read list-directed into the type (`read (107,*) bsn_prm`), so
   existing decks' `lin_sed`/`exp_sed` values are now read as these. All three reference
   decks, and SWAT+ Editor files generally, carry **`exp_sed = 1.0`**. That switches on
   `bsn_prm%temp_decay == 1`: **Q10 temperature-adjusted decay** (`pest_tempdecay_module`,
   Q10 = 2.58, half-lives treated as values at 25 °C) in soil, foliage, channel water,
   benthic sediment and the aquifer, for every deck that simulates pesticides. In the
   aquifer the temperature is a local `temp_aqu` that is **never assigned**, so it is
   0 °C. Every aquifer half-life is therefore multiplied by 2.58^2.5 ≈ 10.7.
   `decay_temp_adjust` returns a survival factor of 0 when the half-life is ≤ 0. That
   matches the existing `pest_parm_read` convention for `decay_*`.
2. **Tillage now moves pesticides.** The redistribution loop was commented out at `.105`.
   - `mgt_newtillmix_wet`: fixed. Previously `smix(20+k)` was never filled, so its
     redistribution zeroed the mixed fraction.
   - `mgt_newtillmix_cswat1` (the CENTURY path): accumulates into `csmix%pest` but **never
     resets it**. Each event re-adds the cumulative total from earlier events and HRUs, so
     **pesticide mass grows**.
   - `mgt_newtillmix_cswat0`: deletes `npmx = cs_db%num_pests`, so `npmx` stays at its
     initial 0 and the reconstitution loop never runs. Pesticides are not mixed, as before.
     It also resets `csmix%pest(:) = 0.` inside the layer loop.

   These are the PR #161 body's outstanding items, confirmed.

*Recall (swat-model #261 and #252)*: 3 files, +155 / −127.

- `recall_read` now opens the file named in `file.cio` (`in_rec%recall_rec`) and reads
  `num name typ filename`, with `typ` 0–4.
- `.105`'s `recall_db.rec`-driven loader is split out into a new `recalldb_read`, which now
  reads only metadata.
- `command` dispatches on `recall(irec)%typ` instead of `recall_db…%tstep`.
- **Input-format break** for decks built on `.105`'s `recall_db.rec` layout.
- The yearly case still tests `yrc >= start_yr .or. yrc <= end_yr`, which is always true.
  This was already the case before the merge.

*Rice paddy / wetland / ET (swat-model #264, #274)*:

- `et_act` skips the soil-layer evaporation loop while `wet(j)%flo ≥ 1e-6`.
- `hru_control` stops adding `water_evap` a second time to `hwb_d%et`/`%esoil`, because
  `es_day` already includes it. This is a reporting fix.
- `swr_satexcess` drops `water_seep = rto * water_seep`.
- `wetland_control` sets `pvol_m3`/`evol_m3` before the paddy branch, so paddies are no
  longer read as having zero `evol`. It also uses `ul` rather than `0.999·ul` as the
  saturation threshold.
- `hru_control` re-reads `ires` before run-on.
- `paddy_test.csv` is now **opened unconditionally in every run**, because its
  `if (uhyd==1)` guard is still commented out.

`wet_read_hyd` defaults a missing wetland `k` to `soil(ires)%phys(1)%k`, which indexes the
**soil array by the wetland database index** rather than by an HRU. swat-model #264 flagged
this as "as provided". It is a latent defect.

*Smaller `dev` fixes*:

- `plant_init`: `phuacc_p` is now set for perennials that start the run growing (#251).
  Root depth was stuck at 25.4 mm. The duplicate `pl_root_gro` call is removed.
- `mgt_operatn`: same-date infinite-loop cap (#236).
- `varinit`: `hhsedy(j,:)` instead of the whole array (#220). Output-neutral per the PR.
- `actions`: `days_irr` reset for unlimited sources (#234).
- `organic_mineral_mass_module`: `mix_org%rsd` changes from `dimension(12)` to allocatable,
  fixing a crash for communities with more than 12 plants (#238). In `mgt_newtillmix_cswat0`
  the new `deallocate (mix_org%rsd)` is inside `if (dtil > 0.)` while the `allocate` is
  outside it. `mix_org` is a module variable, so a zero-depth tillage leaves it allocated
  and **the next call aborts on re-allocation**. This is the PR #161 body's second item. No
  shipped `tillage.til` has a zero depth.
- `cal_parm_select`: `nperco_lchtile` calibration wrote its result into **`msk_x`** (#267).
  It now writes `nperco_lchtile`.
- `hydrograph_module` `hyd_min`: `hyd1%flo = hyd1%flo` (a no-op) becomes
  `amin1(hyd1%flo, hyd2%flo)`, used by `wallo_treatment`.
- `aqu_initial`: initial `minp` is now computed from flow instead of being set to 0.
- `ch_temp`: the stream-temperature mixing switches from LSU to routing-unit sums. The
  element type is tested via `ru_elem(ielem)` while the element is fetched via
  `ru_def(iru)%num(ielem)`, an indexing mismatch. Only snowmelt is area-weighted.
  `shf_db%lsu` becomes `%cha`, so the shade-factor file's key column now means channel.

*Calibration and other input names*:

- `cal_parm_select` renames the CSU calibration label `init_litter` back to **`init_seq`**,
  transformed as `1 − chg_par(1 − frac_litter)`. A `calibration.cal` using `init_litter` no
  longer matches.
- A new calibratable `n_act_frac` replaces `nut_nminrl`'s literal `.02`. Its default is
  0.02, so this is neutral unless calibrated.
- `plant_transplant_read` reads **`transplant.ops`** instead of `transplant.plt`. `Osu_1hru`
  still ships a `transplant.plt`, which is now unread, though no shipped schedule uses
  transplanting.
- The decision-table action `tileflo_contol` is corrected to **`tileflo_control`**. Decks
  using the old misspelling silently lose the action.
- `till` also accepts `tillage`.
- `manure_parm_read` (reads `manure.frt`) and `nut_orgnc` are deleted. Neither had a caller
  at `.105`.

*Whitespace-only*: `ero_cfactor.f90` (90/90), `hyd_connect.f90` and `salt_fert_read.f90`.
Verified with `git diff -w`.

Outside `src/` and `refdata/`, the release changes `CMakeLists.txt`. gfortran
`-fcheck=all -ffpe-trap=invalid,zero,overflow,underflow -fsignaling-nans` move from
`fdialect` (applied to Release too) to `fdebug`. **Release builds no longer trap FPEs.** It
also changes `CITATION.cff`, notebooks and docs.

| Theme | Files | ± | Largest |
|---|---|---|---|
| Water allocation (POU/POD/POR) | 37 | +1,995 / −1,364 | `water_allocation_module.f90` (+211 / −147), `water_allocation_read.f90` (+205 / −141), `wallo_withdraw.f90` (+121 / −201), `wallo_pou_output.f90` (+225 new), `wallo_start_day.f90` (+207 new), `header_water_allocation.f90` (+176 / −62), `wallo_control.f90` (+56 / −174) |
| Sediment budget / SWAT-deg channel | 10 | +807 / −97 | `sd_channel_module.f90` (+217 / −13), `header_sd_channel.f90` (+208 / −2), `ch_sedbud_output.f90` (+98 new), `chord_sedbud_output.f90` (+88 new), `basin_sedbud_output.f90` (+80 new), `sd_channel_sediment3.f90` (+60 / −37), `sd_channel_control3.f90` (+46 / −39) |
| Pesticides | 17 | +496 / −159 | `pest_decay.f90` (+104 / −84), `pest_pl_up.f90` (+91 / −17), `ch_rtpest.f90` (+55 / −16), `pest_tempdecay_module.f90` (+41 new), `mgt_harvbiomass.f90` (+40 / −9), `mgt_harvtuber.f90` (+31 / −8) |
| Recall | 3 | +155 / −127 | `recall_read.f90` (+87 / −115), `recalldb_read.f90` (+61 new) |
| Paddy / wetland / ET | 4 | +77 / −69 | `et_act.f90` (+64 / −63), `wetland_control.f90` (+9 / −4) |
| Everything else (carbon renumbering, control flow, hooks, small fixes, whitespace) | 56 | +712 / −774 | `actions.f90` (+92 / −71), `ero_cfactor.f90` (+90 / −90, whitespace), `time_control.f90` (+25 / −79), `aqu_1d_control.f90` (+59 / −33), `basin_module.f90` (+52 / −20), `ch_temp.f90` (+39 / −46), `hydrograph_module.f90` (+52 / −46), `nut_orgnc.f90` (−59, deleted), `manure_parm_read.f90` (−58, deleted), `nut_orgnc2.f90` (+21 / −12) |

| Reference data | Change |
|---|---|
| `refdata/IA-Clayton_Test_Case/*` → `refdata/Clayton/*` | **Renamed**: 49 files, 48 byte-identical |
| `refdata/Clayton/codes.bsn` | `carbon` 1 → **2** (+1 / −1) |
| `refdata/Ames_sub1/codes.bsn` | `carbon` 1 → **2** (+1 / −1) |
| `refdata/Osu_1hru/lum.dtl` | "minimun" → "minimum" in a header-line comment (+1 / −1). Read into `header` and discarded, so inert |

The two `codes.bsn` edits are the companion to §1. They keep both carbon fixtures on CENTURY
under the new numbering. Without them, both decks would fall into the silent no-carbon-model
state described there. `Osu_1hru` runs `carbon = 0` and is unaffected. The Clayton rename
came from the `393a3e3` conflict resolution: swat-model `dev` carried no Clayton deck.
Anything that refers to `refdata/IA-Clayton_Test_Case` must now use `refdata/Clayton`,
including this document's earlier sections.

> **Output impact:** broad, and only partly quantified.
>
> - **CENTURY (`cswat = 2`) runs:** finding #7 returns layer-1 percolating microbial C to
>   the profile, so soil C rises. The contributor reported, outside the PR, +0.73% on
>   Clayton over 18 years and +0.07% on Ames_sub1. It was not re-run here.
> - **Any deck still at `carbon = 1`:** runs with no carbon/nutrient-cycling model at all:
>   no decomposition and no mineralization. The change is large, and no message is given.
> - **Pesticide decks:**
>   - temperature-adjusted decay is switched on by the shipped `exp_sed = 1.0`;
>   - aquifer decay now uses an aquatic half-life about 10.7× longer, and no Koc retardation;
>   - root uptake, harvest removal, filter-strip and grassed-waterway retention, and
>     tillage mixing all change;
>   - under CENTURY, tillage inflates pesticide mass. Not quantified.
> - **SWAT-deg channel decks:**
>   - rating-curve velocity, and bed erosion no longer driven by the meander-bend velocity.
>     The swat-model #275 body reports, on Robit: bed −61%, bank −23%, outlet sediment
>     changed by 0.2%;
>   - the Manning's-n floor drops from 0.05 to 0.01;
>   - four sediment parameters are now fixed regardless of input. Not quantified.
> - **Paddy/wetland HRUs:** ET is reported differently, and soil evaporation is suppressed
>   under ponding. For the whole #274 patch, its body reports Robit outlet flow 1.6% lower than `dev`.
> - **Water-allocation and recall decks:** must be rebuilt for the new input formats.
> - **Anyone calibrating `nperco_lchtile`** previously had `msk_x` overwritten.
>
> The contributor's finding that only #7 moves Ames_sub1 and Clayton output is consistent
> with the code. Neither deck has channels (`file.cio channel` is all `null`), constituents,
> water allocation, recall or wetlands. Those fixtures therefore **cannot exercise** most of
> what this release changes.

---

### [61.0.2.105-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.105-odav) — 2026-09-02

**[PR #159](https://github.com/CSU-OWSI/swatplus/pull/159)** — *Harvest residue from the targeted plant only; fix a divide-by-zero, silent residue creation, and an unclamped `Exp()`*

**Executables** — [linux/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.105-odav/swatplus-61.0.2.105-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.105-odav/swatplus-61.0.2.105-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.105-odav/swatplus-61.0.2.105-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.105-odav/swatplus-61.0.2.105-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.105-odav/swatplus-61.0.2.105-odav-gnu-win_amd64-Rel.zip)

The second release of 2026-09-02, from the same contributing fork as `.104`. Two commits,
four files: three defects in `mgt_harvresidue`, plus one in `pl_leaf_gro` that hid them on
gfortran builds.

**1. `mgt_harvresidue` discarded the caller's plant targeting.** Both `mgt_sched` and
`actions` identify the crop a `residue` harvest names before calling — `mgt_sched.f90:225`
even carries a comment saying only the targeted plant should harvest. The subroutine then
took no plant index and looped `do ipl = 1, pcom(j)%npl` over the whole community. Unlike
`mgt_harvgrain` and `mgt_harvtuber`, both of which take an explicit index; that asymmetry
is why the earlier grain dual-harvest fix did not cover this path.

Three consequences followed.

| # | Defect | Symptom |
|---|---|---|
| 1a | The `bm_min` correction divides by `pl_mass(j)%abg_rsd(ipl)%m` with no guard | A residue-free plant slot evaluates `(0 − 0) < bm_min` as true, then divides `(0 − bm_min) / 0` → SIGFPE. This is the reported crash: a peanut `tuber` harvest followed two days later by a `stover_high` residue harvest of the same crop |
| 1b | `reduction_frac` is not floored at zero | A plant whose residue is *below* `bm_min` yields a negative fraction, and a negative removal is an addition — residue is **created** and the pool pinned at exactly `bm_min`. **Independent of the loop:** it needs only one crop below `bm_min`, not a multi-plant community |
| 1c | `hrc_d(j)%harv_stov_c = rsd_removed%c` assigned inside the loop | After the loop it holds the *last* plant in the community rather than the harvested one |

Instrumented on the reproducer — `GA-Early-Norfolk_peanutStoverIssue`, 1 HRU, 2000–2035,
`carbon = 1`, a five-plant community of oats, peanut, cotton, radish and pearl millet — a
peanut `stover_high` harvest on 2024-10-17 removed 882.78 kg/ha of peanut residue, then
**created 993.57 kg/ha of cotton residue from nothing** and pinned that slot at `bm_min`.
Net `abg_rsd_tot` for the day *rose* **+110.79 kg/ha** on an operation meant to remove 883,
and harvested stover carbon was reported as **0.00** kg C/ha (pearl millet, the last slot).
The 2034 recurrence behaves the same.

The fix passes `iplant` in, removes the loop, guards the denominator with
`pl_mass(j)%abg_rsd(ipl)%m > 1.e-6`, and floors `reduction_frac` at zero — taking "remove
nothing" as the reading of `bm_min` when residue is already below it. All six call sites
are updated: `mgt_sched.f90:173, 231, 285, 338` and `actions.f90:475, 591`, the last two on
the decision-table path. Dropping the loop fixes 1c as a side effect.

**2. `pl_leaf_gro` — the annual `Exp()` is unclamped while its perennial twin is not.**
The perennial `phuacc_p` branch clamps its exponent at −16; the annual branch immediately
above it did not. Once `leaf2 * phuacc` outruns `leaf1` that `Exp()` underflows, which
traps under the shipped `-ffpe-trap=invalid,zero,overflow,underflow` in `CMakeLists.txt`
(applied to Release as well as Debug). The reproducer therefore dies in 2017 and never
reaches the 2024 peanut operation, **masking** the residue defects on gfortran builds;
rebuilding with only `underflow` removed isolates it as an underflow rather than an
overflow. The same clamp is applied to the annual branch. Where it binds,
`Exp(−16) = 1.1e-7` is negligible against `phuacc`, so `f` is unchanged to single
precision.

| Source | ± |
|---|---|
| `src/mgt_harvresidue.f90` | +30 / −21 |
| `src/pl_leaf_gro.f90` | +9 / −2 |
| `src/mgt_sched.f90` | +4 / −4 |
| `src/actions.f90` | +2 / −2 |

> **Output impact:** two independent conditions. Any HRU whose plant community holds more
> than one plant and runs a `residue` harvest — the harvest now touches only the named
> crop. And, separately, **any** residue harvest, single-crop included, where the crop's
> residue is below the operation's `bm_min` — that pool is no longer inflated up to
> `bm_min`. The shipped `harv.ops` carries `stover_low` with `bm_min = 3000`, so a
> single-crop HRU holding 2,000 kg/ha of residue gained 1,000 kg/ha per harvest under the
> old code; decks using `stover_*` operations are worth checking against this. Single-plant
> communities already above `bm_min` are unaffected — `Ames_sub1` (all 84 result files) and
> `IA-Clayton_Test_Case` (22) are both **bit-identical** pre and post, which is the expected
> result rather than a weak test: neither deck meets either condition. Change 2 cannot move
> output where it does not bind, and where it binds the previous behaviour was an abort.

No reference-data changes.

---

### [61.0.2.104-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.104-odav) — 2026-09-02

**[PR #158](https://github.com/CSU-OWSI/swatplus/pull/158)** — *Fix the soil%zmx rooting-depth ratchet, document `perco`'s real transform, finish the carbon_lyr.bsn message fix*

**Executables** — [linux/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.104-odav/swatplus-61.0.2.104-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.104-odav/swatplus-61.0.2.104-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.104-odav/swatplus-61.0.2.104-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.104-odav/swatplus-61.0.2.104-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.104-odav/swatplus-61.0.2.104-odav-gnu-win_amd64-Rel.zip)

**1. `soil%zmx` rooting-depth ratchet.** `mgt_plantop` folded each plant's maximum
rooting depth into the soil profile depth at every planting via
`soil%zmx = Min(soil%zmx, plt_zmx)`. Since `soil%zmx` is initialized exactly once and
never raised again, that `Min` is a one-way ratchet: planting one shallow-rooted crop
permanently shortens the profile for every crop that follows.

On `IA-Clayton_Test_Case` (corn/soybean plus winter rye on a 2,000 mm profile), corn
reached the 1800–2000 mm layer on 90 days in 2008 and on zero days in every corn year
after soybean was first planted. `soil%zmx` is also read by `swr_percmain.f90` for
water-table depth and `swr_drains.f90` for DRAINMOD tile geometry, so tile-drained HRUs
are affected twice over.

The cap could not simply be deleted: rooting depth grows as
`2.5 * phuacc * 1000 * rdmx`, overshooting `rdmx` 2.5-fold by maturity, so clipping on
`soil%zmx` was the only thing holding a plant to its own depth. The limit moves rather
than disappears — `pl_root_gro` now takes a three-way minimum over the growth
expression, *this plant's own* maximum rooting depth, and the profile depth.

**2. `perco` documentation.** `hydrology_data_module.f90` described `perco` as a "linear
adjustment to daily perc." It is reciprocal-log: `perco_lim ≈ 0.00339 / (−ln perco)`,
clamped at 1. Comment-only change recording the closed form, the saturation point at
`perco = 0.9965134` (above which every value is identical to 1.0), and the measured
damping — a 204× span in `perco_lim` moved annual percolation only 2.1×.

**3. `carbon_lyr.bsn` error message** — completes the `carbon = 2` → `carbon = 1` fix
begun in PR #157.

| Source | ± |
|---|---|
| `src/hydrology_data_module.f90` | +27 / −1 (comment only) |
| `src/mgt_plantop.f90` | +8 / −4 |
| `src/pl_root_gro.f90` | +8 / −1 |
| `src/carbon_bsn_read.f90` | +2 / −2 |

> **Output impact:** any HRU growing more than one plant with differing `rt_dp_max` —
> essentially every rotation. IA-Clayton annual-average corn yield +1.6% with soybean
> unmoved (−0.005%); Adair corn +6.9%, soybean +0.16%. Water balance shifts consistently:
> ET up, percolation and lateral flow down. Single-crop HRUs are unaffected. The error
> was history- and order-dependent — an HRU that planted its shallowest crop in year 1
> behaved differently for the whole run than one that planted it in year 10, with nothing
> in the inputs revealing which happened.

No reference-data changes.

---

### [61.0.2.103-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.103-odav) — 2026-08-31

**[PR #157](https://github.com/CSU-OWSI/swatplus/pull/157)** — *Restore soil test input (soil_test.sol), fix a carbon.bsn error message, document nbstripout setup*

**Executables** — [linux/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.103-odav/swatplus-61.0.2.103-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.103-odav/swatplus-61.0.2.103-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.103-odav/swatplus-61.0.2.103-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.103-odav/swatplus-61.0.2.103-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.103-odav/swatplus-61.0.2.103-odav-gnu-win_amd64-Rel.zip)

The ability to read measured soil test results was dropped in the rel-62 merge (PR #155).
The consuming code survived — `sol_test` / `nmbr_soil_test_layers` in `soil_module.f90`
and a full `soils_test_adjust.f90` — but the reader did not, so nothing ever fed it and
`soils_init.f90` skipped the adjust call permanently. This restores the missing half.

| Source | ± |
|---|---|
| `src/soil_test_read.f90` | **+210 (new)** |
| `src/proc_read.f90` | +5 / −1 |
| `src/carbon_bsn_read.f90` | +2 / −2 |

| Reference data | ± |
|---|---|
| `refdata/Ames_sub1/soil_test.sol` | **+6 (new)** |

Format is `soil_name  depth_mm  bd  cbn  sand  silt  clay`, one row per tested layer,
`depth_mm` being the layer bottom; `-1` in any property means "not measured" and leaves
the `soils.sol` value in place. Read only when `codes.bsn carbon = 1` and only when the
file exists, discovered by `inquire` with no `file.cio` entry — matching the convention
already used for `carbon_lyr.bsn`. The reader rejects non-positive depths, non-ascending
or non-contiguous rows within a soil, and texture triples not totalling 100.0 (±0.01);
an unknown soil name is a warning, not a stop.

The `carbon_bsn_read.f90` change corrects an error message that told the user
`carbon.bsn` is required "when carbon is enabled (codes.bsn carbon = 2)" — mode 2 being
the retired CENTURY code that hard-stops a few lines earlier.

> **Output impact:** `Ames_sub1` runs with `carbon = 1` and now ships a `soil_test.sol`,
> so the reader fires and `soils_test_adjust` overwrites `bd`, `cbn` and texture over the
> tested depths. On a 2-year run basin soil C moves +2.9% (380,310 → 391,440 kg/ha) and
> corn yield −0.06%. **odav's regression baselines for Ames_sub1 need regenerating.**
> `IA-Clayton_Test_Case` and `Osu_1hru` ship no such file and are bit-identical.

---

### [61.0.2.102-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.102-odav) — 2026-08-28

**[PR #156](https://github.com/CSU-OWSI/swatplus/pull/156)** — *Fix three defects that let the CENTURY (cswat=1) soil model create nitrogen*

**Executables** — [linux/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.102-odav/swatplus-61.0.2.102-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.102-odav/swatplus-61.0.2.102-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.102-odav/swatplus-61.0.2.102-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.102-odav/swatplus-61.0.2.102-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.102-odav/swatplus-61.0.2.102-odav-gnu-win_amd64-Rel.zip)

Two files, ten lines, and the most significant numerical correction in the range.
`cbn_zhang2` kept two independent accounts of the same net mineralization and used one
on each side of the ledger. Algebraically identical, they diverged by +13,070.6 kg N/ha
over 34 years — matching the nitrogen created to within 0.015%.

| # | Defect | File | 34-yr effect |
|---|---|---|---|
| 1 | `MNR_AtoB = MNR_AtoB + EFCO2` adds a never-assigned variable instead of the computed `EfromCO2` (Fortran is case-insensitive, so `EFCO2` bound to a declared-but-unassigned local) | `nut_np_flow.f90` | **+13,069** |
| 2 | `org_flux%co2fstr`, the *sum* of the lignin and non-lignin shares, passed to **both** structural-litter flows | `cbn_zhang2.f90` | −131 |
| 3 | s1→s3 passes slow-humus C:N where the destination is passive humus | `cbn_zhang2.f90` | −10 |

| Source | ± |
|---|---|
| `src/cbn_zhang2.f90` | +8 / −3 |
| `src/nut_np_flow.f90` | +2 / −3 |

Defects 1 and 2 are porting errors — swat-c is correct in both cases. Defect 3 is
inherited from swat-c, and its fix rests on an internal contradiction with the EPIC
counterpart `pn5` in the same file.

On a 35-year unfertilized corn/soybean case, nitrogen created over the run drops from
**+13,068.6 to −1.7 kg N/ha**, the remainder being single-precision roundoff over
~171,000 layer-days. Soil NO₃ at end of run goes from 3,982 to 15 kg N/ha; soybean
fixation from 44 to 1,659 kg N/ha over 34 years; unfertilized corn yield from 8,748 to
862 kg/ha.

> **Output impact:** calibration-breaking for `cswat=1`; any `cswat=1` calibration or
> published result should be revisited. `cswat=0` output is byte-identical before and
> after.

No reference-data changes.

---

### [61.0.2.101-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.101-odav) — 2026-08-20

**[PR #155](https://github.com/CSU-OWSI/swatplus/pull/155)** — *Merge of rel 62 code base with CSU codebase* — 44 source files, +4,012 / −2,829.

**Executables** — [linux/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.101-odav/swatplus-61.0.2.101-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.101-odav/swatplus-61.0.2.101-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.101-odav/swatplus-61.0.2.101-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.101-odav/swatplus-61.0.2.101-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.101-odav/swatplus-61.0.2.101-odav-gnu-win_amd64-Rel.zip)

The largest source change in the range by volume. Most consequentially for users, **the
carbon input format is replaced**: the legacy `carb_coefs.cbn` is retired in favor of
`carbon.bsn` (basin scalars) plus `carbon_lyr.bsn` (per-layer coefficients).

*New source files:* `carbon_bsn_read.f90` (+194), `carbon_layers_read.f90` (+50),
`carbon_legacy_module.f90` (+651), `lsu_carbon_output.f90` (+155),
`soil_nutcarb_write_historical.f90` (+440), `soil_carbvar_write_historical.f90` (+96).

*Deleted:* `carbon_coef_read.f90` (−167), `carbon_read.f90` (−50).

*Largest modifications:* `gwflow_read.f90` (+511 / −801), `soil_nutcarb_write.f90`
(+491 / −193), `output_landscape_init.f90` (+385 / −421), `output_landscape_module.f90`
(+70 / −709), `carbon_module.f90` (+239 / −81), `soil_carbvar_write.f90` (+155 / −74),
`basin_print_codes_read.f90` (+109 / −3), `cal_parm_select.f90` (+91 / −0),
`command.f90` (+61 / −19), `gwflow_chan_read.f90` (+58 / −61).

| Reference data | Change |
|---|---|
| `refdata/Ames_sub1/carb_coefs.cbn` | **deleted** (−71) |
| `refdata/Ames_sub1/carbon.bsn`, `carbon_lyr.bsn` | **added** |
| `refdata/IA-Clayton_Test_Case/carbon.bsn`, `carbon_lyr.bsn` | **added** |
| `refdata/Osu_1hru/om_water.ini`, `plant.ini` | **added** |
| `refdata/Osu_1hru/cal_parms.cal` | +41 / −1 |
| `codes.bsn`, `file.cio`, `parameters.bsn`, `print.prt`, `wetland.wet` | small edits across all three datasets |

> **Compatibility note:** any dataset carrying only the legacy `carb_coefs.cbn` will
> abort at startup from this release onward when `codes.bsn carbon = 1`, with
> `ERROR: carbon.bsn is required when carbon is enabled`. The three reference datasets
> were converted in this PR; datasets outside `refdata/` were not.

---

### [61.0.2.100-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.100-odav) — 2026-08-06

**[PR #154](https://github.com/CSU-OWSI/swatplus/pull/154)** — *Fix decision-table irrigation silently stopping after the first few years*

**Executables** — [linux/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.100-odav/swatplus-61.0.2.100-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.100-odav/swatplus-61.0.2.100-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.100-odav/swatplus-61.0.2.100-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.100-odav/swatplus-61.0.2.100-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.100-odav/swatplus-61.0.2.100-odav-gnu-win_amd64-Rel.zip)

Auto-irrigation driven by a `lum.dtl` decision table stopped firing partway through a
run and never resumed. On `CA-Stanislaus_EoceneDC2` (36 years, single HRU) the model
applied irrigation in only 4 of 36 years — 33 events instead of 692.

1. **`hru%irr_yr` was never reset at end of year.** The `irr_year` condition caps
   irrigation per calendar year, but the line zeroing the accumulator had been commented
   out in an earlier commit, so `irr_year` compared against a run-cumulative total. Once
   past the limit the condition latched off permanently. The commit immediately before
   had just *fixed* that same line's HRU index, so the reset worked for exactly one
   commit before being disabled.
2. **Uninitialized alternative index in `plant_name_gro`.** When the named plant was not
   in the HRU's community, `conditions.f90` assigned `d_tbl%act_hit(ialt)` with `ialt`
   never set. With this repo's `-finit-local-zero -fcheck=all` GNU build that aborts on
   the first simulated day; builds without bounds checking wrote out of bounds instead.

| Source | ± |
|---|---|
| `src/conditions.f90` | +6 / −2 |
| `src/time_control.f90` | +1 / −1 |

> **Output impact:** any dataset whose `lum.dtl` uses an `irr_year` condition. On the
> test dataset total applied irrigation goes from 1,066 mm to 22,352 mm over 36 years.

Three follow-ups documented but deliberately not fixed: the southern-hemisphere reset
path still never zeroes `irr_yr`; the CSIP generator writes plant names into the
real-typed `lim_const` field (66 of 378 condition rows fail to parse); and
`dtbl_lum_read.f90` tests only `eof < 0`, swallowing `iostat > 0` read errors and
leaving alternative flags unassigned.

---

### [61.0.2.99-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.99-odav) — 2026-07-31

Three unrelated defect fixes.

**[PR #151](https://github.com/CSU-OWSI/swatplus/pull/151)** — *Fix continuous grazing applying the wrong operation's parameters on multi-day grazing*

**Executables** — Not generated specifically for this pull request, but its changes are included in the release associated with [PR #153](https://github.com/CSU-OWSI/swatplus/pull/153).

Grazing parameters lived in a single module-level scalar (`graze` in
`mgt_operations_module`), written once when grazing begins and re-read every subsequent
day. On each continuation day a grazing HRU read whichever grazing operation was written
most recently — typically a different HRU's. The per-HRU duration state
(`igrz`, `grz_days`, `ndeat`) was already per-HRU; only the parameters were not. The fix
stores the `grazeop_db` index per HRU as `grz_dbid(j)` and reloads before each daily
`pl_graze` call.

Manifests only when a run has both more than one distinct grazing operation *and*
grazing lasting more than one day. Deterministic in single-threaded runs — not a
parallelism issue.

| Source | ± |
|---|---|
| `src/hru_control.f90` | +2 / −1 |
| `src/mgt_sched.f90` | +2 / −2 |
| `src/allocate_parms.f90` | +1 / −0 |
| `src/hru_module.f90` | +1 / −0 |

> **Output impact:** on a watershed with 5 distinct grazing operations, plant biomass on
> grazed HRUs changes by up to ~27%, cascading into soil evaporation, soil carbon, NPP,
> and downstream sediment and nutrient loads. Non-grazing HRUs are bit-for-bit unchanged.

**[PR #152](https://github.com/CSU-OWSI/swatplus/pull/152)** — *Fix crashes and numerical robustness that blocked large watersheds*

**Executables** — Not generated specifically for this pull request, but its changes are included in the release associated with [PR #153](https://github.com/CSU-OWSI/swatplus/pull/153).

Three independent problems that prevented a large real watershed from completing with
the shipped FPE trap enabled:

1. **`recall_read.f90` day-1 segfault.** The duplicate-name check compared an object to
   itself (`recall_db(irec)…== recall_db(irec)…`), always true, so every recall object
   after the first was flagged a duplicate and skipped reading its data, leaving
   `recall%hd` unallocated. One-line fix to compare against `recall_db(iprev)`.
2. **Zero-flow denormal underflow guards** across reaches, reservoirs and aquifers,
   where near-zero flow produces subnormal intermediates that trip
   `-ffpe-trap=underflow`. Each guard flushes the physically-zero case to 0.
3. **Channel soluble-P ill-conditioning** in `ch_watqual4.f90`. Concentration computed
   as `1000 × mass / flow` blows up as flow → 0, feeding a nonlinear reaction chain
   guarded by a hard `< 1.e-6` threshold; a sub-ULP change in flow flips the threshold.
   A `1.e-6 m³/day` low-flow floor removes a 170× divergence between `-O0` and `-O3`
   builds of identical source.

Largest changes: `hydrograph_module.f90` (+30 / −17), `res_nutrient.f90` (+22 / −9),
`wq_semianalyt.f90` (+14 / −13), `wq_k2m.f90` (+13 / −7), `res_sediment.f90` (+11 / −5),
`ch_temp.f90` (+8 / −8), `ch_watqual4.f90` (+6 / −1), `aqu_1d_control.f90` (+5 / −2).

Validated on Raccoon Creek (7,949 HRUs, 1,370 channels, 49 reservoirs, 33 aquifers,
33 recall objects), 10-year run, `cswat=1`, trap on.

**[PR #153](https://github.com/CSU-OWSI/swatplus/pull/153)** — *Fix CENTURY (cswat=1) net mineralization dumping the whole nitrate pool into ammonium*

**Executables** — [linux/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.99-odav/swatplus-61.0.2.99-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.99-odav/swatplus-61.0.2.99-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.99-odav/swatplus-61.0.2.99-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.99-odav/swatplus-61.0.2.99-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.99-odav/swatplus-61.0.2.99-odav-gnu-win_amd64-Rel.zip)

| Source | ± |
|---|---|
| `src/cbn_zhang2.f90` | +26 / −4 |
| `src/res_nutrient.f90` | +18 / −0 |

Three defects: a `no3_new = min(no3, rnmn)` derivation with a three-orders-of-magnitude
scale mismatch (amplified downstream by `nut_nitvol` volatilization); a missing `else`
branch; and a latent `res_nutrient` underflow. On the Clayton case the NO₃/NH₄ split
moves from 0.14 / 139.19 to 139.30 / 0.52.

> **Output impact:** described by the author as calibration-breaking, with yields up
> 39–80%.

No reference-data changes in this release.

---

### [61.0.2.98-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.98-odav) — 2026-07-22

**[PR #150](https://github.com/CSU-OWSI/swatplus/pull/150)** — *Updated above/below ground residue and added helper utilities in test folder…*

**Executables** — [linux/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.98-odav/swatplus-61.0.2.98-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.98-odav/swatplus-61.0.2.98-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.98-odav/swatplus-61.0.2.98-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.98-odav/swatplus-61.0.2.98-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.98-odav/swatplus-61.0.2.98-odav-gnu-win_amd64-Rel.zip)

**No source changes.** Reference data only.

| Reference data | ± | |
|---|---|---|
| `refdata/Ames_sub1/.testfiles.tst` | +42 / −0 | added |
| `refdata/IA-Clayton_Test_Case/fertilizer.frt` | +48 / −48 | |
| `refdata/Ames_sub1/manure_om.frt` | +1 / −1 | |
| `refdata/IA-Clayton_Test_Case/manure_om.frt` | +1 / −1 | |

---

### [61.0.2.97-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.97-odav) — 2026-07-20

**[PR #149](https://github.com/CSU-OWSI/swatplus/pull/149)** — *Abg blg rsd changes* — 36 source files, the largest science change in the range.

**Executables** — [linux/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.97-odav/swatplus-61.0.2.97-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.97-odav/swatplus-61.0.2.97-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.97-odav/swatplus-61.0.2.97-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.97-odav/swatplus-61.0.2.97-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.97-odav/swatplus-61.0.2.97-odav-gnu-win_amd64-Rel.zip)

`plants.plt`'s reader mixed up above- and below-ground lignin fractions, which genuinely
differ (alfalfa 0.09 vs 0.20), and soil residue carried no memory of whether it came from
surface litter or roots — even though CENTURY decomposes each with a different lignin
split. This PR:

- Fixes the `plants.plt` lignin column mis-read.
- Adds a nested `residue_origin` type (`{abg, blg}`) to the soil residue pool, with
  component-wise `+`, `−` and scalar-multiply operators so tillage and biomixing
  arithmetic carry origin through automatically. `cbn_rsd_transfer` then partitions
  above- and below-ground residue separately, each with its own lignin-driven rate.
- Reworks `pl_burnop` (fire) for correct C/P mass balance and populates all three burn
  `emit_c` outputs.
- Renames `pl_mass%rsd` → `%abg_rsd` (surface pool only).
- Fixes three further carbon-accounting bugs found during validation: a stale
  implicit-SAVE `c_microb_sed` in `nut_orgnc2` draining soil microbial C on erosion-free
  HRUs; basin residue in `soil_nutcarb_write` using only the last HRU's value instead of
  an area-weighted sum; and basin soil carbon reporting zero under `cswat==0`.
- Adds a flush-guarded `fmul` helper against denormal-underflow crashes on long carbon
  runs, without relaxing `-ffpe-trap=underflow`.

Largest source changes: `organic_mineral_mass_module.f90` (+84 / −21),
`cbn_surfrsd_decomp.f90` (+49 / −48), `cbn_rsd_transfer.f90` (+36 / −32),
`soil_nutcarb_write.f90` (+35 / −13), `nut_nminrl.f90` (+22 / −14),
`pl_burnop.f90` (+22 / −13), `mgt_sched.f90` (+20 / −20), `actions.f90` (+18 / −18),
`cbn_zhang2.f90` (+16 / −10). `cbn_rsd_decomp.f90` is deleted (−183).

**Reference data:** 58 files, **all pure deletions (−59,923 lines)** — stale generated
run output accidentally committed under `refdata/` (`hru_cbn_lyr.txt`, `simulation.out`,
`mgt_out.txt`, `crop_yld_yr.txt`, the `basin_*_aa.txt` family, and similar). No input
file was modified.

> **Output impact:** the new code sequesters less soil carbon — described by the author
> as a bias correction, not a regression. Validated on the Clayton CENTURY test case:
> −1.52 Mg/ha by 2015, and −2.72 Mg/ha (−5.9%) in top-300 mm sequestered carbon by 2025.

---

### [61.0.2.96-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.96-odav) — 2026-07-07

**[PR #148](https://github.com/CSU-OWSI/swatplus/pull/148)** — *Graze operation deposits manure via manure_om (surface-only), like manu*

**Executables** — [linux/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.96-odav/swatplus-61.0.2.96-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.96-odav/swatplus-61.0.2.96-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.96-odav/swatplus-61.0.2.96-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.96-odav/swatplus-61.0.2.96-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.96-odav/swatplus-61.0.2.96-odav-gnu-win_amd64-Rel.zip)

The `graz` operation now applies manure through `pl_manure` using the manure constituent
databases (`manure_db.frt` / `manure_om.frt`) rather than the fertilizer database, and
deposits to the soil surface only (`surf_frac = 1.0`), mirroring the existing `manu`
operation. This replaces a ~55-line hand-rolled block in `pl_graze` that duplicated
`pl_manure`'s CENTURY C/N allocation. It also fixes a latent bug where the old C:N ratio
used `fminp` (phosphorus) instead of nitrogen.

`pl_manure`'s signature changes from `fertop` (integer chem-app index) to `surf_frac`
(real fraction); existing `manu` callers pass `chemapp_db(ifertop)%surf_frac`, so their
behavior is unchanged.

| Source | ± |
|---|---|
| `src/pl_graze.f90` | +10 / −57 |
| `src/mgt_read_grazeops.f90` | +5 / −3 |
| `src/pl_manure.f90` | +5 / −4 |
| `src/actions.f90` | +1 / −1 |
| `src/mgt_sched.f90` | +1 / −1 |

| Reference data | ± |
|---|---|
| `refdata/Ames_sub1/manure_db.frt` | +13 / −0 |
| `refdata/Ames_sub1/manure_om.frt` | +13 / −0 |

Twelve fresh-manure entries (`dairy/beef/veal/swine/sheep/goat/horse/layer/broil/trkey/duck_fr`
plus `livestk_fr`) were appended so `graze.ops` names crosswalk to the manure database.
The 112 existing stock entries are unchanged.

> **Caveat carried by the PR author:** these additions are explicitly temporary.
> `frac_water` / `fcbn` for the new `*_fr` entries are proxies borrowed from existing
> Midwest "solid" manure rows, and `livestk_fr` is defined as Midwest beef solid. They
> exist to get a running model and should be replaced with real fresh-manure constituent
> data.

---

### Releases .90 – .95 at a glance: one continuous debugging arc

These six releases are not six independent changes. They are **one feature — the Mathers
carbon-pool initialization — being introduced and then debugged over five PRs**, with a
separate residue/non-lignin thread joining at `.95`. Every PR in this span has an empty or
one-line body, so the arc is invisible from the PR list alone; what follows was
reconstructed from the diffs.

The feature implements the humus-pool initialization of *"Updating carbon pool
initialization within DSSAT-CENTURY"* (Soil Science Society of America Journal, 2025),
selectable by a `mathers_method` switch in `carb_coefs.cbn`. It is confined to
`soil_nutcarb_init.f90`, which runs **once per HRU per layer at startup** — so everything
here changes the *initial* size of the CENTURY pools, and therefore every subsequent
`cswat=1` result, without touching any daily routine.

| Release | PR | What it did to `soil_nutcarb_init.f90` |
|---|---|---|
| .90 | #135 | **Introduced** Mathers, sizing the **slow** humus pool. Three latent problems shipped with it (below). |
| .91 | #136 | Renamed `frac_seq`/`frac_not_seq` → `frac_litter`, and **removed the `frac_seq` multiplier from every pool** |
| .92 | #137 | **Repurposed** Mathers from the slow pool to the **passive** pool; slow becomes the residual. Introduced a copy-paste defect. |
| .92 | #138 | Fixed the litter-pool initialization arithmetic |
| .93 | #144 | **Fixed the unit errors** from #135 and the copy-paste defect from #137; added a 0.96 cap |
| .94 | #145 | One line: made the slow-pool residual consistent in the uncapped branch |

**The three problems introduced in #135**, all corrected by #144 three releases later:

1. **Threshold in the wrong units.** `soil%phys%clay` and `%silt` are percent (0–100, per
   `soil_module.f90:40`), but the branch tested `(clay + silt) >= 0.35`. For any real soil
   that is always true, so the low-texture regression was **dead code**.
2. **Percent treated as a fraction.** `0.0053 * 100.0 * (clay + silt)` multiplies an
   already-percent quantity by 100, then divides the result by 100 — the two errors do not
   cancel, because the intercept (`0.41`) is not scaled with them.
3. **`frac_seq` scaling.** Every pool was multiplied by `org_frac%frac_seq` (0.95).

**The defect introduced in #137** and fixed in #144: after assigning `hp%c`, the passive
pool's mass, N and P were derived from **`hs%c`** — the *slow* pool's carbon — rather than
from the `hp%c` just computed:

```fortran
soil1(ihru)%hp(ly)%c = mathers_frac * soil1(ihru)%tot(ly)%c
soil1(ihru)%hp(ly)%m = soil1(ihru)%hs(ly)%c / 0.58    ! reads hs%c, should be hp%c
soil1(ihru)%hp(ly)%n = soil1(ihru)%hs(ly)%c / 10.     ! reads hs%c
soil1(ihru)%hp(ly)%p = soil1(ihru)%hs(ly)%c / 80.     ! reads hs%c
```

In #137's reordering the slow pool is assigned *after* this block, so `hs%c` holds a stale
value at that point. Releases `.92` is the only one shipped with it.

**#137 also mutated a module-level input.** `org_frac%frac_hum_passive = mathers_frac`
overwrote the value read from `carb_coefs.cbn` inside the per-layer loop, destroying it for
every later layer and HRU. #144 replaced it with a local.

The settled form, from `.93` onward:

```fortran
if ((clay + silt) >= 35.0) then
  mathers_stable_carbon_pct = .41  + 0.0053 * (clay + silt)
else
  mathers_stable_carbon_pct = .069 + 0.015  * (clay + silt)
end if
frac_hum_passive = mathers_stable_carbon_pct / soil(ihru)%phys(ly)%cbn   ! both percent
if (frac_hum_passive > .96) frac_hum_passive = .96                       ! cap
frac_hum_slow = 1.0 - frac_hum_passive - org_frac%frac_hum_microb        ! residual
```

> **Reading these six releases for calibration purposes:** the pool sizes produced by
> `cswat=1` differ at `.90`, `.91`, `.92`, `.93` and `.94`. `.92` in particular carries the
> stale-`hs%c` defect. The first version of this feature that is internally consistent is
> **`.94`**. Anything calibrated against `.90`–`.93` should be regarded as calibrated
> against intermediate states of a feature under development.

---

### [61.0.2.95-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.95-odav) — 2026-07-06

A different thread: the **non-lignin structural carbon pool**. CENTURY splits structural
litter into lignin and non-lignin, and `cbn_zhang2` reconstitutes `str%c` as
`nonlig%c + lig%c`. Several routines were adding structural carbon to the whole-struct pool
but never to `nonlig%c`, so the reconstitution silently discarded it.

**[PR #146](https://github.com/CSU-OWSI/swatplus/pull/146)** — *Correction to set up non-lignin pools in cbn_rsd_tranfer and cbn_surfresidue_decomp* — **body empty.** Three distinct fixes, recoverable only from the code comments:

**Executables** — Not generated specifically for this pull request, but its changes are included in the release associated with [PR #147](https://github.com/CSU-OWSI/swatplus/pull/147).

- **`plant_parm_read.f90` — wrong column.** `lig_frac_abg` was being loaded from
  `res_part_fracs%str_frac` (the *structural* fraction) instead of
  `res_part_fracs%lig_frac` (the *lignin* fraction). It is used as CLG in
  `cbn_surfrsd_decomp`'s CENTURY split.
- **`cbn_rsd_transfer.f90` — the metabolic/structural split.** Replaces
  `str_frac = lig_frac / 0.80`, which forced lignin to be exactly 80% of the structural
  pool and *could drive the metabolic fraction negative*, with the CENTURY split driven by
  the residue lignin-to-nitrogen ratio, computed independently of the lignin fraction, with
  all residue lignin then placed in the structural pool. High-lignin residue now receives a
  larger structural fraction.
- **`cbn_surfrsd_decomp.f90` — the non-lignin share.** Adds
  `nonlig%c += (str_frac_abg − lig_frac_abg) * decomp%c`. Without it, per the added
  comment, "`nonlig%c` decays to zero and structural carbon becomes 100% lignin."

| Source | ± |
|---|---|
| `src/cbn_rsd_transfer.f90` | +27 / −6 |
| `src/cbn_rsd_decomp.f90` | +9 / −1 |
| `src/cbn_surfrsd_decomp.f90` | +7 / −0 |
| `src/plant_parm_read.f90` | +4 / −1 |
| `src/mgt_newtillmix_cswat1.f90` | +3 / −0 |

**[PR #147](https://github.com/CSU-OWSI/swatplus/pull/147)** — *Changes to routines to create and track non-lignin pool consistently.* — **body empty.**

**Executables** — [linux/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.95-odav/swatplus-61.0.2.95-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.95-odav/swatplus-61.0.2.95-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.95-odav/swatplus-61.0.2.95-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.95-odav/swatplus-61.0.2.95-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.95-odav/swatplus-61.0.2.95-odav-gnu-win_amd64-Rel.zip)

Completes #146 across the five remaining paths that create or move structural carbon. In
`pl_graze`, `pl_manure` and `pl_fert` the non-lignin structural carbon **was being added to
`lig%n` — a nitrogen field — instead of `nonlig%c`**, so per the added comments roughly
**82.5% of the structural carbon from grazing manure, applied manure and fertilizer was
lost** at the point of application. `mgt_biomix` and `mgt_newtillmix_wet` gain `nonlig` in
their mixing arithmetic, which had moved the other pools but not this one.

| Source | ± | Fix |
|---|---|---|
| `src/pl_graze.f90` | +4 / −1 | Grazed-manure structural C to `nonlig%c`, not `lig%n` |
| `src/pl_manure.f90` | +4 / −2 | Applied-manure structural C, same |
| `src/pl_fert.f90` | +3 / −0 | Fertilizer organic structural C, same |
| `src/mgt_biomix.f90` | +3 / −0 | `nonlig` carried through biological mixing |
| `src/mgt_newtillmix_wet.f90` | +3 / −1 | `nonlig` carried through wet-tillage mixing |

No reference-data changes in this release.

> **Output impact:** both PRs change `cswat=1` structural-carbon accounting wherever
> residue, manure, fertilizer or tillage is involved — which is essentially every
> agricultural HRU. Neither PR quantified it.

---

### [61.0.2.94-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.94-odav) — 2026-07-03

**[PR #145](https://github.com/CSU-OWSI/swatplus/pull/145)** — *Corrected the calculation of frac_hum_slow pool in soil_nutcarb_init.f90* — **body empty.**

**Executables** — [linux/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.94-odav/swatplus-61.0.2.94-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.94-odav/swatplus-61.0.2.94-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.94-odav/swatplus-61.0.2.94-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.94-odav/swatplus-61.0.2.94-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.94-odav/swatplus-61.0.2.94-odav-gnu-win_amd64-Rel.zip)

One line, closing the last inconsistency in the arc. #144 added the `0.96` cap on
`frac_hum_passive` with two branches; the capped branch recomputed the slow fraction as the
residual, but the **uncapped** branch — the normal path — still took `frac_hum_slow`
straight from the input file:

```fortran
  else
-   frac_hum_slow = org_frac%frac_hum_slow
+   frac_hum_slow = 1.0 - frac_hum_passive - org_frac%frac_hum_microb
  endif
```

Without it, the three fractions did not sum to 1 on the ordinary path, so total initialized
carbon did not equal layer carbon. **`.94` is the first release in which the Mathers
initialization is internally consistent.**

| Source | ± |
|---|---|
| `src/soil_nutcarb_init.f90` | +1 / −1 |

No reference-data changes.

---

### [61.0.2.93-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.93-odav) — 2026-07-02

Five PRs and 783 commits, but the bulk is documentation, Codespaces configuration, and
workshop notebooks. **PR #140 alone accounts for 716 of those commits and touches no
`src/` or `refdata/` file at all**; PR #142 likewise touches neither.

**[PR #139](https://github.com/CSU-OWSI/swatplus/pull/139)** — *Updated the codespaces docker and .json files and other misc stuff*

**Executables** — Not generated specifically for this pull request, but its changes are included in the release associated with [PR #144](https://github.com/CSU-OWSI/swatplus/pull/144).

Adds the complete **`refdata/IA-Clayton_Test_Case` dataset — 48 new files**, including
three 6,578-line weather series (`wth.pcp`, `wth.slr`, `wth.tmp`), and rewrites
`Ames_sub1/carb_coefs.cbn`. Source changes are cleanup: removal of commented-out litter
arithmetic superseded by PR #138, and trailing-newline fixes.

| Source | ± | | Reference data | ± |
|---|---|---|---|---|
| `src/soil_nutcarb_write.f90` | +3 / −3 | | `refdata/IA-Clayton_Test_Case/*` | 48 files added (+21129) |
| `src/soil_nutcarb_init.f90` | +0 / −6 | | `refdata/Ames_sub1/carb_coefs.cbn` | +21 / −32 |
| `src/mgt_tillfactor.f90` | +1 / −1 | | | |

**[PR #140](https://github.com/CSU-OWSI/swatplus/pull/140)** — *Changes to workshop jupyter notebook…* — 716 commits, **no `src/` or `refdata/` changes**.

**Executables** — Not generated for this pull request, which changes no `src/` or `refdata/` files; the release for this interval is associated with [PR #144](https://github.com/CSU-OWSI/swatplus/pull/144).

**[PR #141](https://github.com/CSU-OWSI/swatplus/pull/141)** — *reference data changes for swatplus workshop* — removes a stale `external`
declaration for the deleted `mgt_newtillmix_cswat3`. `src/hru_control.f90` +2/−2;
`refdata/IA-Clayton_Test_Case/print.prt` +5/−4.

**Executables** — Not generated specifically for this pull request, but its changes are included in the release associated with [PR #144](https://github.com/CSU-OWSI/swatplus/pull/144).

**[PR #142](https://github.com/CSU-OWSI/swatplus/pull/142)** — *Workshop Greece 2026 documentation changes.* — no `src/` or `refdata/` changes.

**Executables** — Not generated for this pull request, which changes no `src/` or `refdata/` files; the release for this interval is associated with [PR #144](https://github.com/CSU-OWSI/swatplus/pull/144).

**[PR #144](https://github.com/CSU-OWSI/swatplus/pull/144)** — *Adjusted soil_nutcarb_init to initialize carbon pools using mather's approach to estimate passive pool carbon.* — **body empty. This is the release's substantive change: it is the bug-fix PR for #135 and #137.**

**Executables** — [linux/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.93-odav/swatplus-61.0.2.93-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.93-odav/swatplus-61.0.2.93-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.93-odav/swatplus-61.0.2.93-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.93-odav/swatplus-61.0.2.93-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.93-odav/swatplus-61.0.2.93-odav-gnu-win_amd64-Rel.zip)

Four corrections in one commit:

1. **Threshold units.** `(clay + silt) >= 0.35` → `>= 35.0`. The low-texture regression
   branch, dead since `.90`, becomes reachable.
2. **Percent/fraction arithmetic.** The spurious `* 100.0` and `/ 100.0` are dropped. The
   regression now yields `mathers_stable_carbon_pct`, an explicit percent, converted to a
   fraction by dividing by `soil%phys%cbn` (also percent) — a dimensionally coherent
   operation the earlier code never performed.
3. **The stale `hs%c` reads** are corrected to `hp%c`.
4. **Module-state mutation removed.** `frac_hum_passive` becomes a local variable, so the
   `carb_coefs.cbn` input survives the layer loop. A `0.96` cap is added, with the stable
   carbon percentage recomputed when the cap binds.

The variable naming was also made explicit about units — `mathers_frac` splits into
`mathers_stable_carbon_pct` and `mathers_stable_carbon_frac` — which is what makes the
original error legible.

`nut_solp.f90` separately gains a guard flushing `soil1%mp%lab` below `1.e-10` to zero, to
prevent a gfortran runtime error.

| Source | ± |
|---|---|
| `src/soil_nutcarb_init.f90` | +25 / −19 |
| `src/nut_solp.f90` | +17 / −5 |
| `src/cbn_zhang2.f90` | +14 / −13 |

| Reference data | ± |
|---|---|
| `refdata/IA-Clayton_Test_Case/carb_coefs.cbn` | +1 / −1 |

---

### [61.0.2.92-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.92-odav) — 2026-06-05

**[PR #137](https://github.com/CSU-OWSI/swatplus/pull/137)** — *Changed soil_nutcarb_init to use mathers equations to calculate slow pool and updated comments in carb_coef.cbn file.* — **body empty. The title describes the opposite of what the commit does.**

**Executables** — Not generated specifically for this pull request, but its changes are included in the release associated with [PR #138](https://github.com/CSU-OWSI/swatplus/pull/138).

Mathers is moved off the slow pool and onto the **passive** pool. The regression output is
now the passive-humus fraction; the slow pool becomes whatever is left:

```fortran
org_frac%frac_hum_passive = mathers_frac
org_frac%frac_hum_slow    = 1.0 - (org_frac%frac_hum_passive + org_frac%frac_hum_microb)
```

Microbial-pool initialization is hoisted above the humus block so the residual can be
computed. This is a substantive reinterpretation of the method — under `.90`/`.91` the
regression set the *intermediate* pool and passive came from the input; from `.92` it sets
the *most stable* pool and the intermediate one absorbs the balance.

Two defects ship with it, both fixed in `.93` by #144: the passive pool's `%m`, `%n` and
`%p` read `hs%c` instead of `hp%c`, and the module-level `org_frac%frac_hum_passive` input
is overwritten inside the per-layer loop.

| Source | ± |
|---|---|
| `src/soil_nutcarb_init.f90` | +35 / −23 |

| Reference data | ± |
|---|---|
| `refdata/Ames_sub1/carb_coefs.cbn` | +10 / −2 |

**[PR #138](https://github.com/CSU-OWSI/swatplus/pull/138)** — *Made adjustments to correct an error in adding litter pools on initialization* — body is the tail of the truncated title, "…lization".

**Executables** — [linux/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.92-odav/swatplus-61.0.2.92-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.92-odav/swatplus-61.0.2.92-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.92-odav/swatplus-61.0.2.92-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.92-odav/swatplus-61.0.2.92-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.92-odav/swatplus-61.0.2.92-odav-gnu-win_amd64-Rel.zip)

The litter pools were being initialized as `(1.0 + frac_litter) * 0.85 * tot%c` — that is,
**105% of total layer carbon** placed in the metabolic pool alone, with the same error on
the 0.15 structural share. Corrected to `frac_litter * 0.85 * tot%c`, and pool mass is now
derived from pool carbon (`c / 0.58`) rather than scaled separately from total mass. The
non-Mathers default for `frac_litter` also changes from `1.e-6` to `0.0`.

| Source | ± |
|---|---|
| `src/soil_nutcarb_init.f90` | +9 / −5 |

> **Output impact:** substantial for `cswat=1`. The metabolic and structural litter pools
> go from ~105% of layer carbon to 5% of it — a factor of about 21. Not quantified in
> the PR.

---

### [61.0.2.91-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.91-odav) — 2026-05-28

**[PR #136](https://github.com/CSU-OWSI/swatplus/pull/136)** — *Changed frac_seq to frac_litter in carb_coefs.cbn file* — **body empty.**

**Executables** — [linux/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.91-odav/swatplus-61.0.2.91-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.91-odav/swatplus-61.0.2.91-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.91-odav/swatplus-61.0.2.91-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.91-odav/swatplus-61.0.2.91-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.91-odav/swatplus-61.0.2.91-odav-gnu-win_amd64-Rel.zip)

The title reads as a rename. **It is not only a rename** — it is a change of meaning and a
change of results.

The paired `org_frac%frac_seq` (0.95, "fraction of total carbon that is sequestered") and
`org_frac%frac_not_seq` (0.05) are replaced by a single `org_frac%frac_litter` (0.05,
"fraction of total carbon that will be added as litter"). With the sequestered/not-
sequestered distinction gone, **the `frac_seq` multiplier is removed from every pool
initialization**:

```fortran
- soil1(ihru)%hp(ly)%m = org_frac%frac_seq * org_frac%frac_hum_passive * tot%m
+ soil1(ihru)%hp(ly)%m =                     org_frac%frac_hum_passive * tot%m
```

The same removal is applied to the slow pool, the microbial pool, and both Mathers
branches. Every CENTURY humus pool therefore initializes about **1/0.95 ≈ 5.3% larger**
than in `.90`. The litter pools switch from `frac_not_seq` to `frac_litter` — numerically
the same 0.05, but now a named input rather than a derived complement.

| Source | ± | Role |
|---|---|---|
| `src/soil_nutcarb_init.f90` | +18 / −18 | `frac_seq` multiplier removed from all pools |
| `src/carbon_coef_read.f90` | +2 / −2 | Reader keyword `frac_seq` → `frac_litter` |
| `src/carbon_module.f90` | +2 / −3 | Two fields collapse into one |

| Reference data | ± |
|---|---|
| `refdata/Ames_sub1/carb_coefs.cbn` | +2 / −2 |
| `refdata/Ames_sub1/codes.bsn` | +1 / −1 |

> **Output impact:** all `cswat=1` initial humus pools increase ~5.3%. Not quantified in
> the PR. **A decks-level compatibility break as well:** `carb_coefs.cbn` files written
> with a `frac_seq` row no longer supply the value the reader now looks for.

*Also in this interval:* PR #208 and PR #209, both back-merges from `odav/main` into the
fork. Zero new commits; no content in this release.

---

### [61.0.2.90-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.90-odav) — 2026-05-22

**[PR #135](https://github.com/CSU-OWSI/swatplus/pull/135)** — *Added the Mather's method in carb_coefs.cbm and soil_nutcarb_init.f90 and other miscellaneous clean up.* — **body empty.**

**Executables** — [linux/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.90-odav/swatplus-61.0.2.90-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.90-odav/swatplus-61.0.2.90-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.90-odav/swatplus-61.0.2.90-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.90-odav/swatplus-61.0.2.90-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.90-odav/swatplus-61.0.2.90-odav-gnu-win_amd64-Rel.zip)

Four commits: the initial Mathers implementation, the `mathers_method` key added to
`carb_coefs.cbn`, a logical-comparison fix in `soil_nutcarb_init`, and removal of a stray
PNG.

**What the code does.** A new `mathers_method` logical selects between the original
initialization and a texture-driven one. When on, the **slow** humus pool is sized from a
regression on silt+clay rather than from the fixed `frac_hum_slow` input, and its mass is
derived as `c / 0.58` rather than scaled independently from total mass. `frac_seq` also
stops being hardcoded — it had been written as the literal `1.0 - .95` — and is read from
the input file with a guard for values at or above 1.0.

| Source | ± | Role |
|---|---|---|
| `src/soil_nutcarb_init.f90` | +33 / −7 | The Mathers block and the `frac_seq` guard |
| `src/carbon_coef_read.f90` | +6 / −0 | Reads the new `mathers_method` key |
| `src/carbon_module.f90` | +1 / −0 | `mathers_method` logical added to `org_frac` |

| Reference data | ± |
|---|---|
| `refdata/Ames_sub1/carb_coefs.cbn` | +8 / −1 |

> **Output impact:** changes CENTURY pool sizes for any `cswat=1` run with
> `mathers_method` on. Not quantified in the PR. Carries the three problems listed above.

---

### [61.0.2.89-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.89-odav) — 2026-05-19

**[PR #134](https://github.com/CSU-OWSI/swatplus/pull/134)** — *Update to cbn_zhang2 to increase cs maximum, cleaned soil_nutcarb_write and command and updated dockerfile for codespaces.* — **body empty.**

**Executables** — [linux/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.89-odav/swatplus-61.0.2.89-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.89-odav/swatplus-61.0.2.89-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.89-odav/swatplus-61.0.2.89-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.89-odav/swatplus-61.0.2.89-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.89-odav/swatplus-61.0.2.89-odav-gnu-win_amd64-Rel.zip)

Eight commits. Three touch only `.devcontainer/` and `jupyter_notebooks/carbon.ipynb`.

**1. CENTURY decomposition cap raised** (`cbn_zhang2`, `cswat=1`). The combined rate factor
`org_con%cs = min(cap, sqrt(cdg·sut)·0.9·ox·till_eff)` goes from a cap of 10 to 15. The commit
message says "min value"; it is the maximum. The cap binds only when the product exceeds 10,
which in practice means a large tillage multiplier (`till_eff = 1 + tillagef` under
`idc_till = 3`). It therefore matters in the days after tillage.

**2. Root distribution refreshed daily. Not mentioned in the title or body.** `pl_root_gro`
now ends with `call pl_rootfr(j)`, so each plant's per-layer root fractions `plg%rtfr` follow
the current root depth every growth day. Before, `rtfr` was recomputed only at plant
initialization, kill (`mgt_killop`) and tuber harvest (`mgt_harvtuber`), and both of those
recompute it themselves before use. The model consumer that changes is `pl_mortality`. At year
end it moves the dead roots of any plant whose above-ground biomass exceeds `bmx_peren` into
soil residue by `rtfr`, which until now came from whichever profile was computed last. The motivating consumer is output: a
new `root_mass` column in `hru_cpool_stat`, built from `rtfr · root mass`.

**3. Output cleanup.** In `soil_nutcarb_write`, `print_soil_lyr_depths` is renamed `write_hdr`.
The `hru_seq_lyr` block is re-indented (the data writes were already outside the header test),
non-standard `write (…),` commas are removed, and a stray `+ +` is fixed. `command.f90` is
re-indented and commented, with the same calls in the same conditions. All of this was checked
against the diff.

| Source | ± | Role |
|---|---|---|
| `src/soil_nutcarb_write.f90` | +33 / −28 | `write_hdr` rename; `root_mass` column; cleanup |
| `src/command.f90` | +17 / −15 | Indentation and comments only |
| `src/pl_root_gro.f90` | +2 / −0 | Daily `call pl_rootfr(j)` |
| `src/output_landscape_module.f90` | +2 / −0 | `root_mass` header and units |
| `src/cbn_zhang2.f90` | +1 / −1 | `cs` cap 10 → 15 |

| Reference data | ± |
|---|---|
| `refdata/Ames_sub1/print.prt` | +6 / −38 |

The `print.prt` edit selects output and changes no simulated value. `use_obj_lbls` goes `n` →
`y`, so `basin_print_codes_read` reads rows by label. Under that reader, objects left out take
the `print_interval` default `n`. All basin, region, LSU, channel, aquifer, reservoir, recall,
hyd, ru and pest rows are dropped, which turns their average-annual files off. `hru_wb`, `hru_nb`
and `hru_pw` become daily, and `hru_cb` and `hru_cb_vars` are added as daily-by-layer (`l`). The
fixture's output file set changes, and so does any baseline built on it.

**State of the carbon initialization at this release, which `.90` starts from.** The Mathers
work in `.90` (PR #135) modifies the following, so it is recorded here as found at
`61.0.2.89-odav`. `soil_nutcarb_init` sizes every CENTURY pool from fixed fractions of layer
totals. The passive, slow and microbial pools are `org_frac%frac_seq × frac_hum_{passive,slow,microb}`
× `tot`, with `frac_seq` read from `carb_coefs.cbn` (0.95). The litter pools use
`org_frac%frac_not_seq`, **hard-coded as `1.0 - .95`** inside the layer loop: metabolic is
0.85 of it and structural 0.15, lignin is 0.8 × structural, and non-lignin (from `.86`) is
structural − lignin. There is no `mathers_method` key. `Ames_sub1/carb_coefs.cbn` carries
`org_frac 0.95 0.02 0.44 0.54` (the slow/passive order swapped at `.84`) and
`till_eff_days 100`. Its header still reads "used if cswat == 2 or cswat == 3", although CENTURY
has been `cswat == 1` since `.79`. `.90` corrects that header. Two open CENTURY defects carry
into the Mathers arc: the `.86` structural-C rebuild from `lig%c` (fixed `.93`), and
non-lignin C added to `lig%n` by `pl_manure` and `pl_graze` (fixed `.95`).

> **Output impact:** `cswat=1` runs, through the higher `cs` cap (mainly in post-tillage
> windows). Year-end root die-off (`pl_mortality`) now uses a current root profile. Not quantified
> in the PR. `Ames_sub1` output files change by selection only.

---

### [61.0.2.88-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.88-odav) — 2026-05-15

**[PR #133](https://github.com/CSU-OWSI/swatplus/pull/133)** — *Fixed issue of tillagef not being initialized to 0. in cbn_zhang2.*

**Executables** — [linux/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.88-odav/swatplus-61.0.2.88-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.88-odav/swatplus-61.0.2.88-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.88-odav/swatplus-61.0.2.88-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.88-odav/swatplus-61.0.2.88-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.88-odav/swatplus-61.0.2.88-odav-gnu-win_amd64-Rel.zip)

One commit, three files.

**`cbn_zhang2`. The title names the wrong variable, and the fix is output-only.** The two new
lines zero `org_con%resp` and `org_con%till_eff`, not `tillagef`, at the top of each layer
iteration, before `soil1(j)%org_con_lr(k) = org_con` is stored. `org_con` is a module variable.
`till_eff` is set to 1.0 and used only inside the `stemp > 0 .and. st > 0` block, and `resp`
is assigned only there too. Neither value feeds a calculation outside that block. For frozen or
dry layers, `org_con_lr(k)` used to carry the previous layer's or HRU's `till_eff` and `resp`
into `hru_carbvars`; it now reports 0. Simulated pools do not change.

**`mgt_biomix`. Not output-only.** When the per-layer loop reaches the first layer at or below
0 °C, that layer's `soil%ly(l)%bmix` is now set to 0 before the loop exits. Inside a tillage
window (`tillage_days > 0`), the `.84` consolidation ramp increments the *stored* `bmix`, so a
layer that froze now restarts its recovery from zero after thawing. Before, it resumed from its
pre-freeze value. Outside a tillage window `bmix` is reset to `init_bmix` every day, so nothing
changes there. The PR body calls this "correctly reflect the potential bio mixing for each
day". The `hru_carbvars` header `bmix` is renamed `cons_bmix`.

| Source | ± | Role |
|---|---|---|
| `src/mgt_biomix.f90` | +4 / −2 | Frozen layer's stored `bmix` zeroed |
| `src/cbn_zhang2.f90` | +2 / −0 | `org_con%resp`, `%till_eff` zeroed per layer (output-only) |
| `src/output_landscape_module.f90` | +1 / −1 | Header `bmix` → `cons_bmix` |

No reference-data changes.

> **Output impact:** `cswat=1` with tillage and soil freezing within the tillage-effect window
> (`till_eff_days`, 100 in `Ames_sub1`). Biological mixing recovers more slowly after a
> freeze. Not quantified in the PR. The `cbn_zhang2` change alters only the `till_eff` and
> `resp` columns of `hru_carbvars` for frozen or dry layers.

---

### [61.0.2.87-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.87-odav) — 2026-05-15

**[PR #132](https://github.com/CSU-OWSI/swatplus/pull/132)** — *Update pl_manure.f90 with many corrections*

**Executables** — [linux/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.87-odav/swatplus-61.0.2.87-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.87-odav/swatplus-61.0.2.87-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.87-odav/swatplus-61.0.2.87-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.87-odav/swatplus-61.0.2.87-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.87-odav/swatplus-61.0.2.87-odav-gnu-win_amd64-Rel.zip)

Three commits: the `pl_manure` corrections, removal of three diagnostic output files, and a
`carb_coefs.cbn` comment.

**`pl_manure.f90`** (`cswat=1` branch, reached by `manu` operations). It corrects the two unit
defects shipped in `.84`, and changes how litter mass is derived:

| Quantity | `.84`–`.86` | `.87` |
|---|---|---|
| structural C `str_c` | `frt_ly · org_c − meta_c` (kg², quadratic in the rate) | `org_c − meta_c` |
| L:N factor `c_n_fac` | `.175 · org_c / (fminn + forgn)` (grows with the rate) | `.175 · org_c / (fr_mass · (fminn + forgn))`, a true ratio |
| metabolic mass `meta_m` | `frt_ly · meta_fr` (dry-mass split) | `meta_c / 0.58` |
| structural mass `str_m` | `frt_ly − meta_m` | `str_c / 0.58` |
| metabolic N `meta_n` | `frt_ly · rtof · forgn · meta_fr` | `org_c · rtof · forgn · meta_fr` |

The first two rows are genuine fixes. The C fabrication from the quadratic `str_c` ends, and
`meta_fr` is no longer pinned at its 0.01 floor. The last row is a **new unit error**. `meta_n`
now multiplies kg *carbon* by `forgn`, a per-kg-*manure* fraction, which shrinks metabolic N by
the factor `fcbn`. Because `str%n` receives `fr_mass · forgn − meta_n`, N into
`meta`+`str` is still conserved; only the split moves toward structural. The `meta_n` line is
unchanged through `.106`. Still carried over from earlier releases: organic N is credited to
`man`, to `hs` (×(1−rtof)) and to `meta`+`str`. The mass change to `C/0.58` replaces the
manure's dry mass with a humus-style conversion, so litter `%m` no longer equals the mass
applied.

**Output files removed.** `hru_rsdc_stat`, `hru_soilc_stat` and `hru_soilcarb_mb_stat` (`.txt`
and `.csv`) are deleted from `output_landscape_init`, `output_landscape_module` (−219 lines of
header types) and `soil_nutcarb_write`. They were written only with `cbn_diagnostics 1`. This
is output removal; the deleted `soil_nutcarb_write` lines are `write` statements and their
header/units types.

| Source | ± | Role |
|---|---|---|
| `src/pl_manure.f90` | +26 / −31 | `str_c` and `c_n_fac` fixed; masses from C/0.58; `meta_n` unit error |
| `src/output_landscape_module.f90` | +0 / −219 | Header types of three removed files |
| `src/soil_nutcarb_write.f90` | +0 / −85 | Their `write` blocks |
| `src/output_landscape_init.f90` | +0 / −39 | Their `open` calls |

| Reference data | ± |
|---|---|
| `refdata/Ames_sub1/carb_coefs.cbn` | +2 / −3 |

The `carb_coefs.cbn` edit is a comment: it updates the `cbn_diagnostics 1` file list. Inert.

> **Output impact:** `cswat=1` decks with `manu` operations. Structural-litter C from manure
> drops from rate-squared to the applied C. The metabolic fraction becomes C:N dependent
> instead of pinned at 0.01. Litter masses and the metabolic/structural N split change. Not
> quantified in the PR, whose body says it "still may need some improvements". No fixture runs
> `manu` under `cswat=1`.

---

### [61.0.2.86-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.86-odav) — 2026-05-14

**[PR #130](https://github.com/CSU-OWSI/swatplus/pull/130)** — *Minor fixes.*

**Executables** — Not generated specifically for this pull request, but its changes are included in the release associated with [PR #131](https://github.com/CSU-OWSI/swatplus/pull/131).

**[PR #131](https://github.com/CSU-OWSI/swatplus/pull/131)** — *Changes to correct cbn_zhang2 and added the tracking of lignin and nonlignin and updated the code to output the same in appropriate output files.* — **body empty.**

**Executables** — [linux/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.86-odav/swatplus-61.0.2.86-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.86-odav/swatplus-61.0.2.86-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.86-odav/swatplus-61.0.2.86-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.86-odav/swatplus-61.0.2.86-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.86-odav/swatplus-61.0.2.86-odav-gnu-win_amd64-Rel.zip)

The 77-file count is misleading. **70 files arrive in `65e20a8`**, a "Merge branch 'main' into
main" committed directly on the CSU first-parent chain (not through a PR) just before PR #130.
It brings three swat-model PRs:

- [swat-model PR #194](https://github.com/swat-model/swatplus/pull/194) (CSV fixes). Every CSV
  `write` format changes from `G0.3` to `G0.6`; at `G0.3`, 123.678 printed as `124.`. The
  `basin_nb_mon.csv` value lines gain their missing commas. The file `channel_mon_sdmorph.csv`
  is renamed `channel_sdmorph_mon.csv`. `files_out.out` lists `hru_scf_day.csv` instead of
  `hru_plcarb_day.csv`. Output formatting only, but **every CSV a run writes changes its digits**.
- [swat-model PR #197](https://github.com/swat-model/swatplus/pull/197). In the decision-table
  `plant` action (`actions.f90`), the `num_actions ≤ const2` limit is removed, so a
  `lum.dtl` plant action now fires every time its conditions are met. This moves output for
  decks that relied on the limit.
- [swat-model PR #198](https://github.com/swat-model/swatplus/pull/198). Annual basin crop
  yields, and their average-annual accumulators, skip the first `nyskip` years
  (`time_control`). Output only.

**PR #130** (two commits) adds the missing `bmix` column to `hru_carbvars.csv` (it had been
added to the `.txt` only, at `.84`) and fixes `hru_cbn_lyr.csv` and `hru_seq_lyr` headers. In
`cbn_zhang2` it zeroes `org_tran%lmctp` at or below 1·10⁻⁶ "to prevent a gfortran runtime
error": metabolic-litter transformations below 1 µg/ha/day are dropped. That is numerically
negligible but not bit-neutral.

**PR #131: the substantive change, in `cbn_zhang2.f90` (`cswat=1`).** It adds a `nonlig` pool
to `soil1` and makes two real fixes, and in the same lines introduces a carbon-accounting
defect.

1. **Fix: non-lignin structural decomposition when N is not limiting.** In the branch where
   structural-litter N demand does not limit (`cpn1 ≤ 0`), the actual non-lignin flux was
   assigned to a misspelled `lslncat`. The `lslncta` used downstream kept 0, or a stale value
   from an earlier layer, since it is reset only once per HRU-day. Non-lignin structural C
   therefore did not decompose in that branch. It now does.
2. **Fix, half of it: `co2fstr` no longer overwritten.** The lignin share `.3·lslcta` was
   assigned and immediately overwritten by `a1co2·lslncta`. `co2fstr` is now the sum. That sum
   is then passed as the CO₂ argument to *both* structural-litter `nut_np_flow` calls
   (str→s1 and str→s2). This is the double use that `.102` (PR #156) lists as its defect 2.
3. **Defect: structural C rebuilt from the wrong pool.** The pool update becomes

   ```fortran
   soil1(j)%lig(k)%c    = max(1.e-10, soil1(j)%lig(k)%c - lslcta)
   soil1(j)%nonlig(k)%c = max(1.e-10, soil1(j)%lig(k)%c - lslncta)   ! reads lig, not nonlig
   soil1(j)%str(k)%c    = soil1(j)%nonlig(k)%c + soil1(j)%lig(k)%c
   soil1(j)%nonlig(k)%m = max(1.e-10, soil1(j)%lig(k)%m - lslncta / .42)   ! same
   ```

   Every layer-day with `stemp > 0` and soil water present resets `str%c` to
   `2·lig%c − lslncta`, whatever non-lignin C it held. That creates C where lignin is more than
   half of structural C: the initial pools set `lig = 0.8·str`, so about +60% on the first day.
   It destroys C where lignin is less than half, as in fresh residue and manure added at 17.5%
   lignin. Neither change goes through a CO₂ flux. **Corrected in `.93`** (the "CC error
   correction" lines, `nonlig%c − lslncta`). `nonlig` is initialized in `soil_nutcarb_init` as
   `str − lig`, but no input routine adds to it until `.95`.

The old `lig%n = lig%n − lslncta` (non-lignin C subtracted from a lignin-N field) is removed.
`pl_manure` and `pl_graze` still add non-lignin C to `lig%n` until `.95`.
`lig%n` is not read by any flux calculation, so the field only grows in output. The `hru_cpool`
and `hru_n_p_pool` files gain non-lignin C, N and P columns. `lig` is dropped from the N and P
totals, since it is a subset of `str`. The `.85` profile-row column defects are fixed.

| Source | ± | Role |
|---|---|---|
| `src/output_landscape_init.f90` | +192 / −192 | `G0.3` → `G0.6` (swat-model #194), one `files_out` name |
| `src/header_write.f90` | +72 / −72 | `G0.3` → `G0.6` |
| `src/soil_nutcarb_write.f90` | +46 / −32 | `nonlig` columns, N/P totals, profile-row fixes |
| `src/header_sd_channel.f90`, `header_const`, `header_hyd`, `header_pest`, `header_salt` | ±35, ±24, ±24, ±32, ±24 | `G0.3` → `G0.6` |
| `src/cbn_zhang2.f90` | +16 / −6 | `lslncat` fix, `co2fstr` sum, `nonlig` update (defect), `lmctp` floor |
| `src/basin_output.f90` and ~60 other `*_output.f90` / `header_*.f90` | ±4 to ±17 each | `G0.3` → `G0.6`; `basin_nb_mon.csv` commas |
| `src/output_landscape_module.f90` | +10 / −0 | `nonlig` header fields |
| `src/time_control.f90` | +8 / −6 | `nyskip` on basin crop yields (swat-model #198) |
| `src/soil_nutcarb_init.f90` | +6 / −0 | `nonlig` initialized as `str − lig` |
| `src/organic_mineral_mass_module.f90` | +4 / −1 | `nonlig` pool |
| `src/actions.f90` | +0 / −3 | dtbl `plant` action count limit removed (swat-model #197) |
| `src/soils_init.f90` | +2 / −0 | allocate `nonlig` |
| `src/soil_carbvar_write.f90` | +1 / −1 | `bmix` column in `hru_carbvars.csv` |

No reference-data changes.

> **Output impact:** **all `cswat=1` runs, large.** Structural litter C is rewritten every day
> as `2·lig%c − lslncta` from this release to `.92` inclusive. This is mass-balance-breaking and
> not quantified in the PR. Non-lignin structural decomposition now also occurs when N is not
> limiting. *Decision-table decks with `plant` actions* lose the action-count limit. *Every
> run:* CSV files print six significant digits instead of three.

---

### [61.0.2.85-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.85-odav) — 2026-05-11

**[PR #129](https://github.com/CSU-OWSI/swatplus/pull/129)** — *added comment to carb_coefs.cbn and changed code to output hru_n_p_pool_stat.txt/csv if cbn_diagnostics is set 0.* — **body empty.**

**Executables** — [linux/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.85-odav/swatplus-61.0.2.85-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.85-odav/swatplus-61.0.2.85-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.85-odav/swatplus-61.0.2.85-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.85-odav/swatplus-61.0.2.85-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.85-odav/swatplus-61.0.2.85-odav-gnu-win_amd64-Rel.zip)

**Output only.** `hru_n_p_pool_stat.txt/.csv` moves out of the `cbn_diagnostics` block in
`output_landscape_init` and `soil_nutcarb_write`, so it is written whenever `hru_cb` output is
on, whatever the flag. The `hru_endsim_soil_prop` open is reordered after `hru_begsim_soil_prop`.
The beginning-of-run `soil_nutcarb_write(" b")` call moves inside the `cswat == 1` test; its
`begsim` branch only writes. The diff relocates `open` and `write` blocks and changes no model
state.

The relocated profile-total row still carries two pre-existing column defects, both fixed in
`.86` (PR #131). In the `.txt` row the total-P column prints `tot_prof_n`. In the `.csv` row
`tot_prof_p` sits after `hp%p` instead of at the head of the P block, so every P column from
there on is shifted against the header.

Four of the six commits edit `doc/VS-Win.md` (Visual Studio and Python install steps).

| Source | ± |
|---|---|
| `src/soil_nutcarb_write.f90` | +52 / −51 |
| `src/output_landscape_init.f90` | +27 / −26 |

| Reference data | ± |
|---|---|
| `refdata/Ames_sub1/carb_coefs.cbn` | +1 / −1 |

The `carb_coefs.cbn` edit is a comment line documenting the new file list. Inert.

> **Output impact:** none on simulated values. `cswat=1` runs with `hru_cb` on and
> `cbn_diagnostics 0` now also get `hru_n_p_pool_stat`.

---

### [61.0.2.84-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.84-odav) — 2026-05-08

**[PR #125](https://github.com/CSU-OWSI/swatplus/pull/125)** — *Manure updates and added a cbn_diagnostics entyr in carb_coefs.cbn to limit carbon if it is not needed. Also includes a merge with swatplus main.* — **body empty.**

**Executables** — Not generated specifically for this pull request, but its changes are included in the release associated with [PR #128](https://github.com/CSU-OWSI/swatplus/pull/128).

**[PR #126](https://github.com/CSU-OWSI/swatplus/pull/126)** — *Fixed logical comparisotn to .eqv.* — **body empty.**

**Executables** — Not generated specifically for this pull request, but its changes are included in the release associated with [PR #128](https://github.com/CSU-OWSI/swatplus/pull/128).

**[PR #127](https://github.com/CSU-OWSI/swatplus/pull/127)** — *changed bio_mix to use moisture consolidation factor, added cbn_consolidation_factors carb_coefs.cbn file and removed man_to_c from carb_coefs.cbn file.* — body: "See commit messages".

**Executables** — Not generated specifically for this pull request, but its changes are included in the release associated with [PR #128](https://github.com/CSU-OWSI/swatplus/pull/128).

**[PR #128](https://github.com/CSU-OWSI/swatplus/pull/128)** — *fixed mgt_harvresidue.f90 subroutine. Added write statement mgt_sched for harvest residue, fixed spelling error in harv.ops in reference data and ..*

**Executables** — [linux/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.84-odav/swatplus-61.0.2.84-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.84-odav/swatplus-61.0.2.84-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.84-odav/swatplus-61.0.2.84-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.84-odav/swatplus-61.0.2.84-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.84-odav/swatplus-61.0.2.84-odav-gnu-win_amd64-Rel.zip)

The tag commit `4352ad4` does not merge a PR. It is the last of four CI commits pushed directly to
`main` after PR #128 (`.github/workflows/build.yml`: Intel matrix and compiler-path changes,
"Temp. remove of Windows/Intel build"). The windows/ifx asset disappears from this release
onward. These links therefore sit on PR #128, the last PR merged before the tag.

The net tag diff is **89 source files, +9,168 / −5,292**, and 9 `refdata/` files. Most of it is
not CSU work. PR #125 carries a sync with swat-model/swatplus `main` (nested merges `aa24c4be`,
2026-04-17, and `8e4fbda1`, 2026-04-30, into the contributor's `swatplus_fg_manure` branch). That
sync brings 17 swat-model commits from five swat-model PRs:
[swat-model PR #188](https://github.com/swat-model/swatplus/pull/188) (reservoir outflow
double subtraction),
[#190](https://github.com/swat-model/swatplus/pull/190) (`manu` manure operation),
[#191](https://github.com/swat-model/swatplus/pull/191) (C-FARM code removal),
[#192](https://github.com/swat-model/swatplus/pull/192) (gwflow re-merge and channel
temperature), and
[#193](https://github.com/swat-model/swatplus/pull/193) (aquifer withdrawal). The 27 `gwflow_*`
files alone account for **+7,502 / −4,579**. CENTURY is `cswat == 1` throughout.

#### Arriving from swat-model (via PR #125)

- **gwflow re-merge (#192), 27 files.** Six renames (`gwflow_canl` → `gwflow_canal`,
  `gwflow_gwsw` → `gwflow_channel_exch`, `gwflow_ppex` → `gwflow_pump_ext`, `gwflow_resv` →
  `gwflow_reservoir`, `gwflow_satx` → `gwflow_satexcess`, `gwflow_wetl` → `gwflow_wetland`).
  Two deletions (`gwflow_canl_out`, `gwflow_ppag`). New `gwflow_output` (+2,260),
  `gwflow_pump_allo` (+463), `gwflow_pond` (+424), `gwflow_canal_div`, `gwflow_lateral`,
  `gwflow_floodplain`, `gwflow_solute`, `gwflow_canal_ext`, `gwflow_heat` and
  `gwflow_phreatophyte`. Rewrites of `gwflow_read` (+1,553 / −1,343) and `gwflow_simulate`
  (+389 / −2,336). The release also adds six optional `print.prt` keys (`gwflow_wb`, `_flux`,
  `_heat`, `_solute`, `_obs`, `_pump`) to `basin_print_codes_read`. All of this executes only
  with `gwflow = 1`. `ch_rtmusk` now zeroes channel seepage when gwflow is on.
- **Channel temperature, for every deck with channels (#192).** `sd_channel_control3` used to
  set `5 + 0.75·tave`. It now calls the new `ch_temp.f90` (+453), a component-mixing model with
  lagged air temperatures, tributary mixing and shade (new optional input `shade_factor.shf`).
  The old equation remains only as a fallback for zero tributary flow. The per-component
  temperatures in `hru_hyds` and `aqu_1d_control` are commented out. The air-temperature lag
  array is fixed at 6 days (it was `w_temp%airlag_d`). Stream temperature output and any
  temperature-dependent in-stream process move.
- **Reservoir and wetland outflow (#188).** `res_hydro` no longer subtracts `ht2%flo` from
  storage in the `days` and `weir` release cases. `res_control` was already subtracting it, so
  those reservoirs lost the outflow twice. `wetland_control` now subtracts outflow after
  `res_hydro` for every release type. On a reading of `res_hydro`, wetland release types other
  than `days`/`weir` previously had no subtraction at all.
- **Manure operation (#190).** New `manure_db.frt` and `manure_om.frt` readers. `manu` now
  crosswalks to `manure_db` names. Two defects arrive with it and are still present at `.106`:
  - `pl_manure` indexes **`manure_om(ifrt)`** with the `manure_db` row number. The proper
    pointer, `manure_db(it)%iorg_min`, is computed by `manure_db_read` but never used, so the
    two files must be row-aligned. The shipped decks are.
  - In `mgt_sched`'s ordinary `fert` case, `call salt_fert` and `call cs_fert` are
    **commented out**, so salt and constituent runs stop receiving fertilizer salt and
    constituent inputs from `fert` operations.
- **C-FARM removal (#191) hits live CENTURY code in `pl_graze`.** swat-model's PR removes
  "`cswat == 1` (C-FARM)" branches. In this repository `cswat == 1` has been CENTURY since `.79`.
  Most of the removed blocks were already comments (`hru_control`, `mgt_newtillmix_wet`). The
  `pl_graze` block was live. Under CENTURY, grazing manure had added its mineral NO₃, NH₄ and
  labile P **twice** (once in that block, once in the Zhang block below it), and had also
  credited organic N/P/C to the `man` pool. Removing it halves the mineral N and P from
  grazing manure, which corrects the double count, and stops the `man` pool additions. The
  effect is a fix, though not one either PR describes.
- **Aquifer withdrawal (#193).** In `wallo_withdraw`, available aquifer water becomes
  `10 · area_ha · stor` instead of `(wdraw_lim − dep_wt) · spyld · 10⁴ · area_ha`.

#### CSU changes

**PR #125: manure and `cbn_diagnostics`.**

- **`pl_manure` is rewritten against `manure_om`** (`fcbn`, `frac_water`). The liquid fraction
  `frt_kg/(1 − frac_water) − frt_kg` is added as soil water (`·0.0001` mm per kg/ha) to layers
  1–2. `man` pool C becomes `fcbn · mass` instead of `10 · forgn · mass`. `rtof` is read from
  `carb_coefs.cbn` instead of being the parameter `0.5`. Two unit defects ship, both fixed in
  `.87` (PR #132):

  ```fortran
  org_c   = frt_ly * manure_om(ifrt)%fcbn                 ! kg C/ha
  c_n_fac = .175 * org_c / (fminn + forgn + 1.e-5)        ! kg C / fraction: grows with the rate
  str_c   = frt_ly * org_c - meta_c                       ! kg × kg C: squares the application
  ```

  `str_c` is quadratic in the application rate. At 5 t/ha on the surface with `fcbn = 0.2`,
  that is about 5,000 × 1,000 = 5·10⁶ kg C/ha into structural litter, against ~1,000 kg/ha
  applied. `c_n_fac` scales with the rate, so `meta_fr` clamps to its 0.01 floor at any
  realistic application. Carried over unchanged: organic N is credited to `man` (×1), to `hs`
  (×(1−rtof)) and to `meta`+`str` (×1), and non-lignin structural C is still added to
  `lig%n` (fixed in `.95`). Both affect only `cswat=1` decks that run `manu` operations.
- **`pl_fert`, organic fertilizer under `cswat=1`.** Applied organic C changes from
  `man_to_c · mass` (0.42) to `10 · forgn · mass` (an assumed C:N of 10). For typical
  `fertilizer.frt` manure rows (`forgn` ≈ 0.01–0.04) that is 1–4× less carbon. `man_to_c` is
  removed from the reader in PR #127. A deck that still has the row gets a warning and the
  row is ignored.
- **`cbn_diagnostics`** (new `carb_coefs.cbn` key, integer 0/1, default 0). It gates the
  `hru_*_stat` and `hru_begsim/endsim_soil_prop` files behind the flag. Output only, but **a
  silent output change for existing decks**: with no key present, those files are no longer
  written. The merge state of #125 compared logicals with `==`, which gfortran rejects. PR #126
  changes the three comparisons to `.eqv.`.
- Output-neutral, verified from the diff: `header_snutc` call commented out in `proc_open`;
  `integer :: ipl = 0.` → `0` in `cbn_rsd_transfer`; an unused `fcgd` declaration and comments
  in `cbn_surfrsd_decomp`; comment edits in `basin_module`, `soil_module` and `cbn_zhang2`; the
  `hru_org_allo_vars` header column order. One comment in `time_control` is now wrong: it says
  "when cswat == 0, biomixing occurs every day", above the `cswat == 0` year-end biomix call.

**PR #127: consolidation factors replace the ramp.**

- **New `carb_coefs.cbn` key** `cbn_consolidation_factors bio_consf till_consf` (module
  defaults 0.15 / 0.10). The reader's `var_name` grows from 24 to 30 characters to fit it.
- **`mgt_tillfactor`.** The `.82` hard-coded `0.02` decay becomes `till_consf · min(st/fc,1)`,
  which is **5× faster** at the default. It now applies only while `tillage_days > 0`, and
  `tillagef_tillmix` snaps to 0 below 0.01. The `.82` scaling of `tillagef_biomix` on tillage
  is replaced by scaling `tillagef_tillmix` by a variable renamed `frac_mixed`. Two problems
  follow:
  1. **Inverted in the boundary layer.** The formula kept the old meaning:
     `frac_mixed = 1 − (dtil − d(l−1))/thick` is the fraction *not* tilled. A partly tilled
     layer's tillage factor is therefore scaled by its untilled share. It is also already
     depth-weighted through `emix`. Still present at `.106`.
  2. Below the tillage depth `frac_mixed = 0`, so **a shallow tillage zeroes the residual
     `tillagef_tillmix` of every deeper layer** left by an earlier, deeper tillage.
- **`mgt_biomix`.** The 30-day linear ramp from `.83` is replaced by a per-layer
  `soil%ly(l)%bmix` that drops to 0 on the tillage day. It then recovers by
  `bio_consf · min(st/fc,1) · init_bmix` per day, capped at `init_bmix`: about 7 days at field
  capacity instead of 30. `init_bmix`, set in `soil_nutcarb_init`, already prorates the
  boundary layer by `(bmix_depth − d(l−1))/thick`. The depth-weighted average in `mgt_biomix`
  then weights that layer by `(dtil − d(l−1))` again, so the boundary layer's contribution is
  scaled by its fraction squared. This appears to be a double count. The `.83` stale-`stemp`
  defect is untouched.

**PR #128: residue harvest.** `mgt_harvresidue` used to remove the fraction `eff` (= `op3`)
of every plant's surface residue. It now removes `eff · harv_idx` (`harv.ops` `hi_ovr`) of
each plant's residue, limited so that `bm_min` remains. The harvested-stover carbon is now the
removed C rather than a back-calculation. Three defects ship, all fixed in `.105` (PR #159):

```fortran
if ((rsd%m - rsd_removed%m) < bm_min) then
  reduction_frac = (rsd%m - bm_min) / rsd%m      ! /0 when rsd%m = 0; < 0 when rsd%m < bm_min
  rsd_removed    = reduction_frac * rsd           ! negative removal creates residue
endif
...
hrc_d(j)%harv_stov_c = rsd_removed%c              ! overwritten per plant: reports the last one
```

The loop still runs over the whole community, with no plant index. PR #128 also adds a
`HARVEST` line to `mgt_out.txt` for residue harvests on non-living plants, and
`if (allocated(…))` guards around `wtp_om_out`, `wuse_om_out` and `res_ob` in `time_control`
and `command`. The guards stop gfortran runtime errors when water allocation is not used. **They end the
day-1 segfault that every deck without water-allocation inputs had hit since `.74`** (see `.74`).

**Not exercised by `Ames_sub1`.** All 327 of the fixture's `harv` operations name the harvest
operation `residue`, and there is no `residue` row in `harv.ops`. `read_mgtops` therefore leaves
`op1 = 0`, `harvop_db(0)%typ` is blank, and `mgt_harvresidue` is never called. The `harv.ops`
spelling fix (`stover_los` → `stover_low`, with a reformat and alphabetical reorder) is read but
changes nothing for this deck.

| Source (largest) | ± | Origin |
|---|---|---|
| `src/gwflow_output.f90` | +2,260 / −0 | swat-model #192 |
| `src/gwflow_read.f90` | +1,553 / −1,343 | swat-model #192 |
| `src/gwflow_simulate.f90` | +389 / −2,336 | swat-model #192 |
| `src/gwflow_pump_allo.f90` | +463 / −0 | swat-model #192 |
| `src/ch_temp.f90` | +453 / −0 | swat-model #192 |
| `src/gwflow_pond.f90` | +424 / −0 | swat-model #192 |
| `src/gwflow_module.f90` | +358 / −151 | swat-model #192 |
| `src/soil_nutcarb_write.f90` | +191 / −187 | PR #125 (`cbn_diagnostics`) |
| `src/output_landscape_init.f90` | +118 / −116 | PR #125 (`cbn_diagnostics`) |
| `src/pl_manure.f90` | +108 / −100 | swat-model #190, PR #125 |
| `src/manure_db_read.f90`, `src/manure_orgmin_read.f90` | +136 / −0 | swat-model #190 |
| `src/cal_parm_select.f90` | +65 / −39 | swat-model #192 |
| `src/mgt_harvresidue.f90` | +34 / −6 | PR #128 |
| `src/mgt_biomix.f90` | +25 / −12 | PR #127 |
| `src/mgt_tillfactor.f90` | +22 / −18 | PR #127 |
| `src/pl_fert.f90` | +19 / −19 | PR #125 |
| `src/pl_graze.f90` | +0 / −14 | swat-model #191 |
| `src/res_hydro.f90`, `res_control.f90`, `wetland_control.f90` | +12 / −7 | swat-model #188, #192 |
| `src/wallo_withdraw.f90` | +4 / −6 | swat-model #193, #192 |
| 67 further files | | |

| Reference data | ± |
|---|---|
| `refdata/Ames_sub1/manure_db.frt`, `manure_om.frt` | **added** (+114, +114) |
| `refdata/Ames_sub1/carb_coefs.cbn` | +16 / −3 |
| `refdata/Ames_sub1/harv.ops` | +18 / −18 |
| `refdata/Osu_1hru/mgt_out.txt` | **added** (+857), a model *output* file, deleted again in `.97` |
| `refdata/Osu_1hru/management.sch`, `manure_db.frt`, `manure_om.frt`, `print.prt` | +12 / −4 |

`Ames_sub1/carb_coefs.cbn` changes inputs. `org_frac` slow/passive swap from 0.54 / 0.44 to
0.44 / 0.54, which changes the initial humus pools. `till_eff_days` goes 30 → 100.
`cbn_diagnostics 0` is added (output selection). `man_to_c` gives way to
`cbn_consolidation_factors .15 .10`, equal to the module defaults. The manure files are read
but unused, since the deck has no `manu` operation. The `Osu_1hru` edits come from swat-model
#190 ("Osu inputs modified to test manu") and add a `manu` operation. `Osu_1hru` is not a
working regression deck.

> **Output impact.** *All decks with channels:* stream temperature now comes from `ch_temp`.
> *Reservoirs with `days`/`weir` release:* the double outflow subtraction is removed (swat-model
> #188 describes ~50% of inflow lost at steady state). *Wetlands:* outflow is now subtracted
> from storage for every release type. *`gwflow = 1` decks:* new gwflow throughout. *Salt and
> constituent runs:* fertilizer salt and constituent inputs from `fert` operations stop.
> *`cswat=1`:* tillage and biomix decomposition multipliers change (#127). CENTURY grazing
> manure mineral N/P is halved (double count removed). Organic fertilizer C changes (#125).
> `manu` operations put a rate-squared amount of C into structural litter until `.87`.
> *`Ames_sub1` fixture:* initial pools move with the `org_frac` swap. Not quantified in any
> PR. The fixture has no channels, reservoirs or manure operations, and its harvest
> operations are no-ops, so most of this release cannot be seen from it.

---

### [61.0.2.83-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.83-odav) — 2026-04-30

**[PR #124](https://github.com/CSU-OWSI/swatplus/pull/124)** — *Limited biomix linear increase to 30 days.*

**Executables** — [linux/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.83-odav/swatplus-61.0.2.83-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.83-odav/swatplus-61.0.2.83-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.83-odav/swatplus-61.0.2.83-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.83-odav/swatplus-61.0.2.83-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.83-odav/swatplus-61.0.2.83-odav-gnu-win_amd64-Rel.zip) · [windows/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.83-odav/swatplus-61.0.2.83-odav-ifx-win_amd64-Rel.zip)

Two commits: the biomix change, and removal of commented-out legacy C-FARM code. CENTURY is
`cswat == 1` here.

**What the code does** (`mgt_biomix.f90`, `cswat=1` only, called daily from `hru_control`):

1. **The post-tillage biomix ramp is decoupled from `till_eff_days`.** After a tillage, the
   biological mixing efficiency recovers linearly with days since tillage. The divisor changes
   from `till_eff_days` to a hard-coded `30.0`, and the scaling applies only while
   `tillage_days/30 < 1`. With `till_eff_days = 30`, as in the fixture at this release, the
   result is identical, because `hru_control` turns `tillage_switch` off at day 30. With any
   other `till_eff_days` the ramp now completes at 30 days regardless. The title describes
   this correctly.
2. **New temperature option for biomix.** With `cbn_factor_approaches` `tmpf = 3`, the
   per-layer mixing efficiency is scaled by `0.9·T/(T + exp(9.93 − 0.312·T)) + 0.1`, the
   surface-residue curve already used in `cbn_surfrsd_decomp`, instead of `fcgd(T)`. `tmpf = 1`
   and `2` keep `fcgd`.

**A latent defect ships with item 2, and it affects the default `tmpf = 2` as well.** The local
`stemp` is assigned only in the `d ≤ dtil` branch. The boundary-layer branch
(`d > dtil .and. d(l−1) < dtil`) now evaluates `fcgd(stemp)` with the value left by the layer
above it, where `.82` used `fcgd(soil%phys(l)%tmp)`. The boundary layer's contribution to the
depth-weighted `avg_emix` therefore uses the wrong layer's temperature. It is still present
at `.106`.

**Output-neutral parts, verified from the diff.** `pl_burnop.f90` and `pl_fert.f90` only lose
commented-out C-FARM blocks, and the `pl_burnop` lines are re-indented without change.
`soil_carbvar_write` and `output_landscape_module` add `tillagef_biomix` and
`tillagef_tillmix` columns to `hru_carbvars.txt/.csv`, with matching header fields. Both are
output only.

| Source | ± | Role |
|---|---|---|
| `src/mgt_biomix.f90` | +20 / −3 | 30-day ramp; `tmpf = 3` temperature option; stale `stemp` in boundary layer |
| `src/pl_burnop.f90` | +5 / −13 | Commented C-FARM block removed (output-neutral) |
| `src/pl_fert.f90` | +0 / −7 | Commented C-FARM block removed (output-neutral) |
| `src/soil_carbvar_write.f90` | +6 / −6 | Two columns added to `hru_carbvars` |
| `src/output_landscape_module.f90` | +3 / −1 | Matching header fields |

No reference-data changes.

> **Output impact:** `cswat=1` runs with biological mixing (`bmix_eff > 0`). Boundary-layer
> biomix uses the temperature of the layer above, for every `tmpf` setting. Decks with
> `till_eff_days ≠ 30` see a different post-tillage ramp. Not quantified in the PR. The
> `hru_carbvars` column layout changes.

---

### [61.0.2.82-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.82-odav) — 2026-04-29

**[PR #123](https://github.com/CSU-OWSI/swatplus/pull/123)** — *Adjusted the tillage factor computation in mgt_tillfactor to decrease the tillage factor each day based on the moisture content of the soil.*

**Executables** — [linux/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.82-odav/swatplus-61.0.2.82-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.82-odav/swatplus-61.0.2.82-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.82-odav/swatplus-61.0.2.82-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.82-odav/swatplus-61.0.2.82-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.82-odav/swatplus-61.0.2.82-odav-gnu-win_amd64-Rel.zip) · [windows/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.82-odav/swatplus-61.0.2.82-odav-ifx-win_amd64-Rel.zip)

One commit. Numbering note: at this release CENTURY is `bsn_cc%cswat == 1` (the renumbering
of PR #120 at `.79`), and every `cswat` below is in that numbering.

**Context.** Under `cswat=1` with `idc_till = 3` (the `basin_module` default, and the value in
`Ames_sub1/codes.bsn`), `cbn_zhang2` multiplies decomposition by
`till_eff = 1 + soil%ly(k)%tillagef`. `tillagef` is the sum of two per-layer terms kept by
`mgt_tillfactor`: `tillagef_tillmix`, accumulated by tillage events, and `tillagef_biomix`,
recomputed every day by `mgt_biomix`. Before this release `tillagef_tillmix` held its value
until `hru_control` zeroed it `till_eff_days` (30 in the fixture) after the last tillage.

**What the code does now** (`mgt_tillfactor.f90`):

1. **Daily moisture consolidation.** On every call, for each layer above 0 °C,
   `tillagef_tillmix` is multiplied by `(1 − consf)`, with
   `consf = 0.02 · min(st/fc, 1)` hard-coded. `mgt_biomix` calls the routine every day the
   top layer is unfrozen, so the tillage factor now decays by up to 2%/day instead of holding
   flat until the 30-day reset (which is kept).
2. **Biomix is no longer zeroed by tillage.** The loop in `mgt_newtillmix_cswat1` that set
   `tillagef_biomix = 0` in every layer at each tillage event is removed. Instead, on a tillage
   event `tillagef_biomix` is scaled by `frac_not_mixed`: zero inside the tilled depth,
   untouched below it, proportional in the boundary layer.
3. **Layers below the mixing depth are no longer zeroed or skipped.** The old `else` branch set
   `soil%ly(l)%tillagef = 0` for every layer below `dtil`, and the `if (emix > 1.e-6)` guard
   skipped them. Both are gone. Below-depth layers now pass through the empirical inverse
   `xx = f⁻¹(tillagef_tillmix/zz)` and back, which is only approximately the identity, and
   which returns 0 whenever `yy ≤ 0.01`. A previous deeper tillage is therefore mostly kept on a
   shallower one, but small residual values are dropped.
4. **Tillage on a frozen layer is now a no-op.** The old `else` covered both
   `tmp > 0` and a tillage event on a frozen layer; the new `else if (tmp > 0.)` does not, so a
   tillage operation on a layer at or below 0 °C no longer increments `tillagef_tillmix`. This
   is not mentioned in the PR.

The `mgt_tillfactor` signature change is whitespace only.

| Source | ± | Role |
|---|---|---|
| `src/mgt_tillfactor.f90` | +47 / −35 | Daily consolidation decay; biomix scaled instead of zeroed; below-depth and frozen-layer handling changed |
| `src/mgt_newtillmix_cswat1.f90` | +0 / −4 | Per-event `tillagef_biomix = 0` loop removed |

| Reference data | ± |
|---|---|
| `refdata/Ames_sub1/carb_coefs.cbn` | +2 / −2 |

The `carb_coefs.cbn` edit is comment-only: the `tmpf` option list gains `3 - tmpf3` (already
implemented in `cbn_zhang2` at `.81`), and a trailing `# …original factor approaches` comment
is appended to the `cbn_factor_approaches 2 1` row. `carbon_coef_read` reads that row
list-directed into `var_name, tmpf, watf`, so the trailing text is never parsed. The values do
not change.

> **Output impact:** all `cswat=1` runs with `idc_till = 3` (the default). The tillage
> decomposition multiplier now decays daily after each tillage instead of holding for
> `till_eff_days`, and the biomix and below-depth behaviors change as listed. Not quantified
> in the PR. The hard-coded `0.02` becomes the `till_consf` input at `.84` (PR #127).

---

### [61.0.2.81-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.81-odav) — 2026-04-29

**[PR #122](https://github.com/CSU-OWSI/swatplus/pull/122)** — *Linear biomixing increase* — body: "Updated the code implement a linear biomix increase after a tillage event instead of stopping biomixing altogether. This required computing a tillagef_biomix and tillagef_tillmix seperately then each day adding them together to get the tillagef for the day."

**Executables** — [linux/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.81-odav/swatplus-61.0.2.81-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.81-odav/swatplus-61.0.2.81-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.81-odav/swatplus-61.0.2.81-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.81-odav/swatplus-61.0.2.81-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.81-odav/swatplus-61.0.2.81-odav-gnu-win_amd64-Rel.zip) · [windows/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.81-odav/swatplus-61.0.2.81-odav-ifx-win_amd64-Rel.zip)

Seven commits, all `cswat = 1` (CSU CENTURY). The body describes the first of three changes;
the other two are not mentioned and one of them has wider effect.

**1. Biomixing ramps back in after tillage.** `hru_control` now calls `mgt_biomix` every day,
not only after the tillage window closes, and `mgt_biomix` scales the efficiency by
`tillage_days / till_eff_days` while the window is open (zero on the tillage day, full at
day 30). `mgt_tillfactor` keeps two components per layer — `tillagef_tillmix`, accumulated by
tillage, and `tillagef_biomix`, recomputed from zero on each biomixing day — and sets
`tillagef` (the value `cbn_zhang2` reads) to their sum. `mgt_newtillmix_cswat1` zeroes the
biomix part on a tillage event; `hru_control` zeroes the tillage part when the window closes.

**Probable defect, by reading the code (not run).** `mgt_tillfactor` still zeroes the
*combined* `tillagef` in every layer wholly below the mixing depth it is given:

```fortran
else
    emix = 0.
    soil(jj)%ly(l)%tillagef = 0.
end if
```

Biomixing now runs from the day after a tillage, with `dtil` = the biomixing depth (50 mm in
`Ames_sub1`). So on day 1 of the window every layer below 50 mm loses its tillage factor in
`cbn_zhang2`, although its `tillagef_tillmix` is still set. A 225 mm chisel pass therefore
stimulates decomposition below 50 mm for one day instead of `till_eff_days`. Before this
release biomixing was suppressed during the window, so the factor survived it.

**2. `carb_coefs.cbn` temperature parameters take effect for the first time.**
`cbn_zhang2` no longer begins each layer with `org_con = org_con_zero`; it zeroes only the
per-layer working fields (`sut`, `cdg`, `cs`, `ox`, `x1`, `no3`, `nh4`). The old whole-type
assignment had been resetting `tn`, `top` and `tx` to their declared defaults (−5, 30, 50)
every layer, so values read from `carb_coefs.cbn` never reached `fcgd` (see `.76`). From
this release they do. For `Ames_sub1`, whose file sets `tn −0.5`, the lower bound of the
temperature function moves from −5 °C to −0.5 °C, which lowers `cdg` at every temperature
except the 30 °C optimum — most strongly near freezing (≈0.08 → ≈0.005 at 0 °C; 0.45 → 0.39
at 10 °C). `top` and `tx` happen to equal the defaults. `mgt_biomix` uses `fcgd` too.

**3. Selectable temperature and water factors.** New `carb_coefs.cbn` key
`cbn_factor_approaches tmpf watf`, defaults `2 1`, which reproduce the previous behaviour
(`fcgd`; the existing `sut`). `tmpf = 1` is a CENTURY-style curve linear-declining above
35 °C to zero at 60 °C; `tmpf = 3` is the EPIC-style curve used in the surface-residue
routine; `watf = 2` is a water-filled-pore-space form with an aeration term. The file
comment lists only `tmpf` 1–2. Discrete `if` blocks are used, so an unlisted value leaves
`cdg` or `sut` at the zero it was just reset to: no decomposition in that layer, and no
error.

| Source | ± | Role |
|---|---|---|
| `src/cbn_zhang2.f90` | +61 / −15 | `org_con` reset narrowed; `tmpf`/`watf` options |
| `src/mgt_tillfactor.f90` | +12 / −6 | Separate tillage and biomix components |
| `src/mgt_biomix.f90` | +12 / −9 | Efficiency ramp during the window |
| `src/hru_control.f90` | +5 / −3 | Biomix daily; zero tillage part at window end |
| `src/mgt_newtillmix_cswat1.f90` | +5 / −0 | Zero biomix part on tillage |
| `src/carbon_coef_read.f90` | +3 / −0 | Reads `cbn_factor_approaches` |
| `src/carbon_module.f90` | +2 / −1 | `tmpf`, `watf`; `org_con_zero` removed |
| `src/soil_module.f90` | +2 / −0 | `tillagef_biomix`, `tillagef_tillmix` |

| Reference data | ± |
|---|---|
| `refdata/Ames_sub1/carb_coefs.cbn` | +22 / −26 |

`Ames_sub1`'s `carb_coefs.cbn` changes four things that are read: `cbn_factor_approaches
2 1` (equal to the defaults — inert); `zz_emix_coefs` exponent −5.5 → −3.5 (larger tillage
`zz` for any clay content); and **all four `soil_test` rows and `nmbr_soil_test_layers 4`
are deleted**. Those rows fed `soils_test_adjust`, which overwrote bulk density, carbon and
texture for `soil_01-h1` (HRU 1) and `soil_03-h3` (HRU 3); from this release those HRUs run
on their `soils.sol` values. The header line is changed back to "cswat == 2 or cswat == 3",
which is wrong for this release's numbering (CENTURY is `1`); it is not parsed.
`jupyter_notebooks/carbon.ipynb` also changes (+2 / −2).

> **Output impact:** all `cswat = 1` runs: biomixing during tillage windows, and — probably
> unintended — tillage stimulation below the biomixing depth cut to one day. Every
> `cswat = 1` deck whose `carb_coefs.cbn` sets `tn`, `top` or `tx` away from −5 / 30 / 50 now
> gets those values. `Ames_sub1` moves on all of these plus its `tn`, its `zz_emix_coefs`, and
> the removal of the soil tests on HRUs 1 and 3. Not quantified in the PR.

---

### [61.0.2.80-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.80-odav) — 2026-04-27

**[PR #121](https://github.com/CSU-OWSI/swatplus/pull/121)** — *Changes to cbn_rsd_decomp to further correct the build up of total_n and total_p as summed from the carbon pools.* — **body empty.**

**Executables** — [linux/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.80-odav/swatplus-61.0.2.80-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.80-odav/swatplus-61.0.2.80-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.80-odav/swatplus-61.0.2.80-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.80-odav/swatplus-61.0.2.80-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.80-odav/swatplus-61.0.2.80-odav-gnu-win_amd64-Rel.zip) · [windows/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.80-odav/swatplus-61.0.2.80-odav-ifx-win_amd64-Rel.zip)

**The title names the wrong file.** `cbn_rsd_decomp` is not touched — and since `.79` it is
not called from anywhere. The change is in `cbn_surfrsd_decomp`, the live `cswat = 1`
surface-residue routine, and it is the surface counterpart of the `.79` fix to
`cbn_rsd_transfer`: the C:N-ratio heuristic

```fortran
rsd_meta%n = decomp%n - soil1(j)%str(1)%c / (15. * soil1(j)%meta(1)%c)
```

(and its P twin) is commented out, and the decomposed surface residue is split as a whole
`organic_mass` — `meta(1) += meta_frac_abg · decomp`, likewise `str(1)` and `lig(1)` — so
mass, C, N and P all follow the same fractions. Previously N and P were split by a
dimensionally inconsistent expression that drove metabolic N and P negative, and structural
N and P correspondingly high, whenever layer-1 metabolic C was small.

Two numerical guards, both of which can change results only where they bind:

- **`utils.f90` `exp_w`** — arguments above 80 now return `exp(80)` (≈5.5 × 10³⁴) with a
  warning instead of `exp(y)`. Single-precision `exp` overflows above ≈88.7, so for
  80 < y ≤ 88.7 a finite value is now clamped, and above 88.7 an overflow trap becomes a
  clamped value. `exp_w` is used model-wide, not only in carbon code.
- **`mgt_tillfactor`** — `xx2 = exp_w(0.64 + 0.64·yy¹⁰)` is capped at 10, which binds only for
  `yy` above ≈1.1, i.e. when a layer's existing `tillagef` exceeds its current `zz`.

`hru_control`'s `external` list drops `mgt_newtillmix_3` and `cbn_surfrsd_decomp_3` and
names `mgt_newtillmix_cswat3`, a routine that does not exist — harmless, as nothing calls it.

| Source | ± | Role |
|---|---|---|
| `src/cbn_surfrsd_decomp.f90` | +20 / −16 | Proportional split of decomposed surface residue |
| `src/utils.f90` | +19 / −1 | `exp_w` upper clamp at 80 |
| `src/hru_control.f90` | +1 / −1 | `external` list |
| `src/mgt_tillfactor.f90` | +1 / −0 | `xx2 ≤ 10` |

No reference-data changes.

> **Output impact:** all `cswat = 1` runs, including `Ames_sub1`: layer-1 litter N and P
> from surface-residue decomposition are now partitioned like C. `exp_w` clamp: any run, only
> where an argument exceeds 80. Not quantified in the PR.

---

### [61.0.2.79-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.79-odav) — 2026-04-24

**The carbon-code renumbering release.** 49 commits across two PRs. 20 of them are Codespaces
and Jupyter-notebook work (`.devcontainer/`, `.vscode/`, `.gitignore`, a 2,177-line
`jupyter_notebooks/carbon.ipynb`) that touches no `src/` or `refdata/` file. The rest is a
`swat-model/swatplus` sync, a CENTURY initialization change, and PR #120, which renumbers
`codes.bsn carbon`.

> **`codes.bsn carbon` before and after this release — verified against the code at both tags.**
>
> | `carbon` | `.78` (and earlier) | `.79` – `.105` |
> |---|---|---|
> | 0 | Static carbon (`rsd_decomp`, `nut_nminrl`, `nut_orgn`) | unchanged |
> | 1 | C-FARM stub: `nut_orgnc` runoff, manure to `soil1%man`; **no** residue decomposition and **no** pool initialization | **CSU CENTURY** — what `.78` ran as 3 |
> | 2 | Original CENTURY port: `cbn_surfrsd_decomp` + `cbn_rsd_decomp` + `mgt_newtillmix` daily biomix + `cbn_zhang2` (unrunnable at `.77`/`.78`, see `.77`) | **nothing** |
> | 3 | CSU CENTURY: `mgt_biomix` + `cbn_surfrsd_decomp_3` + `cbn_rsd_transfer` + `cbn_zhang2` | **nothing** |
>
> **What a deck must change:** a deck that ran CSU CENTURY with `carbon = 3` must set
> `carbon = 1`. A deck on the original port (`carbon = 2`) has no equivalent any more — the
> closest is `1`, which is different physics (biomixing, residue transfer and partition
> fractions all differ). A deck with `carbon = 1` that meant C-FARM now gets CENTURY.
> **Nothing validates the value:** `basin_read_cc` reads it unchecked, and with `carbon = 2`
> or `3` every `cswat` branch is skipped — no residue decomposition, no N/P mineralization
> from organic pools, no organic-pool initialization in `soil_nutcarb_init`, no organic N in
> runoff (`nut_orgn` is the `cswat = 0` branch), no annual or daily biomixing, no carbon
> output files — and the run completes normally. `carb_coefs.cbn` is now read only when
> `carbon = 1`. The type documentation in `basin_module.f90` still reads "1 = C-FARM,
> 2 = Century" until `.101`, and the `idc_till` comments still say "if cswat = 2". `.106`
> renumbers again (CENTURY = 2).

**[PR #119](https://github.com/CSU-OWSI/swatplus/pull/119)** — *Changes to add jupyter notebooks and get it working in codespaces, Fixed carbon initialization, Added initialization fractions to carb_coef.cbn.* — body: syncing with swatplus main; Jupyter notebooks and Codespaces Docker setup; "Fixed carbon initialization in soil_nutcarrb.init"; "Added initialization fractions to carb_coef.cbn".

**Executables** — Not generated specifically for this pull request, but its changes are included in the release associated with [PR #120](https://github.com/CSU-OWSI/swatplus/pull/120).

*swat-model sync* — swat-model PRs [#183](https://github.com/swat-model/swatplus/pull/183),
[#186](https://github.com/swat-model/swatplus/pull/186) and
[#189](https://github.com/swat-model/swatplus/pull/189):

- **#189 — new USLE C factor, every deck.** `ero_cfactor` hard-codes `bsn_cc%cfac = 1`
  (already true at `.78`, so `codes.bsn c_fact` has no effect), and the live branch is
  replaced. Old: `C = rsd_covfact · exp(−usle_c · Σ above-ground t/ha)`, with `usle_c` from
  `plants.plt` (and from whichever plant the loop visited last). New, after APEX:

  ```fortran
  ab_gr_t     = pl_mass(j)%ab_gr_com%m / 1000.
  grcov_frac  = ab_gr_t / (ab_gr_t + exp_w(1.175 - 1.748 * ab_gr_t))
  bio_covfact = 1. - grcov_frac * exp_w(-.328 * pcom(j)%cht_mx)
  c = Max(1.e-10, rsd_covfact * bio_covfact)
  ```

  `plants.plt usle_c` is no longer used. Sediment and sediment-bound nutrients move for
  essentially every deck. The erosion output loses `rsd_pctcov`, `rsd_cfac`, `can_lai3`,
  `canhgt`, `can_cfac` and gains `grcov_frac`, `rsd_covfact`, `bio_covfact` — a column-layout
  change for anything parsing it. The same PR changes `ch_pesticide_module`'s `//` operator
  (`chpest_ave`) from returning its operand unchanged to multiplying every field by `const`;
  `cha_pesticide_output` and `basin_ch_pest_output` apply it with `const` = days in the month,
  days in the year and years printed, so monthly, yearly and average-annual channel-pesticide
  **outputs** are now multiplied by those factors. Whether that is the intended averaging is
  not stated in the PR; it does not touch simulated state.
- **#186 — `pl_rootfr`.** `rtfr` is now reset to 0 for every layer on entry; the
  zero-root-depth branch writes `rtfr(1) = 1` instead of `rtfr(ly)` with `ly` left over from
  the previous call (possibly beyond the HRU's layer count). Before, layers below the current
  root depth kept fractions from an earlier call and survived the final normalization, so
  fractions could sum to more than 1 when roots were placed at kill or harvest.
- **#183** — `climate_control` and `cli_initwgn` guard the P/PET ratios against a zero PET
  sum. Changes nothing where a run previously completed; where PET was zero it previously
  trapped.
- Unit-comment corrections in `output_landscape_module`.

*CSU initialization* — `soil_nutcarb_init` (still `cswat = 2 or 3` within #119; `1` after
#120). The humus pools now take `frac_seq` (0.95) of layer carbon, split by
`frac_hum_microb/slow/passive` (0.02 / 0.54 / 0.44, readable from a new `org_frac` row in
`carb_coefs.cbn`), and the litter pools take the remaining 5 %: metabolic 0.85 × 0.05,
structural 0.15 × 0.05, lignin 0.8 × structural. Initial `tot` again equals the layer's
`soils.sol` carbon — compared with `.77`/`.78`, humus pools are 5 % smaller and litter
starts at 5 % instead of 0. The 0.05 is hard-coded (`frac_not_seq = 1.0 − .95`) rather than
derived from the `frac_seq` just read, so a deck that changes `frac_seq` stops summing to 1;
`.90` (PR #135) removes the hard-coding.

| Source | ± | Origin |
|---|---|---|
| `src/ero_cfactor.f90` | +90 / −139 | swat-model #189 |
| `src/soil_nutcarb_init.f90` | +23 / −40 | CSU initialization |
| `src/erosion_module.f90` | +17 / −25 | swat-model #189 (output columns) |
| `src/ch_pesticide_module.f90` | +14 / −14 | swat-model #189 (`//` operator) |
| `src/climate_control.f90` | +8 / −2 | swat-model #183 |
| `src/carbon_module.f90` | +5 / −0 | `org_frac` fields |
| `src/cli_initwgn.f90` | +5 / −1 | swat-model #183 |
| `src/pl_rootfr.f90` | +5 / −2 | swat-model #186 |
| `src/carbon_coef_read.f90` | +3 / −0 | Reads `org_frac` |
| `src/output_landscape_module.f90` | +3 / −3 | swat-model, comments |

| Reference data | ± |
|---|---|
| `refdata/Ames_sub1/carb_coefs.cbn` | +9 / −5 |

**[PR #120](https://github.com/CSU-OWSI/swatplus/pull/120)** — *Changes to implement cswat == 3 to cswat ==1 and fixes to cbn_rsd_transfer to correct build up carbon pool of n & p* — **body empty.**

**Executables** — [linux/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.79-odav/swatplus-61.0.2.79-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.79-odav/swatplus-61.0.2.79-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.79-odav/swatplus-61.0.2.79-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.79-odav/swatplus-61.0.2.79-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.79-odav/swatplus-61.0.2.79-odav-gnu-win_amd64-Rel.zip) · [windows/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.79-odav/swatplus-61.0.2.79-odav-ifx-win_amd64-Rel.zip)

Fifteen commits. Every `cswat == 3` and `cswat == 2 .or. cswat == 3` test becomes
`cswat == 1`; every `cswat /= 2 .and. cswat /= 3` becomes `cswat == 0`; the original port's
code is deleted (`cbn_surfrsd_decomp_3` → `cbn_surfrsd_decomp`, overwriting the port's
version; `mgt_newtillmix_3` → `mgt_newtillmix_cswat1`; `cswat_3_part_fracs` →
`cswat_1_part_fracs`); C-FARM branches are commented out. Beyond the renaming:

1. **`mgt_newtillmix` → `mgt_newtillmix_cswat0`, "reverted … to where it was many months
   ago".** Diffed against `.78`'s `mgt_newtillmix`: everything removed was `cswat == 2`-gated,
   plus the `mgt_tillfactor` call, whose `tillagef` only `cbn_zhang2` reads. **Output-neutral
   for `cswat = 0` — verified.**
2. **`cbn_rsd_transfer` — the "run-away N and P" fix.** The old split of transferred N and P
   between metabolic and structural litter subtracted a dimensionless ratio from a mass,

   ```fortran
   rsd_meta%n = transfer%n - soil1(j)%str(k)%c / (15. * soil1(j)%meta(k)%c)
   ```

   so when metabolic C was small, metabolic N went strongly negative and structural N strongly
   positive (their sum conserved), and the same for P. Replaced by a proportional split of
   the whole `organic_mass` — `meta += meta_frac_blg · transfer`, likewise `str` and `lig`.
   The surface-residue equivalent in `cbn_surfrsd_decomp` is fixed in `.80`. (`cbn_rsd_decomp`
   also changes, but it is no longer called from anywhere — dead code from this release.)
3. **Regression for every `cswat = 0` deck that fertilizes standing water.** In `pl_fert_wet`
   (called when `wet(j)%flo > 0`) the commit "Fixed a few cswat >= 0 errors" changed

   ```fortran
   -      if (bsn_cc%cswat >= 0) then
   +      if (bsn_cc%cswat == 1 ) then
            wet(j)%no3  = wet(j)%no3  + frt_kg * (1. - fertdb(ifrt)%fnh3n) * fertdb(ifrt)%fminn
            ...
   ```

   The block only adds fertilizer N and P to the ponded water; it has nothing to do with the
   carbon model. Under `cswat = 0` fertilizer applied to a ponded HRU or paddy now
   **vanishes** — the mass is still reported in the fertilizer summary but never enters the
   water. Still present at `.106` (as `cswat == 2`).
4. **New double application of manure under `cswat = 1`.** The C-FARM manure blocks keyed on
   `cswat == 1` were not removed in `pl_manure` or `pl_graze`, and now coincide with the
   CENTURY blocks that `cswat == 1` also selects. In `pl_manure` applied organic C, N and P
   go a second time into `soil1%man` — a pool CENTURY never decomposes, but which
   `soil_nutcarb_write` adds into its soil C/N/P totals and `nut_psed` counts as
   sediment-attachable organic P. In `pl_graze` the duplicate also adds the manure's mineral
   N (`no3` and `nh4`) and labile P a second time. The `pl_graze` duplicate is gone by `.84`; the `pl_manure`
   one is still present at `.105`. (`pl_fert`'s C-FARM block was correctly commented out.)
5. **`pl_burnop`** — the C-FARM branch (burn `hact`/`hsta`) is commented out, leaving the
   `hs`/`hp` branch for all `cswat`. Under the old numbering `cswat = 0` was already in that
   branch, so no change for `0`.
6. **`refdata/Ames_sub1/codes.bsn` `carbon` 2 → 1**, moving the reference deck from the
   original port — which could not run at `.77`/`.78` — to CSU CENTURY.

Output gating in `command`, `output_landscape_init`, `soil_nutcarb_write`, `swr_subwq` and
`pl_biomass_gro` is a one-to-one mapping of the old tests and is neutral for decks that
renumber correctly. `pl_dormant` loses comment lines only (verified).

| Source | ± | Role |
|---|---|---|
| `src/mgt_newtillmix.f90` → `src/mgt_newtillmix_cswat0.f90` | −281 / +236 | `cswat = 2` code removed — neutral for 0 |
| `src/cbn_surfrsd_decomp_3.f90` | −175 (deleted) | Moved into `cbn_surfrsd_decomp` |
| `src/pl_fert_wet.f90` | +1 / −89 | Dead comments removed; **`>= 0` → `== 1` regression** |
| `src/cbn_rsd_transfer.f90` | +4 / −40 | Proportional N/P split |
| `src/pl_manure.f90` | +27 / −27 | Renumbered; C-FARM `man` block now fires under 1 |
| `src/cbn_surfrsd_decomp.f90` | +25 / −20 | Now the CSU surface-residue routine |
| `src/hru_control.f90` | +8 / −19 | Port and C-FARM calls removed |
| `src/plant_parm_read.f90` | +9 / −9 | `cswat_1_part_fracs` |
| `src/pl_burnop.f90` | +8 / −10 | C-FARM branch commented out |
| `src/actions.f90`, `src/mgt_sched.f90` | +16 / −14 | Tillage dispatch renamed |
| `src/pl_fert.f90` | +7 / −7 | Renumbered; C-FARM block commented out |
| `src/soil_nutcarb_write.f90` | +7 / −7 | Output gating |
| `src/pl_dormant.f90` | +0 / −7 | Comments only |
| `src/soil_nutcarb_init.f90` | +3 / −6 | `cswat == 1` |
| `src/cbn_rsd_decomp.f90` | +6 / −6 | Dead from this release |
| 11 further files | ≤ +3 / −6 each | Renumbering, `external` lists (incl. `pl_graze` +1 / −1) |
| `src/mgt_newtillmix_3.f90` → `src/mgt_newtillmix_cswat1.f90` | +2 / −2 | Rename |

| Reference data | ± |
|---|---|
| `refdata/Ames_sub1/codes.bsn` | +1 / −1 |

**Reference data across the release.** `codes.bsn` `carbon` 2 → 1 (#120) is the change that
matters. In `carb_coefs.cbn` (#119): `zz_emix_coefs` b 10 → 15 and `photo_degrade_factor`
0.01 → 0.001 are read and take effect; the new `org_frac` row equals the code defaults;
`top` 35 → 30 is **inert**, because `cbn_zhang2` overwrites `tn/top/tx` with the type
defaults each layer (see `.76`; the default is already 30); `a1co2 0.600 → 0.60` and the
header are cosmetic.

> **Output impact:** **every deck**, through the new erosion C factor (swat-model #189) and
> the root-fraction fix (#186). Every `cswat = 0` deck fertilizing standing water loses that
> fertilizer from this release on. `cswat = 1` (CSU CENTURY, formerly 3): 5 % initial litter,
> proportional N/P in soil-residue transfer, manure duplicated into `man` (and grazing-manure
> mineral N and labile P doubled until `.84`). Decks left at `carbon = 2` or `3` silently run without
> organic-matter cycling. `Ames_sub1` changes model entirely (port → CSU CENTURY) and also
> picks up the `carb_coefs.cbn` retune. Not quantified in either PR.

---

### [61.0.2.78-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.78-odav) — 2026-04-15

**[PR #118](https://github.com/CSU-OWSI/swatplus/pull/118)** — *Changes to use surface temperature of soil to determine when surface …* — body (the title's tail): "…residue decomposition occurs. Removed unnecessary code from cbn_zhang2 resulting because biomixing is being handled elsewhere in the code. Removed debug statement mgt_biomix.f90 that was setting the third soil layer to temperature to -1."

**Executables** — [linux/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.78-odav/swatplus-61.0.2.78-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.78-odav/swatplus-61.0.2.78-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.78-odav/swatplus-61.0.2.78-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.78-odav/swatplus-61.0.2.78-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.78-odav/swatplus-61.0.2.78-odav-gnu-win_amd64-Rel.zip) · [windows/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.78-odav/swatplus-61.0.2.78-odav-ifx-win_amd64-Rel.zip)

One commit. **The title describes a change the code does not make.** `stmp_solt` now stores
the soil-surface temperature in a new field `soil(j)%tmp_srf` instead of a local (the
computed value and its use in the layer temperatures are identical — verified), and
`cbn_surfrsd_decomp_3` gains a surface-temperature trigger and a matching water factor —
**entirely as comments**:

```fortran
          if (soil(j)%phys(1)%tmp > 0.) then             ! still the live test
          ! if (soil(j)%tmp_srf > 0.) then !! compute soil water factor
          ...
            ! cdg = fcgd(soil(j)%tmp_srf)
```

Surface-residue decomposition is still gated and scaled by **layer 1's** temperature.
`tmp_srf` is not read by any executable statement at `.78` or through `.81`.

What does change:

1. **`mgt_biomix`** — the `.77` debug line forcing layer 3 to −1 °C is removed.
2. **`cbn_zhang2`, Kemanian branch (`idc_till = 3`)** — the 25-line `till_eff` block is
   reduced to `till_eff = 1 + tillagef` for every layer, inside or outside the tillage window.
   Previously, outside the window, a layer straddling `bmix_depth` got
   `1 + tf · (bmix_depth − top) / thickness` and deeper layers got 1. Under `cswat = 3` this
   matters only for the straddling layer: `mgt_tillfactor` already scales that layer's mixing
   efficiency by the same fraction, so the old code applied the depth fraction twice, and
   `mgt_biomix` already zeroes `tillagef` below the mixing depth. The `tf` assignment from
   `.76` is left in place but unused.
3. **`mgt_tillfactor`** — on a biomix event `yy` is now computed from the existing `tillagef`
   rather than forced to 0 and the reset removed, relying on `mgt_biomix` having zeroed
   `tillagef` first. Equivalent for `cswat = 3`. Not equivalent for `cswat = 2`, whose
   biomixing goes through `mgt_newtillmix`, which does not zero it — moot at `.78`, since
   `cswat = 2` still reads the unallocated `cswat_3_part_fracs` introduced in `.77`.

`soil_module` gains `tmp_srf`; `tillage_data_module` gains an unused `dtill`; `hru_control`
adds `mgt_biomix` to its `external` list; `cbn_surfrsd_decomp` drops an unused `isep` import.

| Source | ± | Role |
|---|---|---|
| `src/cbn_zhang2.f90` | +3 / −27 | `till_eff = 1 + tillagef` for every layer |
| `src/cbn_surfrsd_decomp_3.f90` | +19 / −1 | Surface-temperature trigger — commented out |
| `src/mgt_tillfactor.f90` | +9 / −8 | Biomix `yy` from existing `tillagef` |
| `src/stmp_solt.f90` | +3 / −4 | `tmp_srf` local → `soil(j)%tmp_srf` (value-neutral) |
| `src/tillage_data_module.f90` | +2 / −1 | Unused `dtill` |
| `src/soil_module.f90` | +1 / −0 | `tmp_srf` field |
| `src/mgt_biomix.f90` | +0 / −1 | Layer-3 −1 °C debug line removed |
| `src/hru_control.f90` | +1 / −1 | `external` list |
| `src/cbn_surfrsd_decomp.f90` | +1 / −1 | Unused import removed |

No reference-data changes.

> **Output impact:** `cswat = 3` only: layer-3 temperatures are no longer overwritten on
> biomixing days, and the layer straddling `bmix_depth` gets a larger tillage multiplier.
> The surface-temperature decomposition trigger named in the title has no effect. `cswat = 2`
> (including the shipped `Ames_sub1`) still cannot run, per `.77`. Not quantified in the PR.

---

### [61.0.2.77-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.77-odav) — 2026-04-06

**[PR #117](https://github.com/CSU-OWSI/swatplus/pull/117)** — *fixed tillage and bio mixing and did some code clean up. Added a biomixing subroutine to handle the additional complexity* — **body empty.**

**Executables** — [linux/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.77-odav/swatplus-61.0.2.77-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.77-odav/swatplus-61.0.2.77-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.77-odav/swatplus-61.0.2.77-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.77-odav/swatplus-61.0.2.77-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.77-odav/swatplus-61.0.2.77-odav-gnu-win_amd64-Rel.zip) · [windows/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.77-odav/swatplus-61.0.2.77-odav-ifx-win_amd64-Rel.zip)

Ten commits. The CSU variant (`cswat = 3`) gets its own biomixing routine and a rewritten
tillage routine; the original port (`cswat = 2`) is changed too, and **broken**.

**1. New `mgt_biomix` (`cswat = 3`).** Called daily from `hru_control` in place of
`mgt_newtillmix_3(…, bmix_eff, 0)` whenever no tillage window is open. Mixing runs from the
surface down to the lesser of `bmix_depth` and the top of the first frozen layer; the
per-layer efficiency `bmix · fcgd(T)` is depth-averaged into one `avg_emix` applied to all
mixed layers. On entry it zeroes `tillagef` in every layer, so biomixing never accumulates.

**A debug line shipped in it** and stayed for one release:

```fortran
do l = 1, soil(jj)%nly
  if (l == 3) soil(jj)%phys(l)%tmp = -1.        ! removed in .78
```

`stmp_solt` has already run for the day, so this **overwrites layer 3's soil temperature
with −1 °C**. Everything after it that day — residue transfer, `cbn_zhang2`, `nut_nitvol` —
sees a frozen layer 3, and the next day's `stmp_solt` starts from −1 through its lag term.
It fires whenever the loop reaches layer 3, which is whenever layers 1 and 2 are above 0 °C:
layer 1 is the 10 mm layer `soils_init` inserts, so the loop never exits at layer 1 or 2 for
a mixing depth of 50 mm (`Ames_sub1`'s `tillage.til`). When layer 2 extends past the mixing
depth the forced freeze also resets `dtil` to layer 2's bottom, deepening that day's mixing.
Removed by PR #118 in `.78`.

**2. `mgt_newtillmix_3` rewritten as tillage-only.** The biomix branch is gone (now in
`mgt_biomix`), the loop stops at the first layer wholly below the tillage depth, and the
per-plant soil-residue mixing is corrected: the old code built the mixed pool from the
**surface** residue — `mix_org%rsd(ipl) += frac_mixed * pl_mass(jj)%rsd(ipl)` — so every
tillage fabricated soil residue out of surface residue that was never debited, while the
layers' own residue was removed and not pooled. The new code pools
`frac_dep(l) · emix · soil1%pl(ipl)%rsd(l)`. That is still not mass-conserving: a full
layer loses `emix · rsd(l)` but contributes only `frac_dep(l) · emix · rsd(l)` to the pool,
and surface residue is credited to the soil as `emix · S` but debited layer by layer as
`S · (1 − Π(1 − frac_dep·emix))`, which is less. The errors have opposite signs and partly
cancel. The same formulation is used in `mgt_biomix`, and both are unchanged at `.81`. The
`cswat = 0` routine `mgt_newtillmix` keeps the old surface-residue form.

**3. `mgt_tillfactor` — the `.75` stale-`zz` defect is fixed** (`zz` computed before `yy`).

**4. `cbn_rsd_decomp` (`cswat = 2`) — new crash.** Soil-residue partitioning switches from
`pldb(idp)%res_part_fracs%…` to `cswat_3_part_fracs(idp)%…_blg`, and it subtracts the
decomposed residue from `soil1%rsd_tot`. But `plant_parm_read` allocates `cswat_3_part_fracs`
**only when `cswat == 3`**:

```fortran
if (bsn_cc%cswat == 3) allocate (cswat_3_part_fracs(0:imax))
```

`cbn_rsd_decomp` runs only under `cswat = 2`, and the read sits inside the per-layer,
per-plant loop on any day the layer is above 0 °C. Every `cswat = 2` run therefore reads an
unallocated array in its first warm days — an abort under the `-fcheck=all` the gfortran
flags in `CMakeLists.txt` apply to Release builds, undefined behaviour (in practice a
segfault) on the Intel builds. **`refdata/Ames_sub1` ships with `carbon = 2`, so the shipped reference deck cannot run at
`.77` or `.78`.** Confirmed by running it (gfortran 15.2, Release build of the `.77` tag, with the
`.84` water-allocation `allocated()` guards back-ported so the run gets past the separate `.74`
crash). It stops on 1975-01-01:

```
At line 140 of file src/cbn_rsd_decomp.f90
Fortran runtime error: Index '13' of dimension 1 of array 'cswat_3_part_fracs' above upper bound of 0
```

The `.76` tag with the same two guards runs all 46 years to "Execution successfully
completed", so the abort is this release's. Resolved
only indirectly: `.79` deletes the `cswat = 2` path and moves `Ames_sub1` to `carbon = 1`.

**5. Smaller changes.** `soil_nutcarb_init` reverts `.76`'s litter-pool initialization to
zero (undoing the doubled initial C). `cbn_surfrsd_decomp_3` replaces the index `k` (always
1) with the literal `1` — verified equivalent. `cbn_rsd_transfer` and `cbn_rsd_decomp` debit
`soil1%rsd_tot` as they move residue (bookkeeping only). `mgt_sched` and `hru_control` gain
`external` declarations.

| Source | ± | Role |
|---|---|---|
| `src/mgt_biomix.f90` | +277 (new) | Daily biomixing for `cswat = 3`; layer-3 debug line |
| `src/mgt_newtillmix_3.f90` | +125 / −151 | Tillage-only rewrite; residue pooling changed |
| `src/soil_nutcarb_init.f90` | +16 / −16 | `.76` litter initialization reverted |
| `src/cbn_surfrsd_decomp_3.f90` | +14 / −16 | `k` → `1`, refactor |
| `src/cbn_rsd_decomp.f90` | +13 / −6 | `cswat = 2` reads `cswat_3_part_fracs` — unallocated |
| `src/hru_control.f90` | +2 / −1 | Calls `mgt_biomix` |
| `src/cbn_rsd_transfer.f90` | +1 / −0 | `rsd_tot` debit |
| `src/mgt_sched.f90` | +1 / −1 | `external` list |
| `src/mgt_tillfactor.f90` | +1 / −1 | `zz` before `yy` |

No reference-data changes.

> **Output impact:** `cswat = 3`: new biomixing scheme, new tillage residue mixing, initial
> litter back to zero, and — this release only — a forced −1 °C in layer 3 on biomixing days.
> `cswat = 2`, including the shipped `Ames_sub1`: the run aborts on day 1 in
> `cbn_rsd_decomp` (`.77` and `.78`; confirmed by a run, above). Not quantified in the PR.

---

### [61.0.2.76-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.76-odav) — 2026-03-30

**[PR #116](https://github.com/CSU-OWSI/swatplus/pull/116)** — *fixed missing line of code in cbn_zhang2 and uncommeted line in mgt_k…* — body is the tail of the truncated title: "…ill_ops that zeros out total surface residue and changed the default top value in temperture adjustment in carbon_module equation to 30 instead of 35".

**Executables** — [linux/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.76-odav/swatplus-61.0.2.76-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.76-odav/swatplus-61.0.2.76-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.76-odav/swatplus-61.0.2.76-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.76-odav/swatplus-61.0.2.76-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.76-odav/swatplus-61.0.2.76-odav-gnu-win_amd64-Rel.zip) · [windows/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.76-odav/swatplus-61.0.2.76-odav-ifx-win_amd64-Rel.zip)

Two of the four changes repair `.75`; one is a default whose reach is wider than it looks;
the fourth introduces a new defect that `.77` reverts.

1. **`cbn_zhang2`** — adds `tf = soil(j)%ly(k)%tillagef`, so the Kemanian `till_eff` is no
   longer stuck at 1. Restores the tillage effect on decomposition lost in `.75`.
2. **`mgt_killop`** — `pl_mass%rsd_tot = orgz` uncommented. Ends the `.75` double count of
   surface residue at kill.
3. **`carbon_module` — default optimum temperature `top` 35 → 30 °C.** The title implies this
   is a fallback for decks that do not set `top`. **It is not: it is the value every CENTURY
   run uses.** `cbn_zhang2` starts each layer with `org_con = org_con_zero`, which reassigns
   the whole `organic_controls` type — including `tn`, `top` and `tx` — to its declared
   defaults, overwriting whatever `carbon_coef_read` loaded from `carb_coefs.cbn`. `fcgd`,
   the temperature function, reads `org_con%tn/top/tx`. So `Ames_sub1`'s `top 35.0` was being
   ignored before this release and is still ignored after it; what changes is the default,
   and with it every `cswat = 2`/`3` run. The reset is removed in `.81` (PR #122), at which
   point `carb_coefs.cbn` values take effect for the first time.
4. **`soil_nutcarb_init` — new defect: litter pools initialized at 100 % of layer carbon on
   top of the humus pools.** The humus pools already take `0.44 + 0.54 + 0.02 = 1.00` of
   `tot%c`; the litter pools previously started at zero. This release sets

   ```fortran
   soil1(ihru)%meta(ly)%c = 0.85 * soil1(ihru)%tot(ly)%c
   soil1(ihru)%str(ly)%c  = 0.15 * soil1(ihru)%tot(ly)%c
   ```

   and then `tot = str + meta + hs + hp + microb`, so **initial soil organic carbon is twice
   the `soils.sol` value** in every layer for `cswat = 2` and `3`, with N and P following at
   10:1 / 150:1 and 100:1 / 1500:1. `.77` (PR #117) reverts it, with the commit message
   "added to much carbon to the soil".

| Source | ± | Role |
|---|---|---|
| `src/soil_nutcarb_init.f90` | +15 / −15 | Litter pools = 100 % of layer C (reverted `.77`) |
| `src/carbon_module.f90` | +1 / −1 | `top` default 35 → 30 — effective for every CENTURY run |
| `src/cbn_zhang2.f90` | +1 / −0 | `tf` assigned |
| `src/mgt_killop.f90` | +1 / −1 | `rsd_tot` reset restored |

No reference-data changes.

> **Output impact:** all `cswat = 2`/`3` runs, which includes `Ames_sub1`: initial soil C
> doubled (this release only), decomposition temperature optimum 35 → 30 °C regardless of
> `carb_coefs.cbn`, tillage stimulation of decomposition restored. All runs: the `.75`
> kill-time `rsd_tot` inflation is gone. Not quantified in the PR.

---

### [61.0.2.75-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.75-odav) — 2026-03-27

**[PR #114](https://github.com/CSU-OWSI/swatplus/pull/114)** — *Added features to photo degrade surf residue and factors to control the tillage factor multiplier zz and fixed incorrect calculation of meta allocation fraction.* — body: "Also added to carb_coef.cbn and carbon_coef_read.f90 the ability read in custom bio and tillage mixing factors and photo degradation factors."

**Executables** — [linux/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.75-odav/swatplus-61.0.2.75-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.75-odav/swatplus-61.0.2.75-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.75-odav/swatplus-61.0.2.75-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.75-odav/swatplus-61.0.2.75-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.75-odav/swatplus-61.0.2.75-odav-gnu-win_amd64-Rel.zip) · [windows/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.75-odav/swatplus-61.0.2.75-odav-ifx-win_amd64-Rel.zip)

Ten commits. What they do, in `cswat` numbering of this release (2 = original CENTURY port,
3 = CSU variant):

1. **New `carb_coefs.cbn` keys.** `zz_bmix_coefs` and `zz_emix_coefs` (a, b, c of the
   texture term `zz = a + b·exp(c·clay/100)` in `mgt_tillfactor`, separately for biomixing
   and tillage) and `photo_degrade_factor`. Defaults are 3.0 / 5.0 / −5.5 for both and 0.01,
   i.e. the hard-coded `zz = 3 + 5·exp(−5.5·clay/100)` and the 1 %/day of `.74`. The clay used
   changes from **layer 1's** to **the current layer's**.
2. **Latent defect: `zz` is used before it is computed on the tillage path.** The new code is

   ```fortran
   else
     yy = soil(jj)%ly(l)%tillagef / zz            ! zz still holds the previous value
     zz = zz_emix_coef_a + zz_emix_coef_b * exp(zz_emix_coef_c * clay(l) / 100.)
   ```

   `zz` is a saved local, so a tillage pass inverts each layer's existing factor with whatever
   `zz` was last computed — normally the biomix coefficients and a different layer's clay;
   if the very first call of the run is a tillage, `zz = 0` and `0/0` traps. Fixed in `.77`
   (PR #117) by swapping the two lines.
3. **Latent defect: the tillage effect on decomposition is switched off.** In `cbn_zhang2`'s
   Kemanian branch (`idc_till = 3`, which `Ames_sub1` uses) all three
   `till_eff = 1 + soil%ly(k)%tillagef` expressions are rewritten as `1 + tf`, with `tf` a new
   local declared `= 0.` and **never assigned**. `till_eff` is therefore 1 for every layer and
   every day, under both `cswat = 2` and `3`. Fixed in `.76` (PR #116 adds the missing
   `tf = soil(j)%ly(k)%tillagef`).
4. **Latent defect: `mgt_killop` stops zeroing `rsd_tot` before re-summing it.** With the
   reset commented out, each kill adds the sum of every plant's surface residue **on top of**
   the existing total, so `pl_mass%rsd_tot` is inflated at every kill and stays inflated
   (decomposition only subtracts from it; only `mgt_harvbiomass` and `mgt_harvresidue`
   rebuild it). `rsd_tot%m` feeds `albedo`, `ero_cfactor`, `ero_ovrsed` and `et_act`, so this
   is **not carbon-only: it moves albedo, soil evaporation and erosion for every `cswat`**.
   Reverted in `.76` (PR #116).
5. **Metabolic fraction (`plant_parm_read`, `cswat = 3`).** `meta_frac = 1 − str_frac − lig_frac`
   becomes `1 − str_frac`, so that metabolic + structural = 1 with lignin a subset of
   structural. Before, the lignin share of every residue transfer was lost. The line just
   above still loads `lig_frac_abg` from the `str_frac` column of `plants.plt` — the
   wrong-column defect PR #146 fixes in `.95`.
6. **`mgt_newtillmix_3`**: surface residue incorporated by tillage now goes to the layer's
   per-plant residue pool `soil1%pl(ipl)%rsd(l)` (and from there through `cbn_rsd_transfer`)
   instead of directly into the metabolic/structural/lignin pools.
7. **Output only:** `hru_begsim_soil_prop` writes `soil%phys%cbn` (percent) in the column that
   held `soil1%tot%c` (kg/ha); the header is unchanged.

| Source | ± | Role |
|---|---|---|
| `src/cbn_surfrsd_decomp_3.f90` | +3 / −11 | Photodegradation rate from input; dead comments removed |
| `src/mgt_newtillmix_3.f90` | +2 / −12 | Incorporated surface residue → `soil1%pl%rsd` |
| `src/carbon_coef_read.f90` | +10 / −0 | Reads the three new keys |
| `src/cbn_zhang2.f90` | +8 / −3 | `till_eff = 1 + tf`, `tf` never set |
| `src/tillage_data_module.f90` | +6 / −0 | `zz_*_coef_*` defaults |
| `src/mgt_tillfactor.f90` | +5 / −1 | Per-layer, per-event `zz`; stale `zz` on tillage |
| `src/plant_parm_read.f90` | +3 / −4 | `meta_frac = 1 − str_frac` |
| `src/plant_data_module.f90` | +2 / −0 | `photo_degrade_factor` |
| `src/soil_nutcarb_write.f90` | +2 / −2 | Output column |
| `src/mgt_killop.f90` | +1 / −1 | `rsd_tot` reset commented out |

| Reference data | ± |
|---|---|
| `refdata/Ames_sub1/carb_coefs.cbn` | +7 / −0 |

The `.cbn` adds the three keys. `zz_bmix_coefs 3.0 5.0 −5.5` and `photo_degrade_factor .01`
equal the code defaults; **`zz_emix_coefs 3.0 10.0 −5.5` does not** (b = 10 vs 5), so the
tillage `zz` for `Ames_sub1` is roughly doubled at low clay. `photo_degrade_factor` is inert
for `Ames_sub1`, which runs `cswat = 2`.

**[PR #115](https://github.com/CSU-OWSI/swatplus/pull/115)** — *Update from main* — **body empty.** A `swat-model/swatplus` main sync bringing in swat-model PRs [#181](https://github.com/swat-model/swatplus/pull/181) and [#182](https://github.com/swat-model/swatplus/pull/182).

**Executables** — Not generated specifically for this pull request, but its changes are included in the release associated with [PR #114](https://github.com/CSU-OWSI/swatplus/pull/114).

Output-only fixes. **#181:** `wetland_yr` divided `flo_in`/`flo_out` by 12 and never reset its
yearly accumulators; `wetland_aa` averaged the yearly instead of the whole-run accumulator.
**#182:** `gwflow_state_obs_conc` printed the valid-cell index instead of the original cell
ID, and the `tilelabp` header was truncated to `tilelab`. No state variable changes.

| Source | ± |
|---|---|
| `src/wetland_output.f90` | +7 / −7 |
| `src/gwflow_read.f90` | +6 / −5 |
| `src/gwflow_module.f90` | +1 / −0 |
| `src/output_landscape_module.f90` | +1 / −1 |

> **Output impact:** `cswat = 2` and `3` runs using the Kemanian tillage method lose all
> tillage stimulation of decomposition in this release only (`tf` never assigned), and their
> tillage factor is inverted with a stale `zz` (until `.77`). **Every run, any `cswat`,** has
> `rsd_tot` inflated at each kill event, moving albedo, soil evaporation and erosion — this
> release only. `Ames_sub1` additionally moves through its new `zz_emix_coefs`. Not quantified
> in the PR. PR #115 changes printed wetland and gwflow outputs only.

---

### [61.0.2.74-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.74-odav) — 2026-03-18

> **Carbon-code numbering in .74 – .78.** `codes.bsn carbon` (`bsn_cc%cswat`): **0** = static
> carbon (`rsd_decomp` / `nut_nminrl`); **1** = C-FARM, a non-functional stub (no residue
> decomposition is called for it in `hru_control`, and `soil_nutcarb_init` initializes no pools
> for it); **2** = the original SWAT-C/CENTURY port (`cbn_surfrsd_decomp` + `cbn_rsd_decomp` +
> `cbn_zhang2`, daily biomixing through `mgt_newtillmix`); **3** = the CSU CENTURY variant under
> development (`cbn_surfrsd_decomp_3` + `cbn_rsd_transfer` + `cbn_zhang2`, tillage through
> `mgt_newtillmix_3`). `refdata/Ames_sub1` runs **carbon = 2** until `.79`. Every `cswat` value
> below is in this numbering.

**[PR #110](https://github.com/CSU-OWSI/swatplus/pull/110)** — *Updated tillage.til. Changes to correctly call mgt_newtillmix_3.f90* — **body empty.**

**Executables** — Not generated specifically for this pull request, but its changes are included in the release associated with [PR #111](https://github.com/CSU-OWSI/swatplus/pull/111).

Despite the title, no call to `mgt_newtillmix_3` changes. The source side is two file renames
with no content change (`cbn_surfres_decomp*.f90` → `cbn_surfrsd_decomp*.f90`; the subroutine
names inside were already `cbn_surfrsd_decomp*`) and a comment-only edit in `time_control.f90`
(verified: the one changed line is the trailing comment). The substance is the reference data.

**`refdata/Ames_sub1/tillage.til` is replaced wholesale** (+101 / −81): 21 new `tNNNNNN`
operations, and 13 existing rows retuned. The ones `Ames_sub1` actually schedules are
`chisplow` (mix_eff 0.30 → 0.65, depth 150 → 225 mm) and `fldcult` (mix_eff 0.30 → 0.50).
The `biomix` row goes 0.20 → **0.01**; `till_parm_read` loads that row into `bmix_eff`, which
`hru_control` applies **daily** under `cswat = 2`, so Ames_sub1's daily biological mixing
efficiency drops twentyfold. `fallplow`, `sprgplow`, `mldboard`, `diskplow`, `tandem*` and
`offsethv` get deeper or more efficient as well.

**Latent defect shipped: the file has no title line.** `till_parm_read` skips two lines
(title, then header) before reading rows. The new file starts directly with the header, so
the header is consumed as the title and the first data row, **`bedderd`, is consumed as the
header and never loaded**. Inert for `Ames_sub1` (it does not schedule `bedderd`), but any
deck built from this file silently loses that operation. Still present at `.106`.

| Source | ± |
|---|---|
| `src/cbn_surfres_decomp.f90` → `src/cbn_surfrsd_decomp.f90` | rename, 0 / 0 |
| `src/cbn_surfres_decomp_3.f90` → `src/cbn_surfrsd_decomp_3.f90` | rename, 0 / 0 |
| `src/time_control.f90` | +1 / −1 (comment only) |

| Reference data | ± |
|---|---|
| `refdata/Ames_sub1/tillage.til` | +101 / −81 |

**[PR #111](https://github.com/CSU-OWSI/swatplus/pull/111)** — *Merge with main and changes to improve bio mixing, photo decomp, and output to hru_carbvars.txt* — **body empty.**

**Executables** — [linux/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.74-odav/swatplus-61.0.2.74-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.74-odav/swatplus-61.0.2.74-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.74-odav/swatplus-61.0.2.74-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.74-odav/swatplus-61.0.2.74-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.74-odav/swatplus-61.0.2.74-odav-gnu-win_amd64-Rel.zip) · [windows/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.74-odav/swatplus-61.0.2.74-odav-ifx-win_amd64-Rel.zip)

Two things in one PR: four CSU carbon commits, and a sync of `swat-model/swatplus` main that
brings in **swat-model PRs [#176](https://github.com/swat-model/swatplus/pull/176),
[#178](https://github.com/swat-model/swatplus/pull/178),
[#179](https://github.com/swat-model/swatplus/pull/179) and
[#180](https://github.com/swat-model/swatplus/pull/180)**. The sync is most of the line count.

*CSU carbon changes.*

- **`mgt_tillfactor` — the tillage factor no longer accumulates on a biomixing event.** On a
  biomix call `yy` is forced to 0 and `tillagef` reset, so the layer's factor is recomputed
  from that day's mixing efficiency alone instead of being inverted from, and added to, the
  existing factor. The `if (emix == 0.) exit` early-out is replaced by an `if (emix > 1.e-6)`
  block, and **every layer below the mixing depth now has `tillagef` zeroed** (previously
  left as it was), so a shallow operation after a deep one now erases the deep layers' factor.
  `tillagef` is read only by `cbn_zhang2`, so this moves `cswat = 2` and `3` output, not `0`
  — including `Ames_sub1`, whose `cswat = 2` daily biomixing calls `mgt_tillfactor` through
  `mgt_newtillmix` once each tillage window has closed.
- **`mgt_newtillmix_3` (cswat = 3)** — the whole-profile frozen test is replaced by a per-layer
  one: a frozen layer gets `emix = 0` and `tillagef = 0`, warmer layers still mix.
- **Photodegradation of surface residue, `cswat = 3` only.** `cbn_surfrsd_decomp_3` removes
  `0.01 * pl_mass%rsd(ipl)` from every plant's surface residue every day, before — and
  independently of — the temperature test:

  ```fortran
  photo_decomp = .01 * pl_mass(j)%rsd(ipl)
  pl_mass(j)%rsd(ipl) = pl_mass(j)%rsd(ipl) - photo_decomp
  pl_mass(j)%rsd_tot  = pl_mass(j)%rsd_tot  - photo_decomp
  ```

  `photo_decomp` is an `organic_mass`, so mass, **C, N and P all leave the model** — they are
  not routed to CO₂, to any soil pool, or to an output. 1 %/day removes ~97 % of untouched
  surface residue in a year. The rate becomes an input in `.75`; the unrouted removal is still
  present at `.105`.
- **Outputs.** `hru_carbvars.txt` gains a `tillagef` column. `soil_carbvar_write`'s frequency
  selector is changed from `"d"`/`"m"`/`"y"` to `" d"`/`" m"`/`" y"` at both ends — a
  character-length conformance fix that gfortran's runtime checks rejected and ifx ignored.

*swat-model sync.*

- **#178 — water allocation rewrite** (the bulk: `actions`, `wallo_*`, `water_*_read`,
  `recall_read`, `command`, `hydrograph_module`, `sd_channel_control3`). New `irr_wallo`,
  `divert` and `transfer` actions; new `water_canal.wal` and `outside_rcv.wal` readers;
  `water_allocation.wro`'s record layout changes (the per-allocation source list is no longer
  read there); the `irr_trn_dtbl` irrigation-demand block in `hru_control` is removed. **Recall
  is re-plumbed**: `main` no longer calls the legacy `recall_read` that read `recall.rec`;
  recall data now loads per `recall_db.rec` object, with time step as a string (`"day"`,
  `"mo"`, `"yr"`) instead of an integer code.
- **A day-1 crash for every deck that does not use water allocation.** The rewrite adds
  unconditional daily resets of arrays that are allocated only when the water-allocation
  inputs exist:

  ```fortran
  wtp_om_out(:) = hz                 ! time_control.f90 — allocated only from water_treat.wal
  wuse_om_out(:) = hz                ! time_control.f90
  res_ob(:)%wallo_call = 0           ! command.f90 — unallocated in Ames_sub1
  ```

  Built from the `.76` and `.77` tags with gfortran 15.2 (Release, the repository's own flags),
  the shipped `refdata/Ames_sub1` segfaults at `time_control.f90:223` on the first simulated
  day. With the two `allocated()` guards that `d7ecb7a` adds in `.84`, the `.76` build runs all
  46 years. The same lines are present unchanged from `.74` through `.83`, so on gfortran
  **`.74`–`.83` cannot run a deck that lacks these inputs — the shipped `Ames_sub1`
  among them**. Fixed in `.84` (PR #128, `d7ecb7a`). Whether the Intel builds also crash
  (writing through an unallocated array is undefined behaviour) was not tested.
- **A second crash shipped with it.** The new duplicate check in `recall_read` compares an object
  with itself:

  ```fortran
  do iprev = 1, irec
    if (recall_db(irec)%org_min%name == recall_db(irec)%org_min%name) then   ! always true
  ```

  so `iorg_min = 1` for every object and only the first recall object's data is read; every
  later object's `recall%hd` stays unallocated. **Any deck with more than one recall object
  fails on day 1 from this release.** This is the defect fixed by PR #152 in `.99`.
- **#179 — `soil_db_read`.** A first layer thinner than 20 (mm — the new comment says "cm")
  is now raised to 20 only when the soil has one layer or layer 2 is deeper than 20 mm.
  Changes output only for soils whose top two layers both lie within 20 mm; for those the old
  rule produced a non-monotonic profile.
- **#176** — `proc_bsn` calls `readcio_read` before opening output files, so the configured
  output path is honoured. **#180** — CMake only (Intel debug bounds checking).

| Source | ± | Origin |
|---|---|---|
| `src/actions.f90` | +76 / −20 | swat-model #178 |
| `src/recall_read.f90` | +66 / −102 | swat-model #178 — self-compare defect |
| `src/wallo_withdraw.f90` | +83 / −19 | swat-model #178 |
| `src/water_canal_read.f90` | +70 (new) | swat-model #178 |
| `src/wallo_demand.f90` | +59 / −38 | swat-model #178 |
| `src/command.f90` | +56 / −26 | swat-model #178; CSU string-length fix |
| `src/water_orcv_read.f90` | +54 (new) | swat-model #178 |
| `src/water_allocation_module.f90` | +53 / −41 | swat-model #178 |
| `src/water_allocation_read.f90` | +40 / −94 | swat-model #178 |
| `src/sd_channel_control3.f90` | +37 / −38 | swat-model #178 |
| `src/wallo_control.f90` | +30 / −66 | swat-model #178 |
| `src/hydrograph_module.f90` | +27 / −15 | swat-model #178 |
| `src/mgt_tillfactor.f90` | +26 / −19 | CSU — tillage factor |
| `src/mgt_newtillmix_3.f90` | +19 / −24 | CSU — per-layer frozen test |
| `src/soil_db_read.f90` | +6 / −1 | swat-model #179 |
| `src/cbn_surfrsd_decomp_3.f90` | +3 / −0 | CSU — photodegradation |
| 34 further files | ≤ +34 / −23 each | mostly swat-model #178 |

No reference-data changes in this PR (the release's one `refdata` file is #110's).

> **Output impact:** `Ames_sub1` moves on two counts — its new `tillage.til` (deeper, more
> efficient chisel and cultivator passes; biomixing 0.20 → 0.01) and the `mgt_tillfactor`
> change, which applies to its `cswat = 2` runs. `cswat = 3` runs additionally lose ~1 % of
> surface residue per day to photodegradation. Decks using water allocation must be
> re-expressed for the new readers, and **decks with two or more recall objects crash on
> day 1 until `.99`**. More broadly, with gfortran **any deck without water-allocation inputs
> crashes on day 1 from here until `.84`** — the shipped `Ames_sub1` included — so the
> tillage changes above could not actually be observed on the fixture until then. Not
> quantified in either PR.

---

### [61.0.2.73-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.73-odav) — 2026-03-06

One CSU PR, plus two swat-model PRs merged on the first-parent line two days earlier:

- [swat-model PR #169](https://github.com/swat-model/swatplus/pull/169) — *Various fixes
  for decomp* (from `odav/main`). This is the `.67`–`.72` CSU content (PRs #102–#108) going
  upstream. Its 15 commits are already in this repo, so **no net change** here.
- [swat-model PR #171](https://github.com/swat-model/swatplus/pull/171) — *Snow change
  (#149)* (Taci Ugraskan). A new decision-table action (below).

**[PR #109](https://github.com/CSU-OWSI/swatplus/pull/109)** — *Fixed the problem with hru_carbvars.txt not being output and reorganized some code.*

**Executables** — [linux/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.73-odav/swatplus-61.0.2.73-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.73-odav/swatplus-61.0.2.73-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.73-odav/swatplus-61.0.2.73-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.73-odav/swatplus-61.0.2.73-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.73-odav/swatplus-61.0.2.73-odav-gnu-win_amd64-Rel.zip) · [windows/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.73-odav/swatplus-61.0.2.73-odav-ifx-win_amd64-Rel.zip)

Four commits. The title describes one (`d3d3900`). Two change `cswat = 3` behaviour
(`15bb6fe`, `0fee6d7`), and one is comments (`45c961c`).

**1. Carbon-variable output.** The `hru_carbvars`, `hru_org_allo_vars`,
`hru_org_ratio_vars` and `hru_org_trans_vars` files are now opened whenever `cb_vars_hru` is
not `"n"`, which covers the `"l"` settings `.71` started writing. The `hru_org_trans_vars`
open moves from the `cb_hru` block to this one. `soil_carbvar_write`'s argument becomes
`len=2`, the `cswat` test moves out to `command`, and a new `emix` column is added (below).
Output only.

**2. `cswat = 3` tillage goes through `mgt_newtillmix_3`.** Scheduled tillage and puddling
in `mgt_sched`, and decision-table tillage in `actions`, now call `mgt_newtillmix_3` when
`cswat = 3`. Since `.70` they had called `mgt_newtillmix`, whose CENTURY branches test
`cswat == 2` and were skipped for mode 3.

**3. `cswat = 3` biomixing scaled by soil temperature.** In `mgt_newtillmix_3`, the
biomixing efficiency of each layer is multiplied by `fcgd(soil temperature)`, the CENTURY
temperature factor. The per-layer value is stored in a new `soil1%emix` array, zeroed
daily in `hru_control` and reported in `hru_carbvars`. The DSSAT post-tillage suppression
of biomixing moves from inside `mgt_newtillmix_3` to `hru_control`, which skips the mode-3
biomixing call while `tillage_switch = 1`. In `fcgd` the only change is comments recording
the original hard-coded `tn`/`top`/`tx`.

**4. `till_eff_days` honoured in `hru_control`.** The tillage-effect window was hard-coded as
30 days in `hru_control` but read from `carb_coefs.cbn` elsewhere. It now uses
`till_eff_days` (default 30) in both places, so `cswat = 2/3` decks that set a different
value change.

#### swat-model PR #171 — `snow_change`

A new `lum.dtl`/scenario decision-table action, `snow_change`. It sets `hru(j)%dbs%snow`
and copies `snodb(…)` into `hru(j)%sno` for the HRU, and logs a `SNOW_CHANGE` line to the
land-use-change output. `dtbl_lum_read` and `dtbl_scen_read` cross-walk the action's file
pointer to the snow database. `dtbl_lum_read` also now cross-walks `lu_change` actions and
allocates `lu_chg_mx` for land-use tables, which it previously did only for scenario
tables. Opt-in; it changes nothing unless a decision table uses it. Two gaps:
`snow_chg_mx` is incremented but never compared to a limit, and a file pointer that matches
no snow record leaves `act_typ = 0` and indexes `snodb(0)`.

| Source | ± | Origin |
|---|---|---|
| `src/soil_carbvar_write.f90` | +36 / −44 | #109 |
| `src/output_landscape_init.f90` | +20 / −35 | #109 |
| `src/actions.f90` | +29 / −4 | swat-model #171; #109 (mode-3 tillage) |
| `src/dtbl_lum_read.f90` | +19 / −1 | swat-model #171 |
| `src/mgt_newtillmix_3.f90` | +12 / −13 | #109 |
| `src/mgt_sched.f90` | +10 / −2 | #109 |
| `src/dtbl_scen_read.f90` | +9 / −0 | swat-model #171 |
| `src/command.f90` | +8 / −6 | #109 |
| `src/hru_control.f90` | +8 / −3 | #109 |
| `src/fcgd.f90` | +4 / −3 | #109 (comments only) |
| `src/cbn_rsd_decomp.f90` | +1 / −1 | #109 (unused `isep` import removed) |
| `src/conditional_module.f90` | +1 / −0 | swat-model #171 |
| `src/organic_mineral_mass_module.f90` | +1 / −0 | #109 (`emix`) |
| `src/output_landscape_module.f90` | +1 / −0 | #109 (`emix` header) |
| `src/soils_init.f90` | +1 / −0 | #109 (`emix` allocation) |

No reference-data changes.

> **Output impact:** `cswat = 3` runs — scheduled and decision-table tillage now use the
> mode-3 mixing routine, and biomixing depends on soil temperature. `cswat = 2/3` decks
> that set `till_eff_days` ≠ 30. Decision tables using the new `snow_change` action. Not
> quantified in the PRs.

---

### [61.0.2.72-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.72-odav) — 2026-03-04

**[PR #108](https://github.com/CSU-OWSI/swatplus/pull/108)** — *Calculated the 300 mm sum of total carbon and output it hru_cbn_lyr.txt. And ...* — body: "The new column name is 300_sum. Similar column in hru_seq_lyr changed to 300_sum."

**Executables** — [linux/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.72-odav/swatplus-61.0.2.72-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.72-odav/swatplus-61.0.2.72-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.72-odav/swatplus-61.0.2.72-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.72-odav/swatplus-61.0.2.72-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.72-odav/swatplus-61.0.2.72-odav-gnu-win_amd64-Rel.zip) · [windows/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.72-odav/swatplus-61.0.2.72-odav-ifx-win_amd64-Rel.zip)

Output only. `soil_nutcarb_write` computes `soil1(j)%tot_300_c`, total soil carbon in the
top 300 mm. It sums whole layers above 300 mm and takes a thickness fraction of the layer
that straddles it. The value is written as a new first data column of
`hru_cbn_lyr.txt/.csv`. For `cswat = 0` the sum is `hact + hsta + microb`. For
`cswat = 2/3` it is `soil1%tot`. The `hru_seq_lyr` header from `.70` is renamed
`Seq_300mm_c` → `300_sum`.

**`hru_cbn_lyr.csv`'s header was not updated**: the data rows gain the `300_sum` field but
the CSV header line does not, so every CSV column after `name` is shifted one place against
its label. The text header was updated.

| Source | ± |
|---|---|
| `src/soil_nutcarb_write.f90` | +23 / −4 |
| `src/organic_mineral_mass_module.f90` | +1 / −0 |

No reference-data changes.

> **Output impact:** none on simulated values. `hru_cbn_lyr` gains a column, and its CSV
> header is misaligned with the data.

---

### [61.0.2.71-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.71-odav) — 2026-03-03

**[PR #107](https://github.com/CSU-OWSI/swatplus/pull/107)** — *Uncommented a line in cbn_zhang2 and other minor changes.*

**Executables** — [linux/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.71-odav/swatplus-61.0.2.71-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.71-odav/swatplus-61.0.2.71-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.71-odav/swatplus-61.0.2.71-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.71-odav/swatplus-61.0.2.71-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.71-odav/swatplus-61.0.2.71-odav-gnu-win_amd64-Rel.zip) · [windows/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.71-odav/swatplus-61.0.2.71-odav-ifx-win_amd64-Rel.zip)

**The uncommented line has no effect.** In `cbn_zhang2` it is immediately overwritten by
the next statement:

```fortran
org_flux%co2fstr = .3 * lslcta                          ! uncommented in .71
org_flux%co2fstr = org_allo(cf_lyr)%a1co2 * lslncta     ! unchanged — overwrites it
```

It is a dead store, and the release is output-neutral for model state. It stays dead until
the second line is changed to accumulate (`co2fstr = co2fstr + …`) between `.85` and `.90`.
That combined value — lignin plus non-lignin structural respiration — passed to both
structural-litter flows is defect 2 of the CENTURY N-creation fix in `.102` (PR #156).

**`hru_carbvars` output for `"l"` print settings.** `command` now calls
`soil_carbvar_write` for `cb_vars_hru` values of `"l"` as well as `"y"`. `soil_carbvar_write`
maps the new `dl`/`ml`/`yl` codes to the same labels. Its dummy argument is still
`character(len=1)`, so the second character is dropped on entry. This works only because
the `select case` then sees `d`/`m`/`y`. The output files themselves are still opened only
for `"y"`, so an `"l"` setting writes to an unopened unit (gfortran's `fort.4574` etc.).
Both are fixed in `.73` (PR #109). A pre-existing oddity also applies to these writes:
`soil_carbvar_write` and `soil_nutcarb_write` each loop over **all** HRUs internally but are
called from inside `command`'s per-HRU loop. Every output step therefore writes every HRU's
rows once per HRU.

| Source | ± |
|---|---|
| `src/soil_carbvar_write.f90` | +6 / −0 |
| `src/command.f90` | +4 / −2 |
| `src/cbn_zhang2.f90` | +1 / −1 |

| Reference data | ± |
|---|---|
| `refdata/Ames_sub1/carb_coefs.cbn` | +0 / −5 |

Removes the `meta_frac`, `str_frac`, `lig_frac` block that `.70` stopped reading. It is
**read-inert**: since `.70` those keys only produced an "unrecognized variable" warning.

> **Output impact:** none on simulated values. Carbon-variable output appears for `"l"`
> print settings, in misnamed files until `.73`.

---

### [61.0.2.70-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.70-odav) — 2026-02-27

Two PRs that together introduce **a new carbon mode, `cswat = 3`**: CENTURY with
lignin-based residue partitioning, separate above- and below-ground lignin fractions read
from `plants.plt`, and immediate transfer of soil residue into the litter pools. In the
numbering live at this release, `cswat = 0` is static carbon, `1` is C-FARM, `2` is CENTURY
and `3` is this new variant. (At `.79` mode 3 is renumbered to 1. Every `cswat == 3` test is gone from `src/` at that tag.)

**[PR #105](https://github.com/CSU-OWSI/swatplus/pull/105)** — *reformatted and added revised plants.plt file that has the meta, str, lig allocation fractions.* — **body empty.**

**Executables** — Not generated specifically for this pull request, but its changes are included in the release associated with [PR #106](https://github.com/CSU-OWSI/swatplus/pull/106).

Adds the `cswat = 3` control flow — `mgt_newtillmix_3` (a copy of `mgt_newtillmix` with its
`cswat == 2` tests changed to `== 3`), and the `cswat == 2` → `cswat == 2 .or. cswat == 3`
extension in `carbon_coef_read`, `hru_control`, `soil_nutcarb_init`, `pl_fert`, `pl_graze`,
`pl_manure`, `pl_biomass_gro`, `mgt_tillfactor`, `mgt_newtillmix_wet`, `swr_subwq`,
`time_control` and the carbon output routines. Its plants.plt commit only reformats
`Ames_sub1/plants.plt`. The lignin columns arrive in #106.

**[PR #106](https://github.com/CSU-OWSI/swatplus/pull/106)** — *Changes needed to use above and below ground lignin partitioning fractions and updated plants.plt* — **body empty.**

**Executables** — [linux/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.70-odav/swatplus-61.0.2.70-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.70-odav/swatplus-61.0.2.70-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.70-odav/swatplus-61.0.2.70-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.70-odav/swatplus-61.0.2.70-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.70-odav/swatplus-61.0.2.70-odav-gnu-win_amd64-Rel.zip) · [windows/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.70-odav/swatplus-61.0.2.70-odav-ifx-win_amd64-Rel.zip)

The science of the new mode:

- **`plants.plt` gains three columns**, `avg_lig_frac ab_lig_frac bg_lig_frac`, before
  `description`. The reader is list-directed into `plant_db`, so they land **by position**
  in `res_part_fracs%meta_frac`, `%str_frac` and `%lig_frac`: the field names do not match
  what they hold. `plant_parm_read` then derives, for `cswat = 3` only, a new
  `cswat_3_part_fracs(ic)` table:

  ```fortran
  lig_frac_abg = res_part_fracs%str_frac        ! = ab_lig_frac by position
  lig_frac_blg = res_part_fracs%lig_frac        ! = bg_lig_frac by position
  str_frac_*   = lig_frac_* / .80
  meta_frac_*  = 1.0 - str_frac_* - lig_frac_*
  ```

  For any other `cswat`, `res_part_fracs` is **reset** to 0.85 / 0.15 / 0.12, so the new
  columns are ignored and `cswat = 2` keeps exactly the partition it had.
- **The partition is internally inconsistent.** The `cswat = 2` defaults satisfy
  meta + str = 1 with lignin a sub-pool of structural (0.12 = 0.8 × 0.15). The `cswat = 3`
  derivation adds lignin a second time: meta + str + lig = 1, so meta + str = 1 − lig. If
  lignin is still a sub-pool of structural, a fraction equal to the lignin share of every
  residue transfer is not placed in metabolic or structural. `meta_frac` goes **negative**
  for lignin fractions above 0.444. Replaced in `.95` (PR #146) by a lignin-to-nitrogen
  driven split.
- **`cbn_surfrsd_decomp_3`** is `cbn_surfrsd_decomp` with the above-ground fractions.
- **`cbn_rsd_transfer`** replaces `cbn_rsd_decomp` for `cswat = 3`. It moves **all** soil
  residue in a layer (`decr = 1.0`) into that layer's metabolic, structural and lignin pools
  each day the layer is above 0 °C, using the below-ground fractions. It does no
  rate-limited decomposition.
  Like `cbn_surfrsd_decomp`, it declares `ipl` and `idp` as `real` and uses the unguarded
  `.62` N-split formula.
- **`mgt_newtillmix_3`** sends tilled-in surface residue directly to the soil
  metabolic/structural/lignin pools rather than to soil residue. **Only the biomixing call
  in `hru_control` uses it in this release.** Scheduled and decision-table tillage still
  call `mgt_newtillmix`, whose CENTURY-specific branches test `cswat == 2` and are skipped
  for `cswat = 3`. Fixed in `.73` (PR #109).
- `carbon_coef_read` stops reading `meta_frac`, `str_frac` and `lig_frac` from
  `carb_coefs.cbn`. The module-level `lig_frac` (used for the lignin share of structural N
  and P in all the split routines) is now fixed at its default 0.12. A deck that set a
  different value loses it, with only an "unrecognized variable" warning.
- `hru_seq_lyr` gains a 300 mm sequestered-carbon column, `Seq_300mm_c`
  (`soil1%seq_tot_300_c`, layer-weighted to 300 mm). The CSV header line writes the
  **value** of `seq_tot_300_c` into the header instead of a separator. The `hru_plc_stat`
  residue column is renamed `surf_rsd_c`. `microbial_c` is misspelled `microbrial_c`
  again, one release after `.69` fixed it.

| Source | ± | PR |
|---|---|---|
| `src/mgt_newtillmix_3.f90` | **+290 (new)** | #105, #106 |
| `src/cbn_surfres_decomp_3.f90` | **+164 (new)** | #106 |
| `src/cbn_rsd_transfer.f90` | **+123 (new)** | #106 |
| `src/soil_nutcarb_write.f90` | +29 / −12 | #105 (mode 3, headers), #106 (300 mm column) |
| `src/plant_parm_read.f90` | +18 / −3 | #106 — `cswat_3_part_fracs`; reset for other modes |
| `src/mgt_newtillmix_wet.f90` | +16 / −15 | #105 — mode 3; re-indent |
| `src/hru_control.f90` | +14 / −3 | #105, #106 — mode-3 call sequence |
| `src/plant_data_module.f90` | +14 / −3 | #106 — new type |
| `src/carbon_coef_read.f90` | +1 / −10 | #105 (mode 3), #106 (`meta/str/lig_frac` keys dropped) |
| `src/output_landscape_init.f90` | +6 / −6 | #105 — mode 3 |
| `src/soil_carbvar_write.f90` | +4 / −4 | #105 — mode 3 |
| `src/organic_mineral_mass_module.f90` | +2 / −0 | #106 — `seq_tot_300_c`, `transfer` |
| `src/output_landscape_module.f90` | +2 / −2 | #105 — header renames |
| `src/pl_fert.f90` | +2 / −2 | #105 — `cswat == 2` → `2 .or. 3` |
| 7 further files | +1 / −1 each | #105 — `cswat == 2` → `2 .or. 3` |

The 7 further files are `pl_graze`, `pl_manure`, `pl_biomass_gro`, `mgt_tillfactor`,
`soil_nutcarb_init`, `swr_subwq` and `time_control`.

| Reference data | ± |
|---|---|
| `refdata/Ames_sub1/plants.plt` | +127 / −461 |

`Ames_sub1/plants.plt` is cut from 460 plants to 125 and gains the three lignin columns.
The rows the fixture uses (`corn`, `soyb`) carry identical values in the existing columns,
and `Ames_sub1` runs `carbon = 2`, which discards the new ones. Three plants referenced in
`plant.ini` (`agrr`, `sbaf`, `upwn`) are gone. Their communities are not used by any
`Ames_sub1` HRU, so this is **read-inert for the fixture's output**.

> **Output impact:** none for `cswat = 0` or `cswat = 2` decks that keep `lig_frac = 0.12`
> in `carb_coefs.cbn`. Everything here is the new `cswat = 3` mode, which no shipped
> fixture runs. Output-file formats change (`hru_seq_lyr`, `hru_plc_stat`). Not quantified
> in the PRs.

---

### [61.0.2.69-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.69-odav) — 2026-02-24

**[PR #104](https://github.com/CSU-OWSI/swatplus/pull/104)** — *change the initialization for soil carbon in soil_nutcarb_init.f90* — **body empty.**

**Executables** — [linux/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.69-odav/swatplus-61.0.2.69-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.69-odav/swatplus-61.0.2.69-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.69-odav/swatplus-61.0.2.69-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.69-odav/swatplus-61.0.2.69-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.69-odav/swatplus-61.0.2.69-odav-gnu-win_amd64-Rel.zip) · [windows/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.69-odav/swatplus-61.0.2.69-odav-ifx-win_amd64-Rel.zip)

Three commits. One is this repo's, and two came from `swat-model/main` through a sync
merge in the contributing fork: swat-model PR
[#165](https://github.com/swat-model/swatplus/pull/165) (*Refactor usle import and
variable initialization*, Taci Ugraskan) and a direct commit to `swat-model/main`,
`32d7280` *minor bugfixes* (Celray James Chawanda).

**1. Initial soil carbon corrected — the `.67` double application of `cbn` removed.** The
title undersells this. `.67` (swat-model PR #161) had computed

```fortran
soil1(ihru)%tot(ly)%m = tot_mass * (soil1(ihru)%cbn(ly) / 100.) / 0.58
soil1(ihru)%tot(ly)%c = soil1(ihru)%tot(ly)%m * soil1(ihru)%cbn(ly) / 100.   ! cbn twice
```

which made initial layer carbon `cbn/58` of the intended value. The fix:

```fortran
soil1(ihru)%tot(ly)%c = tot_mass * (soil1(ihru)%cbn(ly) / 100.)
```

Initial organic C — and N and P, which are derived from it — return to their pre-`.67`
magnitude for every carbon model (`hact`/`hsta` under `cswat = 0`, `hp`/`hs`/`microb` under
`cswat = 2`). `.67` and `.68` are the only releases that carry the defect. The `%m` fields keep the
`.67` meaning: organic-matter mass, `C / 0.58`, not whole-soil mass.

**2. USLE output column populated (swat-model #165).** `ero_ysed` computed the daily USLE
soil loss into a *local* `usle`, which shadowed the `hru_module` variable that
`hru_control` copies to `hls_d(j)%usle`. The module variable was never assigned (it is
zeroed in `varinit`), so the `usle` column of `hru_ls_*` was always 0. The local is removed.
This fixes a report column only — USLE is computed "for comparison" and drives nothing.

**3. Output headers (`32d7280`).** Restores the correct spelling `microbial_c` /
`microbial_n` (broken by `.67` PR #100) and removes the duplicated `time%day_mo` from the
`hru_plc_stat.csv` write, so rows match the header again.

| Source | ± |
|---|---|
| `src/soil_nutcarb_init.f90` | +3 / −1 |
| `src/ero_ysed.f90` | +2 / −3 |
| `src/output_landscape_module.f90` | +2 / −2 |
| `src/soil_nutcarb_write.f90` | +1 / −1 |

No reference-data changes.

> **Output impact:** all carbon models — initial soil organic C, N and P go up by a factor
> of `58/cbn` (about 29× at 2 % organic carbon) relative to `.67`/`.68`, restoring the
> pre-`.67` level. `hru_ls_*` gains non-zero `usle` values. Not quantified in the PR.

---

### [61.0.2.68-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.68-odav) — 2026-02-20

**[PR #103](https://github.com/CSU-OWSI/swatplus/pull/103)** — *Correct the calculations for rsd_tot when decomposition and tillage occur and output changes in soil_nutcarb_write to support graphing* — **body empty.**

**Executables** — [linux/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.68-odav/swatplus-61.0.2.68-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.68-odav/swatplus-61.0.2.68-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.68-odav/swatplus-61.0.2.68-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.68-odav/swatplus-61.0.2.68-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.68-odav/swatplus-61.0.2.68-odav-gnu-win_amd64-Rel.zip) · [windows/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.68-odav/swatplus-61.0.2.68-odav-ifx-win_amd64-Rel.zip)

Four commits: two source fixes, an output-format change, and a fixture edit not named in
the title.

**`pl_mass%rsd_tot` kept in step with the per-plant surface residue.** `.67` added two
places that remove surface residue — decomposition in `cbn_surfrsd_decomp` and the tillage
transfer in `mgt_newtillmix` — and neither updated the community total. Each now subtracts
the same amount from `pl_mass(j)%rsd_tot`. `rsd_tot` feeds residue cover, the C factor,
`cbn_zhang2`'s residue N fraction and output, so in `.67` those all saw surface residue
that had already decomposed or been tilled in. The decomposition fix covers `cswat = 2`.
The tillage fix is in the shared routine, but under `cswat = 0` `rsd_decomp` rebuilds
`rsd_tot` from the per-plant pools every day anyway. In practice both fixes matter for
`cswat = 2`. (The per-plant pools are flushed to zero below
`1.e-10` after the subtraction and the total is not. The resulting drift is below single
precision.)

**Output layout.** In the profile-total rows of `hru_rsdc_stat`, `hru_soilc_stat`,
`hru_cflux_stat`, `hru_soilcarb_mb_stat`, `hru_cpool_stat`, `hru_n_p_pool_stat` and their
CSVs, the `soil_depth` field changes from the profile depth to `-1`, matching the
`soil_lyr` field. Output files only.

| Source | ± |
|---|---|
| `src/soil_nutcarb_write.f90` | +13 / −12 |
| `src/cbn_surfres_decomp.f90` | +1 / −0 |
| `src/mgt_newtillmix.f90` | +1 / −0 |

| Reference data | ± |
|---|---|
| `refdata/Ames_sub1/landuse.lum` | +2 / −3 |
| `refdata/Ames_sub1/hru-data.hru` | +1 / −1 |
| `refdata/Ames_sub1/management.sch` | +1 / −1 |

The fixture changes, per the commit message, make "the hru and landuse … reference two
different managements". **HRU 2 (`soil_02`) switches from `cosy_lum` (schedule `mgt_01`,
corn/soybean) to a new `mntill_corn_lum` (`corn_comm`, schedule `mgt_08`).** `landuse.lum`
drops a duplicate `cosy_lum` row (pointing at `mgt_02`, never selected because the first
`cosy_lum` wins) and a `corn_lum` row pointing at `CORN_rot`, which does not exist in
`management.sch` (the committed `diagnostics.out` reports it as not found). `mgt_02`'s
declared op count goes 245 → 246 to match its 246 lines. After this release `mgt_02` is
not referenced by any land use.

> **Output impact:** `cswat = 2` — anything driven by `rsd_tot` (cover, C factor, residue
> N fraction) after decomposition or tillage. `Ames_sub1` moves
> independently through HRU 2's new management. Not quantified in the PR.

---

### [61.0.2.67-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.67-odav) — 2026-02-18

Three CSU PRs are listed, and none of them is the substance of the release. Almost all of
the source change — 26 files, including the CENTURY residue and mineralization paths, the
root-distribution model, reservoir release, wetland release and water allocation — arrived
the same morning through four swat-model PRs on the first-parent line:

| swat-model PR | Title | Author | Files |
|---|---|---|---|
| [#161](https://github.com/swat-model/swatplus/pull/161) | Integrate CENTURY residue/N updates and root-fraction tracking changes | Jeff Arnold | 20 |
| [#160](https://github.com/swat-model/swatplus/pull/160) | integrate jp's res developments | Celray James Chawanda | 5 |
| [#163](https://github.com/swat-model/swatplus/pull/163) | Fix sed_remove2 calculation to use surq_remove2 | Taci Ugraskan | 1 |
| [#158](https://github.com/swat-model/swatplus/pull/158) | Various output/formatting fixes. | fgeter (from odav/main) | carries CSU #97–#101 upstream |

**#161 was built on stale copies of several files.** It re-introduces the `aoil` comment
typo `.65` had fixed and the misspelled `microbrial_c`/`_n` headers, and its
`soil_nutcarb_init` and `nut_orgnc2` rewrites carry the defects below. Its PR body describes
it as integrating upstream CENTURY updates; it also changes reservoir, wetland and
water-allocation behaviour that the body mentions only as "keep water-allocation and output
behavior consistent".

**[PR #100](https://github.com/CSU-OWSI/swatplus/pull/100)** — *Fixed some spelling errors in the table headers printed out in soil_nutcarb_write and added a column to hru_plc_stat.txt*

**Executables** — Not generated specifically for this pull request, but its changes are included in the release associated with [PR #102](https://github.com/CSU-OWSI/swatplus/pull/102).

Adds the `day` value back to `hru_plc_stat.txt` (fixing the `.63` column shift), reorders
the header to `jday day mon yr`, and adds a surface-residue column `rsd_c`
(`pl_mass%rsd_tot%c`). **The "spelling fix" goes the wrong way:** it changes the correct
`microbial_c` / `microbial_n` headers to `microbrial_c` / `microbrial_n`. The CSV write
lists `time%day_mo` twice, so `hru_plc_stat.csv` rows have one more field than the header.
Both are fixed in `.69`. Output files only.

**[PR #101](https://github.com/CSU-OWSI/swatplus/pull/101)** — *put .vscode back in .gitignore* — **body empty.** No `src/` or `refdata/` change.

**Executables** — Not generated for this pull request, which changes no `src/` or `refdata/` files; the release for this interval is associated with [PR #102](https://github.com/CSU-OWSI/swatplus/pull/102).

**[PR #102](https://github.com/CSU-OWSI/swatplus/pull/102)** — *Initialize variable k to 1 in cbn_surfres_decomp* — **body empty.**

**Executables** — [linux/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.67-odav/swatplus-61.0.2.67-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.67-odav/swatplus-61.0.2.67-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.67-odav/swatplus-61.0.2.67-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.67-odav/swatplus-61.0.2.67-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.67-odav/swatplus-61.0.2.67-odav-gnu-win_amd64-Rel.zip) · [windows/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.67-odav/swatplus-61.0.2.67-odav-ifx-win_amd64-Rel.zip)

A two-line fix to the new routine from swat-model #161. As merged, `cbn_surfrsd_decomp`
declared `k` but never assigned it, so every surface-residue transfer indexed
`soil1(j)%meta(0)`, `%str(0)`, `%lig(0)` — out of bounds. #102 sets `k = 1` before the
release was cut, so no tagged release carries the defect.

#### What the swat-model PRs changed

**1. CENTURY surface residue decomposes again — new `cbn_surfrsd_decomp` (#161).**
`.64` had stopped calling `rsd_decomp` for `cswat = 2` without a replacement. The new
routine (file `cbn_surfres_decomp.f90`) decays each plant's surface residue
`pl_mass(j)%rsd(ipl)` with the same CN/CP/temperature/moisture rate as `rsd_decomp`, and
puts the decayed mass into soil layer 1's metabolic, structural and lignin pools using the
plant's `res_part_fracs`. `hru_control` now calls `rsd_decomp` + `nut_nminrl` only for
`cswat = 0`, and `cbn_surfrsd_decomp` → `cbn_rsd_decomp` → `cbn_zhang2` for `cswat = 2`.
Points worth knowing:

- It **does not update `pl_mass(j)%rsd_tot`**, so the surface-residue total used for cover,
  the C factor and output stays at its pre-decomposition value. Fixed in `.68` (PR #103).
- `ipl` and `idp` are declared `real` and used as a loop variable and array subscripts — a
  deleted Fortran feature that gfortran accepts as an extension.
- The N/P split into metabolic/structural is the `cbn_rsd_decomp` formula described under
  `.62`, copied **without** any guard.
- `cswat = 1` (C-FARM) loses its only residue-decomposition call: `rsd_decomp` had run for
  every `cswat ≠ 2` and now runs only for `cswat = 0`.

**2. `cbn_zhang2` net mineralization: the nitrate pool is dumped into ammonium (#161).**
The update after `rnmn = sum − trnn` changes from

```fortran
soil1(j)%mn(k)%nh4 = soil1(j)%mn(k)%nh4 + rnmn      ! .66
min_n = soil1(j)%mn(k)%no3 - rnmn                    ! no3 reduced by rnmn, floored
```

to

```fortran
min_n = Max(0., soil1(j)%mn(k)%no3 - rnmn)           ! .67
soil1(j)%mn(k)%nh4 = soil1(j)%mn(k)%nh4 + min_n
soil1(j)%mn(k)%no3 = soil1(j)%mn(k)%no3 - min_n
```

On every day with net mineralization, the new code moves `no3 − rnmn` from nitrate to
ammonium, leaving nitrate at `min(no3, rnmn)`; the mineralized N `rnmn` itself is credited
nowhere. Because `rnmn` is usually far smaller than the nitrate pool, this transfers almost
all of a layer's nitrate to ammonium every day. **This is the defect fixed in `.99` by
PR #153** ("net mineralization dumping the whole nitrate pool into ammonium"); `.67`
through `.98` carry it. (The `.66` form was itself not a mineralization credit: it moved
`rnmn` from NO₃ to NH₄, leaving total mineral N unchanged.)

**3. Initial soil carbon: `cbn` applied twice — all carbon models (#161).**
`soil_nutcarb_init` changes `soil1%tot%m` from whole-soil mass to soil-organic-matter mass,
`tot_mass · (cbn/100) / 0.58`, but leaves the next line unchanged:

```fortran
soil1(ihru)%tot(ly)%c = soil1(ihru)%tot(ly)%m * soil1(ihru)%cbn(ly) / 100.
```

Initial layer carbon becomes `soil mass · (cbn/100)² / 0.58` — the correct value multiplied
by `cbn/58`. **At 2 % organic carbon that is about 1/29 of the intended carbon.** `tot%n`
and `tot%p` are derived from `tot%c` (C:N 10, C:P 100), so organic N and P shrink by the same
factor. This reaches **`cswat = 0`** too: `hact` and `hsta` are fractions of `tot`. Fixed in
`.69` (PR #104). The new `%m` meaning (organic-matter mass, not soil mass) remains.

The same rewrite moves `tot = str + meta + hs + hp + microb` out of the `cswat == 2` block,
so it now also runs for `cswat = 0`, where those pools are zero. **Under `cswat = 0`,
`soil1%tot` is zero after initialization.** It is recomputed only by `soil_nutcarb_write`'s
`cswat ≠ 2` branch, which runs only when HRU carbon output is enabled in `print.prt`.
Consumers include `pest_pesty` (`kd = koc · tot(1)%c / 100`, the sediment-sorbed pesticide
partition) and `swr_depstor`. So for `cswat = 0` decks, those results depend on whether
carbon output is printed. **Still present at `.106`.** `meta`, `str` and `lig` are now
explicitly zeroed at initialization for `cswat = 2`.

**4. Root fractions become per-plant (#161) — replaces `.63`.** `rtfr` moves from
`soil(j)%ly(:)` to `pcom(j)%plg(ipl)%rtfr(:)`. `pl_rootfr(j)` takes the HRU and works on
the caller's `ipl`. `mgt_killop` restores `ipl = iplant`, so a kill again acts on the
scheduled plant. The daily `pl_rootfr` call in `hru_control` is removed: `rtfr` is now
computed only at initialization (for plants growing at start), at kill and at tuber
harvest. Consequences:

- `pl_mortality` (perennial die-off, every day) uses a distribution frozen at
  initialization. For a perennial **planted during the run**, `rtfr` is all zero, so dead
  roots are removed from `pl_mass%root` and added to no soil layer — **a mass leak**.
- `pl_rootfr` zeroes a local scalar (`rtfr = 0.`) rather than the plant's array, so layers
  below the current rooting depth keep values from earlier calls. Its early return writes
  `rtfr(ly)` with `ly` holding its value from the previous call (a saved local) instead of
  layer 1.
- `mgt_harvtuber` now puts the remaining dead roots into the **soil-layer** residue pools by
  `rtfr`. Before, it added them all to **surface** residue.

The array reset and the early-return index are fixed in `.79` (commit `313ebfa`). The
daily recomputation returns in `.89`, when `pl_root_gro` starts calling `pl_rootfr`. That
ends the frozen and zero distributions in `pl_mortality`.

**5. `nut_orgnc2` rewrite — C transport (#161).** Variables renamed from the EPIC
abbreviations. Three behavioural changes:

- The microbial C leached from layer 1 is computed into `c_horiz` (despite the name it is
  the vertical loss), while `c_vert` stays 0. So `soil(j)%ly(1)%percc = 0` and **the
  leached C is taken out of layer 1 and never added to layer 2**: lost from the mass
  balance. Fixed at `.106`.
- Surface-runoff and lateral C use `vert_conc` instead of the horizontal concentration
  (`prmt_44 · vert_conc`), overstating them by `1/prmt_44`. `horiz_conc` is computed and
  unused. Still present at `.106`.
- `c_microb_sed` is assigned only when microbial C > 0.01, flow > 0 and erosion > 0, but
  subtracted from `microb(1)%c` unconditionally. As a saved local it carries the last HRU's
  value, **draining microbial C on erosion-free HRUs**. Fixed in `.97` (PR #149).

A pre-existing defect is carried through unchanged: the sediment-N loop
`do ipl = 1, npl; pl_mass(j)%rsd(1)%n = … * n_left_rto` scales plant 1's residue N `npl`
times and other plants' not at all.

**6. Reservoirs: release targets doubled (#160 and #161, identically).** In `res_control`,
`pvol_m3 = 0.5 * res_ob%pvol` → `res_ob%pvol` (and likewise `evol_m3`). These are the
volumes decision-table release actions (`days`, `dyrt` with `pvol`/`evol` pointers, the new
schemes) release toward. **Every decision-table reservoir now targets twice the storage it
did, and releases less.** #160 also adds new release options — `natlake` (Döll 2003),
Hanazaki 2006 non-irrigation and irrigation, and a HYPE hydroelectric scheme — with rolling
monthly inflow/demand memory, plus a `res_irr_dmd` decision-table action. These are opt-in
through `res.dtl`. The `irrig_track_b` tracker in `res_control` is a single saved local
shared by all reservoirs.

**7. Water allocation without a channel stops running (#161).** `time_control` deletes the
beginning-of-day loop that called `wallo_control` for every water-allocation object with
`cha_ob == "n"`. The only remaining call is from `sd_channel_control3`, for objects
attached to a channel. **Water-allocation objects not tied to a channel are never
executed in `.67`–`.73`.** Restored in `.74` (calls in `command.f90`).

**8. Wetlands (#161).** `wetland_control` used to run the decision-table release
(`res_hydro`) for every wetland **and then**, for paddies, the weir release as well. Now
paddies (`hyd == "paddy"`) use only `res_weir_release` and other wetlands only the decision
table. Paddy outflow changes.

**9. Filter strips (#163).** `smp_filter`: `sed_remove2` used `surq_remove1`. It now uses
`surq_remove2`. This changes sediment trapping in the second filter-strip section for HRUs
with `vfs`.

| Source | ± | PR |
|---|---|---|
| `src/cbn_surfres_decomp.f90` | **+156 (new)** | #161, #102 |
| `src/res_hydro.f90` | +145 / −7 | #160 |
| `src/nut_orgnc2.f90` | +84 / −107 | #161 |
| `src/res_control.f90` | +77 / −5 | #160, #161 |
| `src/soil_nutcarb_init.f90` | +60 / −43 | #161 |
| `src/pl_rootfr.f90` | +52 / −73 | #161 |
| `src/wetland_control.f90` | +32 / −50 | #161 |
| `src/soil_nutcarb_write.f90` | +30 / −8 | #161, #100 |
| `src/res_initial.f90` | +25 / −3 | #160 |
| `src/plant_module.f90` | +24 / −2 | #161 |
| `src/cbn_rsd_decomp.f90` | +22 / −26 | #161 |
| `src/reservoir_module.f90` | +14 / −1 | #160 |
| `src/actions.f90` | +12 / −0 | #160 |
| `src/hru_control.f90` | +10 / −13 | #161 |
| `src/output_landscape_module.f90` | +6 / −4 | #100 |
| `src/cbn_zhang2.f90` | +5 / −10 | #161 |
| `src/mgt_killop.f90` | +5 / −5 | #161 |
| `src/mgt_newtillmix.f90` | +5 / −1 | #161 |
| `src/plant_init.f90` | +4 / −27 | #161 |
| `src/organic_mineral_mass_module.f90` | +3 / −2 | #161 |
| `src/mgt_harvtuber.f90` | +3 / −3 | #161 |
| `src/pl_mortality.f90` | +2 / −2 | #161 |
| `src/smp_filter.f90` | +2 / −2 | #163 |
| `src/time_control.f90` | +1 / −11 | #161 |
| `src/pl_root_gro.f90` | +0 / −3 | #161 (comment) |
| `src/soil_module.f90` | +0 / −1 | #161 |

`mgt_newtillmix` (+5/−1; the tillage routine for every carbon model) now moves a share (`emix · frac_dep`) of each plant's surface
residue into the soil-layer residue pools during tillage and subtracts it from the surface.
A pre-existing defect is left alongside it. The mixing pass accumulates
`frac_mixed · pl_mass(jj)%rsd(ipl)` — the **surface** residue — into `mix_org%rsd`, where the
layer's own `soil1%pl(ipl)%rsd(l)` belongs. So each tilled layer's residue is rebuilt from a
share of surface residue that is never taken off the surface. This creates residue mass on
every tillage and biomixing pass. It is present from `.61` through `.73`;
`mgt_newtillmix_3` (`.70`) copies it. `cbn_rsd_decomp` moves its residue clamps back after
decomposition and sets the meta/structural guard at `meta%c > 1.e-6`. Below that, all N/P
goes to structural.

No reference-data changes. `.gitignore` is the only other path touched.

> **Output impact:** broad. **All carbon models** start from ~`cbn/58` of the intended soil
> organic C, N and P (fixed `.69`), and tillage now also transfers surface residue into
> the soil. `cswat = 2`: surface residue decomposes again, nitrate is converted to ammonium
> wholesale every mineralizing day (until `.99`), and leached microbial C is lost.
> `cswat = 0`: pesticide sediment partitioning depends on carbon print settings. Decision-table reservoirs hold more water.
> Water-allocation objects without a channel stop running (until `.74`). Paddy wetlands and
> filter strips change. Not quantified in any PR.

---

### [61.0.2.66-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.66-odav) — 2026-02-10

The second release of 2026-02-10, three hours after `.65`.

**[PR #99](https://github.com/CSU-OWSI/swatplus/pull/99)** — *Fixed fomat for percn in hru_ls* — **body empty.**

**Executables** — [linux/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.66-odav/swatplus-61.0.2.66-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.66-odav/swatplus-61.0.2.66-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.66-odav/swatplus-61.0.2.66-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.66-odav/swatplus-61.0.2.66-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.66-odav/swatplus-61.0.2.66-odav-gnu-win_amd64-Rel.zip) · [windows/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.66-odav/swatplus-61.0.2.66-odav-ifx-win_amd64-Rel.zip)

Finishes the `.65` widening of the `hru_ls_day/mon/yr` files: the trailing `percn` field
in format `108` goes from `f12.3` to `1x,f16.3`, matching the other twelve loss columns.
Its header and units strings stay 12 characters wide, so the header for that column is
still five characters narrower than the data. Output-file layout only; no values change.

| Source | ± |
|---|---|
| `src/hru_output.f90` | +1 / −1 |

No reference-data changes.

> **Output impact:** none on model state. `hru_ls_*.txt` column positions change, which
> matters only to fixed-width parsers.

---

### [61.0.2.65-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.65-odav) — 2026-02-10

Four CSU PRs. The most consequential change in the release is not in any of their titles:
a `cswat = 0` soil-residue fix that arrived from swat-model inside PR #96.

**[PR #96](https://github.com/CSU-OWSI/swatplus/pull/96)** — *decomp fixes, etc.* — **body empty.**

**Executables** — Not generated specifically for this pull request, but its changes are included in the release associated with [PR #98](https://github.com/CSU-OWSI/swatplus/pull/98).

A sync from `swat-model/main`. It brings in three swat-model PRs:

- [#155](https://github.com/swat-model/swatplus/pull/155) (*Bug fixed of floating overflow
  error when running gwflow*, Liang-Jun Zhu) — the "decomp fix" and two gwflow fixes.
- [#154](https://github.com/swat-model/swatplus/pull/154) (*Changes in hru_control on when a
  call to rsd_decomp is made…*, fgeter) — this repo's `.64` content going upstream, plus
  the two `hru_ls` output commits (`2cd7698`, `74a3389`) that are also CSU PR #95 below.
  No new physics.

**`nut_nminrl` (`cswat = 0`): soil-layer residue was decomposed by the surface value.**
Since `.61` (commit `72206bc`, which made soil residue per-plant), the per-plant loop in
`nut_nminrl` subtracted `decomp` from each plant's residue in each soil layer **without
ever assigning it**. `decomp` is a module variable in `organic_mineral_mass_module`, so it
held whatever `rsd_decomp` — called just before, for the surface — last left there: the
last plant's daily *surface* residue decomposition (or a stale value from an earlier HRU if
`rsd_decomp` skipped this one). That same surface value was taken from every plant's
residue in every soil layer, and the four lines crediting `0.8·decomp%n` to NO₃ (and the
humus/labile-P shares) sat *after* the plant loop, so they ran once per layer with that
value. Where a layer held less residue than the surface figure, the subtraction went
negative and the `< 1.e-10` clamp reset it to zero — creating mass — while NO₃ still
received the full credit. The fix assigns
`decomp = decr * soil1(j)%pl(ipl)%rsd(k)` and moves the credits inside the plant loop.
**This changes `cswat = 0` results — the default carbon setting — for any HRU with soil
residue.** `.61`–`.64` carry the defect.

**gwflow solute fixes** (only with `gwflow` and solutes active): `hru_soil` is now zeroed
each day in `gwflow_simulate` (it had accumulated without reset — the overflow in the PR
title), and the aquifer-to-soil solute transfer in `gwflow_soil` accumulates over the HRUs
of a cell instead of keeping only the last. The `gwflow_read` changes are comments.

| Source | ± | Origin |
|---|---|---|
| `src/output_landscape_module.f90` | +24 / −24 | `hru_ls` header widths (CSU #95) |
| `src/nut_nminrl.f90` | +4 / −2 | swat-model #155 |
| `src/gwflow_read.f90` | +3 / −3 | swat-model #155 (comments) |
| `src/gwflow_simulate.f90` | +2 / −1 | swat-model #155 |
| `src/gwflow_soil.f90` | +2 / −2 | swat-model #155 |
| `src/hru_output.f90` | +1 / −1 | `hru_ls` format (CSU #95) |
| `src/hru_control.f90` | +2 / −2 | swat-model #155: comment typo, trailing newline |

**[PR #95](https://github.com/CSU-OWSI/swatplus/pull/95)** — *Changes made to increase field width plus a space in hru_ls output files.*

**Executables** — Not generated specifically for this pull request, but its changes are included in the release associated with [PR #98](https://github.com/CSU-OWSI/swatplus/pull/98).

Has no merge commit of its own: its commits reached the repo through #96 three seconds
earlier. Format `108` (the `hru_ls_day/mon/yr` writes) goes from `12f12.3` to
`12(1x,f16.3)`, and the twelve loss-column headers and units widen from 12 to 17
characters. Output-file layout only. The `tilelabp` header string is 18 characters in a
`len=17` field and prints truncated as `tilelab`. The `percn` column is left at the old
width; `.66` (PR #99) fixes its format.

**[PR #97](https://github.com/CSU-OWSI/swatplus/pull/97)** — *Merged with main plus found and fixed error with write format in soil_nutcarb_write* — **body empty.**

**Executables** — Not generated specifically for this pull request, but its changes are included in the release associated with [PR #98](https://github.com/CSU-OWSI/swatplus/pull/98).

Fixes the `.63` crash: `hru_rsdc_stat.txt` is written list-directed instead of with format
`10`, which had eight `F` descriptors for ten reals. Also brings in swat-model PR
[#156](https://github.com/swat-model/swatplus/pull/156) (*time step adjustments for flow
conversions*, Jaehak Jeong) — sub-daily runs with Green-Ampt only (`time%step > 1`,
`gampt = 1`):

- `hru_hyds`: `hhsurfq · cnv_m3` → `hhsurfq · cnv_m3 / time%dtm * 60.`
- `ru_control`: `cnv` gains `· 10. / (time%dtm · 60.0)`.

**The two conversions disagree.** `time%dtm` is minutes per step and `cnv_m3` is
`area_ha · 10`, so `hru_hyds` now yields m³ per hour (`/dtm·60`), while `ru_control` yields
m³ per second (`/(dtm·60)`) — a factor of 3,600. The PR body says the `hru_hyds` result is
"cubic meters per minute", which matches neither. `ru_control`'s "hru hyd_flo in m3"
comment is left unchanged. Either the `hru_hyds` line has an operator-precedence error or
the two routines intend different units; I could not determine which from the code.

| Source | ± |
|---|---|
| `src/soil_nutcarb_write.f90` | +2 / −2 |
| `src/hru_hyds.f90` | +1 / −1 |
| `src/ru_control.f90` | +1 / −2 |

**[PR #98](https://github.com/CSU-OWSI/swatplus/pull/98)** — *Correct if statement hierarchy in mgt_sched.f90 so that "plant" occurs.* — **body empty.**

**Executables** — [linux/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.65-odav/swatplus-61.0.2.65-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.65-odav/swatplus-61.0.2.65-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.65-odav/swatplus-61.0.2.65-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.65-odav/swatplus-61.0.2.65-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.65-odav/swatplus-61.0.2.65-odav-gnu-win_amd64-Rel.zip) · [windows/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.65-odav/swatplus-61.0.2.65-odav-ifx-win_amd64-Rel.zip)

**Planting always occurred; the title misdescribes the change.** `mgt_plantop` is called
before the `if` that was restructured. What moves is the `PLANT` line in `mgt_out.txt`:
before, it was written only when `op3 > 0` and no matching transplant record was found;
ordinary plantings (`op3 = 0`) logged nothing. Now ordinary plantings log `PLANT` and the
transplant-not-found case logs nothing. Output-file content only. (`itr` is still not
reset before the transplant search; it is declared with an initializer and so keeps its
value between calls.)

| Source | ± |
|---|---|
| `src/mgt_sched.f90` | +8 / −8 |

No reference-data changes.

> **Output impact:** **all `cswat = 0` runs** — soil-layer residue decomposition and
> mineralization are computed from each layer's own residue for the first time since
> `.61`. Sub-daily Green-Ampt runs (flow units in `hru_hyds` / `ru_control`). `gwflow`
> runs with solutes. Not quantified in any PR.

---

### [61.0.2.64-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.64-odav) — 2026-01-30

**[PR #94](https://github.com/CSU-OWSI/swatplus/pull/94)** — *Functionality to have multiple soil test layer for multiple hrus or single hru.* — **body empty.**

**Executables** — [linux/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.64-odav/swatplus-61.0.2.64-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.64-odav/swatplus-61.0.2.64-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.64-odav/swatplus-61.0.2.64-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.64-odav/swatplus-61.0.2.64-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.64-odav/swatplus-61.0.2.64-odav-gnu-win_amd64-Rel.zip) · [windows/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.64-odav/swatplus-61.0.2.64-odav-ifx-win_amd64-Rel.zip)

Six commits. The title covers four of them; the other two change CENTURY residue
decomposition and erosion arithmetic. A swat-model PR,
[#152](https://github.com/swat-model/swatplus/pull/152) (*Add nitrogen and phosphorus
handling in decomposition*, Taci Ugraskan), arrived in the same interval through the
`swat-model/main` sync and is folded into the description below.

**1. Soil-test adjustment rewritten — semantics and input format both change.** The soil
test rows live in `carb_coefs.cbn` and are read only when `cswat = 2` (CENTURY at this
release). `soils_test_adjust` is a complete rewrite (+92 / −104):

- **Before:** each `soil_test` row was a bulk-density-weighted average from the surface
  down to `depth_mm`, and every layer above that depth was scaled by the ratio of test
  value to current weighted average. The carbon branch was broken —
  `sum_cbn = sum_sand + ltxbd * sand` accumulated *sand*, not carbon, so the carbon
  adjustment factor was computed against a sand-weighted figure.
- **After:** each row is a **layer value** for the interval from the previous row's depth
  (same soil) to its own depth. The soil database profile is expanded to a 1-mm grid, the
  tested intervals are overwritten, and every model layer is re-averaged from the grid by
  thickness (not bulk density). Bulk density, carbon, sand, silt and clay are handled
  independently.

**A user-deck compatibility break, three ways:** the count keyword is renamed
`nmbr_soil_tests` → `nmbr_soil_test_layers`; the "missing value" sentinel changes from
`0.0` to `-1`; and the meaning of a row changes from a profile average to a layer value.
An old deck that keeps `nmbr_soil_tests` gets a warning (see 2) and then **aborts** on the
first `soil_test` row with "The number of nmbr_soil_test_layers has not been specified". An
old deck that fixed the keyword but kept `0.0` for unmeasured properties would set those
properties to zero. The reader still does not check that sand + silt + clay = 100.
The rows are interpreted in file order: a row's upper bound is `sol_test(test-1)%d`, so all
rows for one soil must be contiguous and ascending, as the new comment in the reference
file says.

**2. `carbon_coef_read`: unknown keys warn instead of stopping.** An unrecognised variable
in `carb_coefs.cbn` now writes a warning to `diagnostics.out` and the console and carries on.
Typos in key names are no longer fatal; they silently leave the default in place.

**3. Surface residue stops decomposing under CENTURY.** `hru_control` now calls
`rsd_decomp` only `if (bsn_cc%cswat /= 2)`. Nothing replaces it for `cswat = 2`:
`cbn_rsd_decomp` handles the soil-layer residue `soil1%pl(:)%rsd(k)` only, and no other
routine decays `pl_mass(j)%rsd`. **From this release until `.67`, CENTURY surface residue
is removed only by tillage, harvest, burning and erosion** — it accumulates otherwise.
`.67` restores surface decomposition with the new `cbn_surfrsd_decomp` (swat-model PR #161).

**4. `cbn_rsd_decomp` — two guards and a moved clamp.** swat-model PR #152 replaces the
`.62` divide-by-zero guard (PR #90). Where `meta(k)%c ≤ 1.e-12`, decomposed N and P now go
**entirely to the structural pool** (and its lignin share), where `.62` sent them entirely to
metabolic. Between `1.e-12` and the old `1.e-9` the unguarded formula now runs again (see
`.62` for why that formula misbehaves as `meta%c` gets small). Separately, this PR moves the
`< 1.e-10` flush-to-zero of the soil residue components from *after* the decomposition
step to *before* it, so the post-decomposition residue can be left subnormal until the
next day's call. `.67` moves it back.

**5. `ero_cfactor`: `Exp` → `exp_w`.** All eight exponentials in the C-factor calculation
go through `utils`' `exp_w`, which returns 0 for arguments below −80. In single precision
`exp(−80) ≈ 1.8e-35`, so values change only where the result was already negligible (or
would have underflowed under the trap). Effectively output-neutral.

| Source | ± | Commit |
|---|---|---|
| `src/soils_test_adjust.f90` | +92 / −104 | rewrite (1) |
| `src/cbn_rsd_decomp.f90` | +28 / −23 | swat-model #152 guard; clamp moved (4) |
| `src/carbon_coef_read.f90` | +15 / −17 | keyword rename; warn on unknown keys (1, 2) |
| `src/ero_cfactor.f90` | +10 / −9 | `exp_w` (5) |
| `src/hru_control.f90` | +5 / −2 | `rsd_decomp` skipped for `cswat = 2` (3) |
| `src/soil_module.f90` | +1 / −1 | `nmbr_soil_tests` → `nmbr_soil_test_layers` |

| Reference data | ± |
|---|---|
| `refdata/Ames_sub1/carb_coefs.cbn` | +11 / −5 |

The `Ames_sub1` soil-test block is converted to the new format and expanded from two rows
to four: `soil_01-h1` gets 0–150 mm and 150–250 mm layers, `soil_03-h3` gets 0–125 mm and
125–150 mm. Both soils are used by HRUs 1 and 3, and `Ames_sub1` runs `carbon = 2`, so this
**is read** and changes those HRUs' bulk density, carbon and texture — and through them the
initial CENTURY pools.

> **Output impact:** all `cswat = 2` runs — surface residue no longer decomposes (until
> `.67`). `cswat = 2` decks with soil tests — layer values replace profile averages. Old
> decks with soil tests abort. `Ames_sub1` moves from both the code and the data. Not
> quantified in the PR.

---

### [61.0.2.63-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.63-odav) — 2026-01-28

One commit (`febcf0c`) carries every source change in this release. It reached the repo
twice on the same morning: as CSU PR #92, and as swat-model PR
[#151](https://github.com/swat-model/swatplus/pull/151) (*urgent: corrections to root
distribution, plant comm band-aid*), whose merge commit is the release tag itself. The
other CSU PR, #93, is a back-merge from swat-model that brings nothing new.

**[PR #92](https://github.com/CSU-OWSI/swatplus/pull/92)** — *corrections to  root distribution  calculations and reporting.*

**Executables** — [linux/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.63-odav/swatplus-61.0.2.63-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.63-odav/swatplus-61.0.2.63-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.63-odav/swatplus-61.0.2.63-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.63-odav/swatplus-61.0.2.63-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.63-odav/swatplus-61.0.2.63-odav-gnu-win_amd64-Rel.zip) · [windows/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.63-odav/swatplus-61.0.2.63-odav-ifx-win_amd64-Rel.zip)

(The tag commit `85c9d95` is the merge of swat-model PR #151, which carries this PR's
single commit; the links are placed here because #92 is the CSU PR whose content the
release is.)

The body says root distribution now uses "the last growing plant". **The code uses the
first.** `pl_rootfr` gains a loop over the plant community that computes the Dwyer
root-density distribution for the first plant with `gro == "y"` and then `exit`s.

What the change actually does:

1. **`pl_rootfr` writes the module-global `ipl`.** It now does
   `use hru_module, only : ihru, ipl`, uses `ipl` as its loop variable, and finishes with
   `ipl = ipl_grow` — the first growing plant, or **0 if nothing is growing**.
2. **`mgt_killop` stops using its argument.** `ipl = iplant` is commented out; after
   `call pl_rootfr` the routine kills plant `ipl` as left by `pl_rootfr`. In a
   multi-plant community the **kill operation therefore acts on the first growing plant,
   not the one the schedule named**; with no plant growing, `ipl = 0` indexes element 0
   of `pl_mass(j)%rsd`, `pcom(j)%plg`, etc. (a bounds abort under the shipped
   `-fcheck=all`). The same overwrite affects `mgt_harvtuber`, which sets
   `ipl = iplant`, then calls `pl_rootfr`, then uses `ipl` for the rest of the harvest.
3. **`pl_rootfr` is called every day** from `hru_control`, after `pl_grow`. Before, the
   per-layer root fractions `soil(j)%ly(:)%rtfr` were recomputed only at kill and tuber
   harvest, so `pl_mortality` — which sends dead roots to soil residue by `rtfr` — used a
   stale distribution. It now gets the current one (still a single distribution per HRU,
   shared by every plant).
4. **An incomplete edit.** One of the depth tests still reads plant 1:
   `if (cum_d >= pcom(jj)%plg(1)%root_dep) cum_rd = pcom(jj)%plg(ipl)%root_dep`. When the
   growing plant is not plant 1 and plant 1 is deeper-rooted, neither branch assigns
   `cum_rd` for the layers in between and the previous layer's value is reused.
5. `mgt_killop` zeroes `rtfr` in every layer after depositing the dead roots.

All of this is replaced in `.67` by swat-model PR #161, which makes `rtfr` a per-plant
array, gives `pl_rootfr` an HRU argument, restores `ipl = iplant` in `mgt_killop`, and
removes the daily call.

**Reporting.** `hru_rsdc_stat` gains two columns, `liveroot_fac` and `liveroot_tot_m`
(new `soil1%root_tot` by layer, allocated in `soils_init`). **The text file's write was
not updated to match its format**: `write (4561,10)` still uses
`10 FORMAT(A5,8I5,1X,A15,8F15.7)`, now with ten reals. On the ninth real, format reversion
returns to `A5` for a REAL item, which gfortran treats as a fatal runtime error. Any
`cswat = 2` run with `hru_rsdc_stat` enabled stops at its first write. Fixed in `.65` by
PR #97, which switches to list-directed output. `hru_plc_stat.txt` also loses its `day`
value (`time%day_mo` removed from the write) while the header keeps the column, shifting
every later column one place left; corrected in `.67` by PR #100.

| Source | ± |
|---|---|
| `src/pl_rootfr.f90` | +67 / −51 |
| `src/soil_nutcarb_write.f90` | +12 / −6 |
| `src/hru_control.f90` | +5 / −1 |
| `src/output_landscape_module.f90` | +4 / −0 |
| `src/organic_mineral_mass_module.f90` | +3 / −0 |
| `src/mgt_killop.f90` | +2 / −1 |
| `src/soils_init.f90` | +1 / −0 |

**[PR #93](https://github.com/CSU-OWSI/swatplus/pull/93)** — *Merge pull request #150 from odav/main* — body "tmp fixes, temp equation coeff".

**Executables** — Not generated specifically for this pull request, but its changes are included in the release associated with [PR #92](https://github.com/CSU-OWSI/swatplus/pull/92).

A back-merge from `swat-model/main`. Its content is swat-model PR
[#150](https://github.com/swat-model/swatplus/pull/150) (*tmp fixes, temp equation coeff*),
which is this repo's own `.61`/`.62` commits (`6e6757a`, `4983fdc`, `fd1697e`) going
upstream and coming back. **No net change.**

No reference-data changes.

> **Output impact:** any run with a `kill` or `tuber` harvest in a multi-plant community
> (the wrong plant is acted on), and any run with perennial die-off (`pl_mortality`, now
> fed a daily root distribution). `cswat = 2` runs printing `hru_rsdc_stat` abort. Not
> quantified in the PR.

---

### [61.0.2.62-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.62-odav) — 2026-01-23

Two PRs, two commits, two source files. **No executables were attached to this release.**

**[PR #89](https://github.com/CSU-OWSI/swatplus/pull/89)** — *Updates to expose tn, tx, top variables and updates to utils.f90 for better legacy compatibility*

**Executables** — None attached to this release.

**Half of the title shipped one release earlier.** The first body bullet — exposing the
`fcgd` temperature-equation coefficients `tn`, `top`, `tx` as `carb_coefs.cbn` keys — is
commit `6e6757a`, which is already contained in `.61`. The only commit this PR adds over
`.61` is `4983fdc`, the `utils.f90` change.

That change reworks the generic `table_reader` type in `utils.f90`:

- A trailing header column literally named `description` is dropped from the column count.
- A new `start_data_row_numbr` (default 3) lets a caller skip a units row between the
  header and the data; the old `skipped_rows` counter is replaced by a raw line counter
  `lrow`.
- **Rows with more fields than header columns are now accepted and truncated**; before,
  any row whose field count differed from the header was skipped with a warning. Only rows
  with *too few* fields are still skipped.

**Output-inert as shipped:** at `.62` nothing in `src/` declares a `table_reader` — the
type exists only in `utils.f90` — so none of this code runs. (Minor latent inconsistency:
`get_header_columns` lower-cases the header before testing for `description`, but
`get_num_data_lines` does not, so a `Description` header would be counted differently by
the two passes.)

| Source | ± |
|---|---|
| `src/utils.f90` | +43 / −20 |

**[PR #90](https://github.com/CSU-OWSI/swatplus/pull/90)** — *Put if statement around code in cbn_rsd_decomp.f90 to prevent divide by zero.* — body is the tail of the truncated title, "…by zero".

**Executables** — None attached to this release.

`cbn_rsd_decomp` (CENTURY, `cswat = 2` at this release) splits the N and P of decomposed
soil residue between the metabolic and structural litter pools with

```fortran
rsd_meta%n = decomp%n - soil1(j)%str(k)%c / (15. * soil1(j)%meta(k)%c)
```

which divides by zero when the layer's metabolic pool holds no carbon. The PR guards it:
when `meta(k)%c < 1.0e-9`, **all** of the decomposed N (and P) goes to the metabolic pool
and none to structural. Under the shipped `-ffpe-trap=invalid,zero,…` (applied to Release
as well as Debug at this tag) the unguarded case was a crash, so the guard changes results
only where the run previously aborted.

Two things the guard does not address, both pre-existing. The split formula does not solve
the system its own comment states (`ntot = nmeta + nstr`, `nmeta = 15·nstr·cmeta/cstr`,
whose solution is `nmeta = ntot·15·cmeta/(cstr + 15·cmeta)`): it subtracts the
dimensionless ratio `cstr/(15·cmeta)` from a mass, which can drive `rsd_meta%n` negative and
grows without bound as `meta%c` approaches the threshold. And the P line reuses the C:N
factor. The guard is replaced two releases later by a different one from swat-model PR #152
(`.64`), which sends the N/P to the *structural* pool instead.

| Source | ± |
|---|---|
| `src/cbn_rsd_decomp.f90` | +10 / −3 |

No reference-data changes.

> **Output impact:** none for completed runs. #89's code is unreachable; #90 changes only
> `cswat = 2` layer-days that previously divided by zero (a trap abort under the shipped
> gfortran flags).

*Also in this interval:* a nested merge of swat-model PR
[#149](https://github.com/swat-model/swatplus/pull/149) (*reverting missing static link*)
came in with #89's branch; it touches no `src/` or `refdata/` file.

---

### [61.0.2.61-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.61-odav) — 2026-01-21

A three-month interval (`.60` shipped 2025-10-14) and the largest release in this part of the
history: 83 non-merge commits, 381 source files (+5,326 / −6,148), and the move of the
reference data from `data/` to `refdata/`. Diffed against `.60`; the `.60.1`/`.60.2` hotfixes
were cut later from `.60` and are not in this release. Numbering: CENTURY is
`bsn_cc%cswat == 2` throughout.

The thirteen CSU-OWSI PRs in the release body are mostly Codespaces, documentation and CMake
work. **Most of the model change arrived through swat-model/swatplus PRs** that reached this
repository's `main` either directly or via the `odav/main` mirror: swat-model
[#130](https://github.com/swat-model/swatplus/pull/130),
[#133](https://github.com/swat-model/swatplus/pull/133),
[#135](https://github.com/swat-model/swatplus/pull/135),
[#136](https://github.com/swat-model/swatplus/pull/136),
[#137](https://github.com/swat-model/swatplus/pull/137),
[#139](https://github.com/swat-model/swatplus/pull/139),
[#140](https://github.com/swat-model/swatplus/pull/140),
[#141](https://github.com/swat-model/swatplus/pull/141),
[#143](https://github.com/swat-model/swatplus/pull/143),
[#145](https://github.com/swat-model/swatplus/pull/145),
[#146](https://github.com/swat-model/swatplus/pull/146) and
[#147](https://github.com/swat-model/swatplus/pull/147). #130, #141, #146 and #147 are
`odav/main` → swat-model PRs, i.e. CSU work travelling upstream, and carry the same commits as
CSU PRs #76–#83 and #86–#87. **The single most consequential change — per-plant residue
tracking, swat-model #145 — is in no CSU PR at all**, and it shipped four defects (below).

**[PR #76](https://github.com/CSU-OWSI/swatplus/pull/76)** — *Added underflow checks in bsn_prm_default.f90, pl_pup.f90, sq_surfst.f90, stor_surfstor.f90 and removed debug print statement* — **body empty.**

**Executables** — Not generated specifically for this pull request, but its changes are included in the release associated with [PR #88](https://github.com/CSU-OWSI/swatplus/pull/88).

`exp` → `exp_w` (the `utils` wrapper that returns 0 below the underflow range) in
`basin_prm_default` and `pl_pup`; in `sq_surfst` and `stor_surfstor` the subdaily surface
storage is clamped with `Max(1.e-9, …)` and then set to 0 if it equals `1.e-9`. Output-neutral
apart from flushing values ≤ 1e-9 to zero.

**[PR #77](https://github.com/CSU-OWSI/swatplus/pull/77)** — *classroom example of code change and push.* / **[PR #78](https://github.com/CSU-OWSI/swatplus/pull/78)** — *Revert "classroom example of code change and push."*

**Executables** — Not generated for these pull requests, which change no `src/` or `refdata/` files on net; the release for this interval is associated with [PR #88](https://github.com/CSU-OWSI/swatplus/pull/88).

#77 added `print*, "hello my name is frank"; stop` to `actions.f90`; #78 reverts it. Net zero
(verified: the string is absent at the tag).

**[PR #79](https://github.com/CSU-OWSI/swatplus/pull/79)** — *Changes from Natalja's pull request plus changes that needed to be reverted back to original code.*

**Executables** — Not generated specifically for this pull request, but its changes are included in the release associated with [PR #88](https://github.com/CSU-OWSI/swatplus/pull/88).

Natalja Čerkasová's water-allocation rewrite plus Jaehak Jeong's Green-Ampt fix and channel
changes (the same commits reach swat-model as #130), and two CSU tillage edits. Covered by
theme below. The CSU tillage edits: `mgt_newtillmix` uses the `till_eff_days` input instead of
a hard-coded 30 (output-neutral at the default of 30), and **rock fraction is no longer mixed
during biological mixing** — only tillage moves `rock` now.

**[PR #80](https://github.com/CSU-OWSI/swatplus/pull/80)** — *Changes .devcontainer files to improve loading of codespaces.* — **body empty. Also carries a fixture change and a swat-model fix the title does not mention.**

**Executables** — Not generated specifically for this pull request, but its changes are included in the release associated with [PR #88](https://github.com/CSU-OWSI/swatplus/pull/88).

Besides the devcontainer work: `Ames_sub1/parameters.bsn` `sw_init` (`bsn_prm%ffcb`) 0.0 →
0.5, and Jeff Arnold's `hyd_connect`/`actions` commit (swat-model #133).

**[PR #81](https://github.com/CSU-OWSI/swatplus/pull/81)** — *Updated codespace vscode configuration* — **this PR renames `data/` to `refdata/`** (its body says so; the title does not).

**Executables** — Not generated specifically for this pull request, but its changes are included in the release associated with [PR #88](https://github.com/CSU-OWSI/swatplus/pull/88).

See *Reference data* below.

**[PR #82](https://github.com/CSU-OWSI/swatplus/pull/82)** — *Codespace VSCode Documentation and CMakePresets changes to build release versions.*

**Executables** — Not generated for this pull request, which changes no `src/` or `refdata/` files; the release for this interval is associated with [PR #88](https://github.com/CSU-OWSI/swatplus/pull/88).

**[PR #83](https://github.com/CSU-OWSI/swatplus/pull/83)** — *Updated select compiler png file for VSCode documentation.* — **body empty. The title omits a source change.**

**Executables** — Not generated specifically for this pull request, but its changes are included in the release associated with [PR #88](https://github.com/CSU-OWSI/swatplus/pull/88).

Commit `fd3d90f` adds a `residue_partition_fracs` component (`meta_frac` 0.85, `str_frac`
0.15, `lig_frac` 0.12) to the `plant_db` type and initializes per-plant residue from it in
`plant_init`. `plant_parm_read` reads each `plants.plt` row with a list-directed
`read (104,*) pldb(ic)`, so the three new reals are taken from whatever follows the 53 existing
columns — **the free-text `description` column**. For the shipped `plants.plt` that read fails
on every row (a word such as `alfalfa` is not a real); `iostat` is positive, and the loop only
exits on `eof < 0`, so the error is silently ignored and the type defaults stay in force. In
practice the per-plant fractions are therefore never read from input at this release; a user
who appends three numbers to a row will have them used. (Reasoned from the code; not run.)

**[PR #84](https://github.com/CSU-OWSI/swatplus/pull/84)** — *get latest* / **[PR #85](https://github.com/CSU-OWSI/swatplus/pull/85)** — *get changes from main* — **bodies empty.** Syncs from `swat-model/main`.

**Executables** — Not generated specifically for these pull requests, but their changes are included in the release associated with [PR #88](https://github.com/CSU-OWSI/swatplus/pull/88).

#84 brings swat-model #135, #137 and #139 and Celray Chawanda's print-control commits; #85
brings #136 and #140. Covered by theme below.

**[PR #86](https://github.com/CSU-OWSI/swatplus/pull/86)** — *CMakeList.txt modifications to detect Arch based systems so that the static is not set in link_libraries*

**Executables** — Not generated for this pull request, which changes no `src/` or `refdata/` files; the release for this interval is associated with [PR #88](https://github.com/CSU-OWSI/swatplus/pull/88).

**[PR #87](https://github.com/CSU-OWSI/swatplus/pull/87)** — *Add table_reader type and methods to utils.f90*

**Executables** — Not generated specifically for this pull request, but its changes are included in the release associated with [PR #88](https://github.com/CSU-OWSI/swatplus/pull/88).

`utils.f90` +797: a `table_reader` type for header-keyed table files. **No routine calls it**
at this tag; output-neutral. The CMake half is build-only.

**[PR #88](https://github.com/CSU-OWSI/swatplus/pull/88)** — *Exposed tn, tx, top temperature equation coefficieants and minor chan…* — body: "…ges/corrections to comments in CMakeList.txt file."

**Executables** — [linux/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.61-odav/swatplus-61.0.2.61-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.61-odav/swatplus-61.0.2.61-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.61-odav/swatplus-61.0.2.61-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.61-odav/swatplus-61.0.2.61-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.61-odav/swatplus-61.0.2.61-odav-gnu-win_amd64-Rel.zip) · [windows/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.61-odav/swatplus-61.0.2.61-odav-ifx-win_amd64-Rel.zip)

The CENTURY temperature factor `fcgd` (used by `cbn_zhang2` as `org_con%cdg`, only for layers
above 0 °C) had `tn = −5`, `top = 35`, `tx = 50` hard-coded. They become `org_con%tn/top/tx`
with the same defaults, and `carbon_coef_read` accepts `tn`, `top`, `tx` keys in
`carb_coefs.cbn`. With the defaults this is output-neutral. **But the same commit adds
`tn −0.5` to `Ames_sub1/carb_coefs.cbn`** — a tenth of the code default. Whether −0.5 is
intended or a slip for −5 is not stated anywhere; it persists in every later `refdata` deck
(`IA-Clayton_Test_Case` and `carbon.bsn` included) through `.106`. Its effect on the factor,
and on the combined factor `cs ∝ sqrt(cdg)`:

| Soil T (°C) | 2 | 5 | 10 | 15 | 20 | 30 |
|---|---|---|---|---|---|---|
| `fcgd`, tn = −0.5 ÷ tn = −5 | 0.20 | 0.49 | 0.77 | 0.89 | 0.95 | 1.00 |
| `cs`, same ratio | 0.44 | 0.70 | 0.88 | 0.95 | 0.98 | 1.00 |

So `Ames_sub1` CENTURY decomposition slows by up to half in cool soil from this release on.

#### The swat-model sync, by theme

**1. Per-plant residue (swat-model #145, Jeff Arnold, commit `72206bc`).** The single
`soil1(j)%rsd(ly)` array — where layer 1 was the *surface* residue — is replaced by
`pl_mass(j)%rsd(ipl)` (surface residue, per plant) and `soil1(j)%pl(ipl)%rsd(ly)` (soil-layer
residue, per plant). `rsd_decomp` becomes surface-only and is now called every day for every
`cswat`; soil-layer residue decays in `nut_nminrl` (`cswat=0`) or `cbn_rsd_decomp`
(`cswat=2`) with each plant's own `pldb%rsdco_pl` instead of the community-average
`rsdco_plcom`. Twenty-odd routines (harvest, kill, dormancy, senescence, burn, fertilizer,
output) are re-pointed. Four defects shipped with it:

- **`nut_nminrl` (`cswat=0`) lost the line that computes `decomp`.** It goes straight to
  `soil1(j)%pl(ipl)%rsd(k) = soil1(j)%pl(ipl)%rsd(k) - decomp`, where `decomp` is a module
  variable (`organic_mineral_mass_module`) still holding whatever `rsd_decomp` last left in it —
  the last plant's *surface* decomposition, or a stale value from another HRU or day. The
  mineral additions (`no3 += .8·decomp%n`, `hact%n += .2·decomp%n`, and P likewise) sit outside
  the plant loop, so that one surface amount is credited to nitrate **once per unfrozen layer
  every day**, even on a fallow HRU with no plants — on top of the credit `rsd_decomp` already
  gave layer 1. The soil-layer residue pools are debited by the same stale amount and clamped
  at zero. Nitrogen and phosphorus are created, and incorporated residue does not decay at its
  own rate. **Fixed in `.65`** by Liang-Jun Zhu (`ba62c23`, "decomp is a temporary variable
  that must be assigned").
- **Tillage copies surface residue into the soil without removing it.** In `mgt_newtillmix`
  the mixing term became `mix_org%rsd(ipl) += frac_mixed * pl_mass(jj)%rsd(ipl)` — the surface
  pool — inside the per-layer loop, and `pl_mass%rsd` is never debited (no tillage path writes
  it). Each operation adds `Σ frac_mixed` × surface residue to the soil-layer pools while the
  mixed share of the soil residue itself is dropped, and residue cover stays on the surface
  after ploughing. Under `cswat=2` the daily biological-mixing call (`bmix_eff`, default 0.2)
  runs the same code on every day the mixing depth is unfrozen and outside the post-tillage
  window. The line survives in the `cswat=0` routine (`mgt_newtillmix_cswat0`) through `.95`
  and is gone at `.100`.
- **`cswat=2` surface residue no longer enters the CENTURY pools.** Before, `cbn_rsd_decomp`
  looped `k = 1, nly` over `soil1%rsd(k)`, so surface residue (`k=1`) went to `meta`/`str`/`lig`.
  Now surface residue is handled only by the EPIC-style `rsd_decomp`, which sends 80% of its N
  to nitrate and 20% to the static `hact` pool, and whose carbon is simply booked as
  `rsd_surfdecay_c` — it never reaches `meta`/`str`/`lig`. **Fixed in `.67`**, where
  `cbn_surfrsd_decomp` appears and `rsd_decomp` moves inside the `cswat == 0` block.
- **`cbn_rsd_decomp`'s new N/P split is dimensionally wrong.** The comment says "solve
  ntot = nmeta + nstr & nmet = 15·nstr·cmet/cstr", but the code is
  `rsd_meta%n = decomp%n − soil1%str(k)%c / (15. · soil1%meta(k)%c)` — kg N minus a ratio of
  *pool stocks* — so the structural share of N equals `str%c/(15·meta%c)` regardless of how
  much residue decayed, and the metabolic share can go negative. The P line reuses the same
  carbon ratio. Total N is conserved; its split is not meaningful. The formula was later copied
  into `cbn_rsd_transfer` and the surface routines and leaves the live CENTURY path at `.79`.
  `ipl` and `idp` are also declared `real` and used as loop variable and subscript.

`nut_orgnc2` (CENTURY sediment-bound C/N loss) was re-pointed at the new arrays with two slips:
the residue-N line inside the plant loop reads `pl_mass(j)%rsd(1)%n` for every `ipl`, so plant
1's residue N is multiplied by `xx1` `npl` times and other plants' not at all (until `.97`);
and the `* X1` sediment-loss lines for layer-1 `meta`, `str` and `lig` carbon were dropped
while `TOT`, the base of the reported loss `YOC`, still includes `meta` and `str`. Those lines
do not reappear at `.100` or `.106` (I did not check whether a restructured form erodes them).

Two `hru_control` changes in the same commit move `cswat=0` output in their own right:
**`nut_nitvol` was being called twice a day under `cswat=0`** (inside the `cswat == 0` block
and again unconditionally); the inner call is commented out, halving daily
nitrification/volatilization for `cswat=0` from this release. The commit also adds
water-allocation recall support (`recall_read` moved ahead of `exco_db_read` in `main`) and
renames the `irr_dmd_*` HRU fields to `irr_trn_*`.

**2. Water allocation rewrite (Natalja Čerkasová; CSU #79 = swat-model #130; extended by
#145).** `water_allocation_read` replaces the demand (`dmd`) section of the `.wro` file with a
transfer (`trn`) section, and `main` now reads seven new hard-wired files — `om_treat.wal`,
`om_use.wal`, `om_osrc.wal`, `water_treat.wal`, `water_use.wal`, `water_tower.wal`,
`water_pipe.wal` (`outside_src.wal` has a reader whose call is commented out). Output moves from
`water_allocation_output` (deleted) to per-transfer/treatment/use writers
(`wallo_allo_output`, `wallo_trn_output`, `wallo_treat_output`, `wallo_use_output`).
**A deck-level compatibility break for anyone using water allocation**: a `.60`
`water_allocation.wro` does not match the new reader. Manure-allocation object names change in
the same series.

**3. Hydrology and channels (via #130 / #79).** `sq_greenampt` (subdaily Green-Ampt, Jaehak
Jeong): the curve number is updated within the day from the running infiltration, cumulative
infiltration uses the previous step, arrays are re-dimensioned `0:step+1`, and the rainfall
test `Sum(w%ts) > -12.` (always true) becomes `> 12.`. Moves output for subdaily runs only.
`sd_channel_sediment3`: floodplain area `4.3·chw^1.12·chl` → `3·chw·chl`, the duration scaling
`0.000087·(A/100)^−0.0817` → `0.0001·(A/100)^−0.0858`, meander arc length
`0.2·arc_len_fr·chl` → `0.25·chl` (the `arc_len_fr` input is no longer used), and the lines
that zeroed bed erosion just after computing it (`ebtm_m = 0`, `ebtm_t = 0`) are removed, so
channel-bed erosion now contributes `wash_bed_fr · ebtm_t` to sediment (at `.60` it was computed and then discarded).
Moves channel sediment and morphology for every `sd_ch` channel. Wetland initialization and storage checks also change.

**4. Rice paddy (swat-model #140).** `mgt_sched`, `actions`, `res_hydro`, `res_weir_release`,
`swr_satexcess` gain paddy management. Also adds a debug `write(100100,…)` for paddy HRUs in
`hru_control` whose `open` in `main` is commented out, so paddy runs leave a `fort.100100`.

**5. Output directory (swat-model #139, Celray Chawanda).** An optional line after the weather
paths in `file.cio` sets an output directory; 634 `open` sites become
`call open_output_file(...)` (`output_path_module`, new). Backward-compatible: absent line →
current directory. Only `erosion.txt` in `main` is still opened directly. `checker.out` moves
from `wb_check` (deleted; it ran only when `wb_hru%a = y`) to `proc_hru` and is now always
written. Related Celray commits make `crop_yld` output honour `print.prt` and remove the
`fort.7777` debug write.

**6. Cleanup (swat-model #137 and the squash `bd18ad4` "Pr 107 (#108)", Nathan Sammons / Taci
Ugraskan).** `external` declarations, `end subroutine name`, removal of unused locals across
~320 files, splitting stacked routines into their own files (`se_reactions_soil`,
`se_reactions_aquifer`, `wq_k2m` out of `cs_rctn_*` and `wq_semianalyt`), and deletion of 38
files. I checked that the deleted routines were uncalled at `.60` except `treat_read_om`,
`water_allocation_output` and `wb_check`, which are replaced as above (`gwflow_fpln` was called
only from the also-deleted `sd_channel_control`). I did not verify all ~320 edited files line by
line for neutrality.

**7. Small fixes.** `cal_parm_select`: the `perco` guard `> 1.e-9` → `> 1.e-6` (swat-model
#135) — values in (1e-9, 1e-6] made `log(-log(perco − 1e-6))` take the log of a non-positive
number; they now give `perco_lim = 0`. `nut_solp`: `exp` → `exp_w` (swat-model #143).
`proc_bsn`: `area_calc.out` record length 8,000 → 80,000 (swat-model #136). `hyd_connect` and
`actions` (swat-model #133): multiple inflow objects to routing units; aquifer irrigation skips
constituents when none are simulated.

#### Source changes, largest files

| Source | ± | Theme |
|---|---|---|
| `src/sd_channel_control.f90` (deleted) | −846 | 6 — dead code |
| `src/utils.f90` | +797 / −1 | CSU #87 — `table_reader`, unused |
| `src/output_landscape_init.f90` | +210 / −206 | 5 — `open_output_file` |
| `src/water_allocation_module.f90` | +141 / −78 | 2 |
| `src/wallo_control.f90` | +152 / −90 | 2 |
| `src/water_allocation_read.f90` | +128 / −108 | 2 — `.wro` format change |
| `src/output_path_module.f90` (new) | +168 | 5 |
| `src/wallo_allo_output.f90`, `wallo_trn_output.f90` (new) | +124 each | 2 |
| `src/mgt_sched.f90` | +88 / −44 | 1, 4 |
| `src/cbn_rsd_decomp.f90` | +83 / −75 | 1 |
| `src/sq_greenampt.f90` | +74 / −72 | 3 |
| `src/actions.f90` | +75 / −41 | 1, 2, 4 |
| `src/nut_nminrl.f90` | +35 / −44 | 1 — missing `decomp` |
| `src/rsd_decomp.f90` | +33 / −32 | 1 |
| `src/sd_channel_sediment3.f90` | +40 / −50 | 3 |
| `src/plant_init.f90` | +41 / −31 | 1, CSU #83 |
| `src/mgt_newtillmix.f90` | +20 / −6 | 1, CSU #79 |
| `src/hru_control.f90` | +23 / −9 | 1 — `nut_nitvol` double call removed |
| `src/nut_orgnc2.f90` | +10 / −8 | 1 |
| `src/carbon_coef_read.f90`, `carbon_module.f90`, `fcgd.f90` | +10/−3, +4/−0, +10/−7 | CSU #88 |
| 361 other files | | |
| **Total (381 files; 17 added, 38 deleted, 4 renamed)** | **+5,326 / −6,148** | |

#### Reference data: `data/` → `refdata/`

**This is the release in which `data/` becomes `refdata/`** — commit `f11a717`, *renamed data
folder to refdata* (fgeter, 2025-11-21), merged in CSU PR #81 on 2025-12-02 and sent upstream as
swat-model #141.

**The "240-file deletion" is that rename seen without rename detection.** `git diff --stat`
without `-M` reports all 240 files under `data/` deleted and 237 added under `refdata/`. With
`-M`:

- **237 files renamed** — 121 under `Ames_sub1`, 116 under `Osu_1hru` — 235 of them
  byte-identical. Note that this includes dozens of checked-in *model outputs* (`basin_*.txt`,
  `hru_*.txt`, `*.out`, even `fort.7777` and `fort.2222`), which travel along; most are deleted
  in `.97`.
- **3 files genuinely deleted** (commit `37bbabe`, *Deleted input data out of workspace root*):
  `data/hru-data.hru` (14 lines), `data/landuse.lum` (24) and `data/management.sch` (4,321).
  They were loose files at the `data/` root, not a deck (no `file.cio`), uploaded by Taci
  Ugraskan on 2025-06-27 (`3a74608`, "Add files via upload"). `management.sch` is identical to
  `Ames_sub1/management.sch`; the other two are an older variant of Ames_sub1's (untested
  `soil_01`/`soil_03` instead of `soil_01-h1`/`soil_03-h3`, and three distinct land uses
  `cosy_lum`/`cosy_lum2`/`cosy_lum3`). Nothing referenced them. These three account for the
  −4,359 of the −4,360 `refdata` lines.
- **2 renamed files also edited:**

| Reference data | ± | Input? |
|---|---|---|
| `refdata/Ames_sub1/carb_coefs.cbn` | +5 / −0 | **Yes** — `tn −0.5`, `top 35.0`, `tx 50.0` (CSU #88); `tn` differs from the code default −5 (see #88) |
| `refdata/Ames_sub1/parameters.bsn` | +1 / −1 | **Yes** — `sw_init` (`bsn_prm%ffcb`) 0.0 → 0.5 (CSU #80) |

`sw_init = 0` meant `hydro_init` derived the initial fraction of field capacity from annual
precipitation, `pcp/(pcp + exp(9.043 − 0.002135·pcp))`; 0.5 fixes it at half of field capacity.
That moves `Ames_sub1`'s initial soil water and therefore early-run hydrology and anything
driven by it.

Two tooling consequences: `CMakeLists.txt` still sets the ctest `ref_dir` to
`${PROJECT_SOURCE_DIR}/data`, so the CTest regression is broken from this release; and the
Codespaces `devcontainer.json`/`launch.json` now copy `refdata/Ames_sub1` into a gitignored
`workdata/`. (Other paths: devcontainer, `.vscode`, CMake/CMakePresets, `doc/` and PNGs —
+462 / −625, plus a stray `basin_print_codes_read copy.f90` deleted from the repo root.)

> **Output impact:** broad, and not quantified by any PR.
> **`cswat=0` (all users):** `nut_nitvol` runs once a day instead of twice; soil-layer residue
> decomposition uses a stale `decomp` that credits surface-residue N and P to every unfrozen
> layer daily (fabrication; fixed `.65`); tillage copies surface residue into the soil without
> removing it from the surface (persists to `.95`); per-plant decay rates replace the community
> average. **`cswat=2`:** surface residue bypasses the CENTURY pools (fixed `.67`); the daily
> biomix copies surface residue into the soil; the residue N/P split is meaningless (to `.79`);
> sediment-bound N and C loss is mis-indexed. **All `sd_ch` channels:** new floodplain,
> duration and meander coefficients, and bed erosion switched on. **Subdaily runs:**
> Green-Ampt rework. **`Ames_sub1`:** `sw_init` 0 → 0.5 and CENTURY `tn` −5 → −0.5.
> **Compatibility break:** water-allocation decks (`.wro` format and seven new `.wal` files).
> `.61` is a poor baseline for any comparison; for `cswat=0` the first release without the
> `nut_nminrl` defect is `.65`.

---

### [61.0.2.60.2-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.60.2-odav) — 2026-03-23

Second release from the `60b` hotfix branch (see `.60.1`), three hours after the first.

**[PR #113](https://github.com/CSU-OWSI/swatplus/pull/113)** — *fixed error in soil_test_adjust* — **body empty.**

**Executables** — [linux/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.60.2-odav/swatplus-61.0.2.60.2-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.60.2-odav/swatplus-61.0.2.60.2-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.60.2-odav/swatplus-61.0.2.60.2-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.60.2-odav/swatplus-61.0.2.60.2-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.60.2-odav/swatplus-61.0.2.60.2-odav-gnu-win_amd64-Rel.zip) · [windows/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.60.2-odav/swatplus-61.0.2.60.2-odav-ifx-win_amd64-Rel.zip)

Two commits; the title covers only one of them.

**1. `soils_test_adjust` — carbon scaled against sand.** The routine rescales each layer's
`cbn` so that the bulk-density-weighted mean down to the test depth matches the measured soil
test (read from the `soil_test` rows of `carb_coefs.cbn` at this version). The carbon
accumulator was built from the wrong variable:

```fortran
- sum_cbn = sum_sand + ltxbd * sol(isol)%phys(i)%sand
+ sum_cbn = sum_cbn  + ltxbd * sol(isol)%phys(i)%cbn
```

Because `sum_sand` is the running sand sum *before* the current layer, `sum_cbn` ends the loop
equal to the weighted **sand** sum, and the adjustment factor became
`test_cbn / weighted_mean_sand`. Every layer above the test depth had its carbon multiplied by
that — a reduction of roughly an order of magnitude or more for any ordinary soil. The
defect had been there since `soil_test_adjust` was split out of `soils_init` (`fbde4a1`,
2025-08-12).

It hit the shipped fixture. `data/Ames_sub1/carb_coefs.cbn` carries two soil tests (150 mm),
and `hru-data.hru` assigns those soils to HRU 1 (`soil_01-h1`) and HRU 3 (`soil_03-h3`). Worked
from the `.60` inputs (top two layers, 50 and 150 mm, both 45% sand):

| Soil | Test C % | Layer C % in `soils.sol` | Buggy factor | Fixed factor | Layers after, buggy → fixed |
|---|---|---|---|---|---|
| `soil_01-h1` | 4.0 | 1.98 / 1.33 | 4.0/45 = 0.089 | 4.0/1.53 = 2.61 | 0.18 / 0.12 → 5.17 / 3.48 |
| `soil_03-h3` | 3.0 | 4.20 / 2.85 | 3.0/45 = 0.067 | 3.0/3.29 = 0.91 | 0.28 / 0.19 → 3.83 / 2.60 |

So under `.60` the two tested HRUs started with 3–7% of the intended topsoil carbon, and since
`soil_nutcarb_init` builds every pool from `cbn`, all their organic C, N and P pools were
correspondingly small. (Bulk density is adjusted first, but it scales both layers by the same
factor and drops out of the ratio.)

**2. Begin-of-sim `carbon` column back to percent.** In `hru_begsim_soil_prop` the column
switches from `soil1%tot(ly)%c` (kg C/ha, introduced in `.60`) to `soil%phys(ly)%cbn` (%).
The end-of-sim file is **not** changed and still writes kg C/ha, so from here on the two
soil-property files carry the same `carbon` header in different units.

**Reached `main`?**

- *The `sum_cbn` fix:* yes, independently and earlier. `main` inherited the defect through
  `.63` (the file is renamed `soils_test_adjust.f90` at `.61`); `soils_test_adjust` was
  rewritten in four commits of 2026-01-28/29 (`82cc000` … `16294b2`, fgeter) and the
  sand-for-carbon line is absent from `.64` (2026-01-30) on. I did not re-verify the rewritten
  weighting.
- *The begin-of-sim column:* yes, at `.75`, via commit `f729d80` of the same day (2026-03-23),
  whose message — *changes to the calculation of zz* — does not mention it. The end-of-sim
  column is still kg C/ha at `.100`.

| Source | ± |
|---|---|
| `src/soil_nutcarb_write.f90` | +2 / −2 |
| `src/soil_test_adjust.f90` | +1 / −1 |

No reference-data changes.

> **Output impact:** any deck, under any `cswat`, with `soil_test` rows in `carb_coefs.cbn` (read unconditionally by `proc_bsn`) — including the
> shipped `Ames_sub1` (HRUs 1 and 3) — gets topsoil carbon about 14–29× higher than under `.60`
> (the factors above), and every soil organic pool built from it. Not quantified in the PR.
> Users on `main` already had this fix from `.64`.

---

### [61.0.2.60.1-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.60.1-odav) — 2026-03-23

> **Hotfix branch.** `.60.1` and `.60.2` were built from branch `60b`, cut from the `.60` tag
> commit (`b9a1c57`) five months after `.60` shipped, and published on 2026-03-23 — between
> `.74` (03-18) and `.75` (03-27) on `main`. **Neither hotfix merge is an ancestor of any later
> tag**; `60b` was never merged back. `.61` is therefore diffed against `.60`, not `.60.2`. Each
> fix's fate on `main` is traced below. Numbering: CENTURY is `cswat == 2` on this branch.

**[PR #112](https://github.com/CSU-OWSI/swatplus/pull/112)** — *fixed soil organic matter initialization logic* — body: "Refactored soil organic pool initialization to use total mass variable for calculations."

**Executables** — [linux/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.60.1-odav/swatplus-61.0.2.60.1-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.60.1-odav/swatplus-61.0.2.60.1-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.60.1-odav/swatplus-61.0.2.60.1-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.60.1-odav/swatplus-61.0.2.60.1-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.60.1-odav/swatplus-61.0.2.60.1-odav-gnu-win_amd64-Rel.zip) · [windows/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.60.1-odav/swatplus-61.0.2.60.1-odav-ifx-win_amd64-Rel.zip)

One commit, in `soil_nutcarb_init`. `soil1%tot(ly)%m` — the mass of the layer's organic pool —
was set to the mass of the **whole soil layer**:

```fortran
- soil1(ihru)%tot(ly)%m = 10000. * soil(ihru)%phys(ly)%thick * soil(ihru)%phys(ly)%bd
- soil1(ihru)%tot(ly)%c = soil1(ihru)%tot(ly)%m * soil1(ihru)%cbn(ly) / 100.
+ tot_mass = 10000. * soil(ihru)%phys(ly)%thick * soil(ihru)%phys(ly)%bd
+ soil1(ihru)%tot(ly)%m = tot_mass * (soil1(ihru)%cbn(ly) / 100.) / 0.58   ! SOM = C / 0.58
+ soil1(ihru)%tot(ly)%c = tot_mass * (soil1(ihru)%cbn(ly) / 100.)
```

`tot%c` is unchanged. Every humus pool's `%m` is a fraction of `tot%m` (`hact`/`hsta` under
`cswat=0`; `hp`/`hs`/`microb` under `cswat=2`), so all of them were too large by a factor of
`0.58 / (cbn/100)` — about 29× at 2% organic carbon.

**Does it move output?** As far as the code at `.60` shows, no. A search of `src/` for any
read of `%m` on `tot`, `hs`, `hp`, `microb`, `hact` or `hsta` outside `soil_nutcarb_init`
finds only `mgt_newtillmix_wet` (which mixes `tot%m` into itself) and commented-out lines;
`cbn_zhang2` reads `%m` only on `str`, `meta` and `lig`. No output routine prints these masses.
The fix corrects bookkeeping that nothing downstream consumed. The one place the old
whole-soil `tot%m` *was* used — the `.59` end-of-sim `carbon` column, `tot%c/tot%m*100` — had
already been replaced by `.60`.

**Reached `main`?** Yes, independently and earlier: the identical lines arrive in `.67`
(2026-02-18) in commit `3e18acf`, *Integrate CENTURY residue/N updates and root-fraction
tracking changes* (arnoldjjms, 2026-02-17), and are present at every later tag through `.106`.

| Source | ± |
|---|---|
| `src/soil_nutcarb_init.f90` | +8 / −3 |

No reference-data changes.

> **Output impact:** none found. Corrects organic-pool *mass* fields that no rate equation or
> output read at this release.

---

### [61.0.2.60-odav](https://github.com/CSU-OWSI/swatplus/releases/tag/61.0.2.60-odav) — 2025-10-14

**[PR #75](https://github.com/CSU-OWSI/swatplus/pull/75)** — *Added an output file that has the calculated soil property values before the actual daily simulation begins.* — **body empty.**

**Executables** — [linux/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.60-odav/swatplus-61.0.2.60-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.60-odav/swatplus-61.0.2.60-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.60-odav/swatplus-61.0.2.60-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.60-odav/swatplus-61.0.2.60-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.60-odav/swatplus-61.0.2.60-odav-gnu-win_amd64-Rel.zip) · [windows/ifx](https://github.com/CSU-OWSI/swatplus/releases/download/61.0.2.60-odav/swatplus-61.0.2.60-odav-ifx-win_amd64-Rel.zip)

Three commits, all output-side. Numbering note: at this release CENTURY is
`bsn_cc%cswat == 2` (`codes.bsn carbon = 2`), and every `cswat` below is in that numbering.
`data/` has not yet been renamed `refdata/`.

**What the code does.** Nothing in this release changes model state; it changes *which*
soil-property and carbon output rows are written, and what one column means.

1. **New file `hru_begsim_soil_prop.txt` / `.csv`** (units 4586/4587). Opened in
   `output_landscape_init` when `cswat == 2` and any `cb_hru` print flag is not `n`, and
   written immediately via `soil_nutcarb_write(" b")`. `proc_open` runs after
   `soil_nutcarb_init` and `proc_cal` in `main`, so the rows show the soil after
   soil-test adjustment and calibration — the stated purpose. It reuses the end-of-simulation
   header.
2. **End-of-simulation trigger widened, and the old end-of-sim rows dropped.** `hru_output`
   used to call `soil_nutcarb_write(" a")` only when `cb_hru%a == "y"`. That call went through
   the full routine, so it also wrote an `endsim` row to every HRU carbon file
   (`hru_plc_stat`, `hru_cbn_lyr`, the C-pool files, …) as well as `hru_endsim_soil_prop`. The
   new call `soil_nutcarb_write(" e")` fires when *any* `cb_hru` flag is not `n`, and takes a
   new early-return branch that writes **only** `hru_endsim_soil_prop`. The `endsim` rows in
   the other carbon files are gone.
3. **The `carbon` column changes meaning.** In both soil-property files the column under the
   header `carbon` changes from `tot%c / tot%m * 100` (percent, valid only because `tot%m` was
   then whole-soil mass) to `soil1%tot(ly)%c` — **kg C/ha**. The header string is unchanged and
   carries no unit, so a script reading the end-of-sim file across this release silently gets a
   different quantity. See `.60.2` for the begin-of-sim column being switched back to percent
   (and `.75` for the same on `main`), which leaves the two files in *different* units.
4. **Soil-water column in `hru_cpool_stat.csv` fixed.** The layer value was
   `(st + wp) / thick`, adding `wp` (already mm/mm, `soil_module.f90:51`) to `st` (mm) before
   dividing; it is now `soil%phys(ly)%tot_sw`, computed daily in `hru_control` as
   `st/thick + wp`. The old value was in effect `st/thick` and under-reported by about `wp`.
   Only the CSV layer rows carried this column.

A latent quirk carried over, not introduced: `hru_output` calls `soil_nutcarb_write(" e")`
regardless of `cswat`, but unit 4584 is only opened when `cswat == 2`. A `cswat = 0` run with a
`cb_hru` flag set writes the end-of-sim rows to a stray `fort.4584` (and `fort.4585`). Before
this release that needed `cb_hru%a == "y"`; it now needs any flag.

| Source | ± | Role |
|---|---|---|
| `src/soil_nutcarb_write.f90` | +291 / −264 | `" b"`/`" e"` early-return branch; column change; `tot_sw` |
| `src/output_landscape_init.f90` | +23 / −1 | Opens begin-of-sim files and writes them; widened gate on end-of-sim open |
| `src/hru_output.f90` | +5 / −3 | End-of-sim call on any `cb_hru` flag |

Most of the +291/−264 in `soil_nutcarb_write.f90` is re-indentation from wrapping the old body
in the new `else` branch; with whitespace ignored it is +49 / −22.

No reference-data changes.

> **Output impact:** no simulated quantity changes. Output *files* change for `cswat=2` runs
> with any `cb_hru` flag: a new begin-of-sim file, `endsim` rows removed from the HRU carbon
> files, and the soil-property `carbon` column switched from percent to kg C/ha.

---

## 5. Appendix — verification record

**Commit attribution.** Every non-merge commit in `<prev tag>..<tag>` was assigned to a PR —
CSU-OWSI or swat-model — or listed as a direct commit. `.61` is counted against `.60`, and
`.60.1`/`.60.2` against their own parents on the `60b` branch. Per release, range total / attributed:

```
.60     3/3     .67    7/7     .75   14/14     .83    2/2      .92    5/5     .100   2/2
.60.1   1/1     .68    4/4     .76    2/2      .84   48/44     .93  783/783   .101  30/30
.60.2   2/2     .69    3/3     .77   10/10     .85    6/6      .94    1/1     .102   4/4
.61    83/81    .70    6/6     .78    1/1      .86    8/8      .95    7/7     .103   5/5
.62     2/2     .71    1/1     .79   49/49     .87    3/3      .96    1/1     .104   3/3
.63     1/1     .72    1/1     .80    3/3      .88    1/1      .97    9/9     .105   2/2
.64     7/7     .73    5/5     .81    7/7      .89    8/8      .98   11/11    .106  52/52
.65    10/10    .74   17/17    .82    1/1      .90    4/4      .99    8/8      .107  68/68
.66     1/1                                    .91    4/4
```

The six unattributed commits are direct pushes to `main` with no PR: in `.61`, `48f0b7d`
(CMake static-link revert) and `059bc50` (`launch.json` data path); in `.84`, four CI commits to
`.github/workflows/build.yml`, the last of which (`4352ad4`) is the `.84` tag commit. None
touches `src/` or `refdata/`.

`.107` is counted differently, because `.106` is not its ancestor (§4 `.107`, part 1). The
range is `23861d3..61.0.2.107-odav` without the 157 commits swat-model PR #380 re-introduced
(`^8b09913^2`), whose content was already released in `.60`–`.106`. Its 68 non-merge commits are
8 in CSU PRs #162–#171, 4 direct swat-model `dev` commits by Jeff Arnold (`def20c0`, `9360565`,
`e8cbd13`, `d40ccc4`) and 56 in swat-model PRs.

**File-set reconciliation.** For each release, the union of per-PR `src/` + `refdata/` file sets
(counted per commit, because swat-model merge parents differ from the CSU tags) was compared with
the net `tag_prev..tag_cur` diff. All releases match except two, and both differences are
explained by rename accounting:

```
.61   net=621  prunion=624   the per-commit union counts some of the 237 renamed files under both
                             their data/ and refdata/ paths
.106  net=178  prunion=180   393a3e3 changed wq_k2m.f90 and wq_semianalyt.f90; PR #161 restored them,
                             so the two files are in both PR sets but not in the net diff
.107  net=102  match         .106 -> 43ce545 (swat-model dev): 90 src + 4 refdata, every file attributed to a
                             swat-model PR or Jeff Arnold commit; 43ce545 -> .107: 7 src + 1 refdata, exactly
                             the CSU PRs
```

**Direct merges and back-merges.** These are on the first-parent chain but are not CSU PRs:

- `.86`: `65e20a8` *Merge branch 'main' into main*, a direct merge carrying swat-model #194,
  #197 and #198 (70 of the release's 77 source files). Its commits are attributed to those PRs.
- `.106`: `393a3e3` *Merge dev into #254 and resolve conflicts*, the head of swat-model PR #254,
  landed directly on `main`. Its tree is identical to swat-model's squash `23861d3`.
- swat-model PRs whose source is `odav/main` (#130, #141, #146, #147, #150, #158, #169, #202)
  carry CSU's own earlier commits upstream. Where they appear in a release they add no new
  content, and they are not listed as that release's changes.
- `.107`: the tag sits on swat-model `dev` (`43ce545`) plus the CSU PR merges. Its history reaches
  `.106`'s content only through swat-model PR #380 (`8b09913`), a true merge of the rewritten fork
  history. #380 adds nothing at `.107` (its two `wq_*` guards were already in `.106`).
- PR #208 (`37458be`, 2026-05-20) and PR #209 (`5ccf6f0`, 2026-05-22), both back-merges from
  `odav/main` into the contributing fork, appear on the first-parent chain between `.90` and
  `.91` but introduce no new commits. Their diffs against their first parents show 14 and 4
  files respectively; all of that content was already released in `.89` and `.90`.

**Release tag commits.**

```
.60    b9a1c57d  PR #75       .72   d2185ad0  PR #108      .85   66882aef  PR #129      .97   f256eba7  PR #149
.60.1  36f507db  PR #112      .73   fdbcd3d9  PR #109      .86   23f3b6be  PR #131      .98   87d4b0cd  PR #150
.60.2  dc1d6e1a  PR #113      .74   0ea57f5c  PR #111      .87   85d40e69  PR #132      .99   16a18294  PR #153
.61    7018bbd6  PR #88       .75   7f637f9a  PR #114      .88   e4253a42  PR #133      .100  03252666  PR #154
.62    6593d3bc  PR #90       .76   099a58eb  PR #116      .89   9c237909  PR #134      .101  64017b01  PR #155
.63    85c9d956  sm #151      .77   8d1a151b  PR #117      .90   53103d16  PR #135      .102  ab6f6ab4  PR #156
.64    8093ba5d  PR #94       .78   24b88b3d  PR #118      .91   203aa66e  PR #136      .103  e61515c6  PR #157
.65    0ada08b6  PR #98       .79   38ceda00  PR #120      .92   4e3b1b63  PR #138      .104  7a904876  PR #158
.66    81118a1f  PR #99       .80   75c900bf  PR #121      .93   a989a209  PR #144      .105  743f1225  PR #159
.67    1006b3d3  PR #102      .81   d95c78e1  PR #122      .94   ee917117  PR #145      .106  dae283fc  PR #161
.68    d2dc2086  PR #103      .82   5e6aa058  PR #123      .95   a4466e89  PR #147      .107  2031db86  PR #171
.69    d8f83eb4  PR #104      .83   4e40ddaa  PR #124      .96   918eb3b7  PR #148      .108  54d790d8  PR #177
.70    77142b9b  PR #106      .84   4352ad41  CI commit                                 .109  d0ecbb55  PR #183
.71    0a0fc387  PR #107                                                                .110  e2b60cb2  PR #186
```

`.63`'s tag commit merges swat-model PR #151, which carries the same single commit as CSU PR #92.
`.84`'s tag commit is a CI commit, so its executables are linked from PR #128. `.62` has no
executables attached. `.107` had none when its section was written (its release build failed on
an unacquired macOS runner; §4); it now has three zips (linux gnu and ifx, windows gnu). The
windows/ifx build is published through `.83`, dropped from `.84`, and back from `.108`. mac arm64
is missing from `.107`–`.109` and back at `.110`.

**Sources.** Git history of `github.com/CSU-OWSI/swatplus` at `61.0.2.106-odav` (`dae283f`),
`61.0.2.107-odav` (`2031db8`), `61.0.2.108-odav` (`54d790d`), `61.0.2.109-odav` (`d0ecbb5`) and
`61.0.2.110-odav` (`e2b60cb`), and of `github.com/swat-model/swatplus` `dev` at `43ce545` (`.107`),
`6afbde2` (`.108`, `.109`) and `07c72ce` (`.110`).
PR titles and bodies come from the GitHub REST API (`/repos/CSU-OWSI/swatplus/pulls` and
`/repos/swat-model/swatplus/pulls`), and release assets from `/repos/CSU-OWSI/swatplus/releases`.
Release bodies on GitHub still link `github.com/odav/swatplus`; the links here are rewritten to
CSU-OWSI. Descriptions of PRs with empty or one-line bodies were derived from the commit
messages and diffs. Output effects are from code reading unless a section says otherwise; the
model was run only where §4 says so. For `.107`, figures quoted from swat-model PR bodies (test
cases, before/after values) are the PR authors' measurements; nothing was built or run for that
edition. For `.109`, `.108` and `.109` were built from their tags and run (§4 `.109`, part 2); for
`.110`, `.109`, `b33e608` and `.110` (§4 `.110`, part 2).
