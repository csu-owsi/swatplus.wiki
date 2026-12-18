# Known defects — CSU-OWSI/swatplus

Ledger of defects found in the model source and reference data, one row per defect, kept in
step with the release documents. **As of `61.0.2.112-odav` (`e42aa44`, 2026-12-18).**

Seeded from *CSU-OWSI swatplus releases `.60`–`.107`* (compiled 2026-12-04); `.108` rows added 2026-12-10; `.109` rows 2026-12-11; `.110` rows 2026-12-14; `.111` rows 2026-12-17; `.112` rows 2026-12-18. The status of
every **Open** row was checked against the `.107` source for that document. **Unverified**
rows were recorded when introduced, but no later release document states whether they were
fixed; check them at the next release. **Fixed** rows record when the defect entered and left.

## How the defects were found

The defects were found by **reading the source changes release by release**. Running the
model was not part of finding them, and the code base was not audited as a whole.

- **`.60`–`.106`:** while each release's section of the release document was written, the
  diff from the previous tag was read and errors in the changed code were noted. Some were
  confirmed by the PR description, by a later fix PR, or by a swat-model issue (for example
  KD-074, reported in swat-model #349).
- **`.107`:** found while writing the `.107` section, by reading the `.106`→`.107` diff. Most
  of the diff is swat-model `dev` work brought in when `main` was rebuilt on `dev`; the rest is
  the CSU PRs. Examples: the wrong `plants.plt` row (KD-061), integer division (KD-063),
  `cnyld` in place of `cpyld` (KD-064), and a computed decay rate overwritten by a leftover
  line (KD-067).
- **`.108`:** KD-090 and KD-091 were found by CSU during model validation and fixed in PRs
  #173 and #174. KD-092–KD-099 are recorded from the swat-model PRs that fixed them; each PR
  describes the defect, and none was traced to the release that introduced it.
- **`.109`:** KD-100 was found by CSU while calibrating winter wheat on Goodwater Creek Field 1
  (the plant never developed) and fixed in PR #183. Every Open and Unverified row was
  rechecked: only `plant_init.f90` changed, so none of them moved (KD-062, in `pl_partition`,
  is still open).
- **`.110`:** KD-101 and KD-102 were found by CSU while calibrating Goodwater Creek Field 1
  (winter wheat and wet subsoil) and fixed in PRs #184–#186. KD-103 was found while
  measuring `.110`: the Osu_1hru rice was under aeration stress its `plants.plt` row rules
  out, and a debug build showed the row never loads. Every Open and Unverified row was rechecked:
  only `pl_leaf_gro.f90` and `pl_waterup.f90` changed, so none of them moved.
- **`.111`:** KD-106 was found by CSU while reviewing the callers of `pl_fert` and fixed in PR
  #192 (with points from the swat-model #403 review). KD-107 and KD-108 come from the swat-model
  #402 review of `fix_pl_fert`: KD-107 was fixed in PRs #189/#190, and KD-108 was introduced by
  them. KD-035, KD-072 and KD-103 were fixed by PR #190 and swat-model #368 and #387. Every Open
  and Unverified row was rechecked against the files the release changed.
- **`.112`:** KD-109 to KD-113 were found by CSU reviewing Jeff Arnold's `c48007c` (the dev sync,
  PR #193) and measuring `.112`. KD-109 and KD-110 showed up because a Debug build stopped on
  Osu_1hru. KD-108 was fixed in PR #197. KD-066 is partly fixed (the `w_yr` overwrite is gone).
  Every Open and Unverified row was rechecked against the files the release changed.
- **Status:** before this file was built, every Open row was checked against the `.107`
  source ("Checked at `.107`" or "Checked in code" in Notes). A row is **Fixed** when a later
  release's diff or PR removed the defect; the fixing release and PR are recorded.
  **Unverified** rows have no later record either way.

**Limits:**

- **Most defects are found by reading code, not by running it.** A defect is listed because
  the code visibly does the wrong thing. Effects marked "(suspected)" are not confirmed. Few
  effects on output were measured; the Measured column in `output_changes.md` says which.
- **The list is not complete.** Only code that changed in a CSU release was reviewed. Defects
  in code untouched between `.60` and `.107` will not appear, and parts of the large `.107`
  diff were only skimmed.
- **Some entries are judgment calls.** A defect read from code may be intended behavior (for
  example, in KD-062 the formula may be intended and only its comment wrong). The model
  authors should confirm those.

**Strengthening the list:** run the shipped decks before and after a fix to confirm a defect
and measure its effect; ask the model authors about borderline entries, and open swat-model
issues for defects in their code; check the Unverified rows; and give each new release's diff
the same review.

## How to maintain this file

- **IDs are permanent.** Never renumber or reuse an ID. New defects get the next free ID.
- **Each release document updates this file in the same change.** For every Open and
  Unverified row, check the new tag's source and set the status; record the fixing release and
  PR or commit. Add new defects found in the release.
- **Release** is the first CSU release containing the defect, and **Source** is the PR or
  commit that brought it (the same two columns as in `output_changes.md`). "not traced" means
  the origin was not looked up; "never released" means the defect was fixed before any CSU
  release shipped it.
- **Effect** is one of: output (results change), crash, input (file read wrong or ignored),
  output file format, or latent (no shipped deck reaches it). "(suspected)" means found by
  reading code, not confirmed.
- **Fixed in** is the first release without the defect.
- Output changes that are not defects (new methods, deliberate retunes) go in
  [`output_changes.md`](Output-Changes), which links back here by ID.

## Open (29)

| ID | Release | Source | Defect | Where | Affects | Effect | Notes |
|---|---|---|---|---|---|---|---|
| KD-016 | .67 | swat-model #161 | Runoff and lateral C use `vert_conc` instead of the horizontal concentration (overstated by 1/`prmt_44`) | `nut_orgnc2` | All CENTURY | output | Checked at `.107` |
| KD-018 | .67 | swat-model #161 | `soil1%tot` zero after initialization unless carbon output is printed | `soil_nutcarb_init` | `carbon = 0` with pesticides or DRAINMOD depressional storage | output | Checked at `.108` (file unchanged). Its two known consumers, `pest_pesty` kd and `swr_depstor`, read `cbn(1)` from `.108` (swat-model #308), so no known output effect remains |
| KD-024 | .74 | #111 | `Ames_sub1/tillage.til` has no title line, so `bedderd` is read as the header and lost | `refdata/Ames_sub1/tillage.til` | Any deck built from this file; inert for Ames_sub1 | input (latent) | Checked at `.107` |
| KD-033 | .79 | #120; again `.106` | `codes.bsn carbon` value not validated: a value from an older numbering runs to completion with no carbon model | `carbon_bsn_read` (returns unless `cswat = 2`) | Decks not updated for the renumbering | output (silent) | Checked at `.107`: no validation |
| KD-037 | .83 | #124 | Boundary-layer biomix efficiency uses the temperature of the layer above (stale `stemp`) | `mgt_biomix` | CENTURY with `bmix_eff > 0` | output | Checked at `.107` (file unchanged) |
| KD-039 | .84 | swat-model #190 | `manure_om` indexed by `manure_db` row number; `iorg_min` crosswalk computed but unused | `pl_manure` | `manu`, decision-table `manure`, grazing; files must be row-aligned | output | Manure allocation uses `iorg_min` from `.107` (#167 `fix_pl_manure`) |
| KD-040 | .84 | swat-model #190 | `salt_fert`/`cs_fert` commented out for `fert` operations | `mgt_sched` | Salt and constituent runs with `fert` | output | Checked at `.107` |
| KD-041 | .84 | #127 | `frac_mixed` inverted in the tillage boundary layer (scaled by the untilled share) | `mgt_tillfactor` | CENTURY with tillage | output | Checked at `.107` (file unchanged) |
| KD-058 | .106 | swat-model #252 | `csmix%pest` never reset; tilled pesticide mass grows | `mgt_newtillmix_cswat1` | CENTURY with pesticides and tillage | output | Checked at `.107` (file unchanged) |
| KD-059 | .106 | swat-model #252 | `npmx` never set; pesticides not mixed by tillage | `mgt_newtillmix_cswat0` | `carbon = 0` with pesticides and tillage | output | Checked at `.107` |
| KD-061 | .107 | Arnold `d40ccc4` | Leaf parameters read from the wrong `plants.plt` row: `pldb(ipl)` (community position) instead of `pldb(idp)` | `pl_partition` | All decks | output | Checked in code |
| KD-062 | .107 | Arnold | Annual leaf fraction divides `phuacc` (a fraction) by `phumat` (heat units): stays near `lmf_mat` all season; formula rises toward 0.5 where the comment says it declines | `pl_partition` | All annual crops | output | Checked in code |
| KD-063 | .107 | Arnold | Perennial age term `curyr_mat / mat_yrs` is integer division (0 until maturity, then 1) | `pl_partition` | All perennials | output | Checked in code |
| KD-064 | .107 | Arnold | Seed P target uses `cnyld` instead of `cpyld` | `pl_partition` | All decks | output | Checked in code |
| KD-065 | .107 | Arnold | Initialization/transplant branch sets organ masses only; organ N and P start at zero | `pl_partition` | All decks | output |  |
| KD-066 | .107 | Arnold | `sd_ch%cov = 1.0` and `sd_ch%w_yr = 0.02` assigned every call (inputs and calibration ignored); `vel_rch` adds a dimensionless term to a velocity; suspected `/3.65` for `/365` in `e_max` | `sd_channel_sediment3` | SWAT-deg channel decks | output | Overwrites checked in code; `e_max` suspected. `.112` (`c48007c`): the `w_yr` overwrite is removed; `cov = 1.0` remains |
| KD-067 | .107 | Arnold `def20c0` | Surface residue decay forced to `decr_min` (leftover line overwrites the computed rate) | `rsd_decomp` | All `carbon = 0` | output | Checked in code |
| KD-068 | .107 | Arnold | Perennial leaf senescence moves 60 % of whole-leaf N/P to stem every day; residue C:mass inconsistent in the temperature block | `pl_leaf_senes` | All perennials; residue into CENTURY | output |  |
| KD-069 | .107 | Arnold | `herb_perennial` dormancy adds above-ground mass to residue without removing it from the plant | `pl_dormant` | Decks using `herb_perennial` (none shipped) | output (latent) |  |
| KD-070 | .107 | Arnold | `ero_rsdfac` defaulted twice; `ero_biofac` never defaulted | `plantparm_init` | `plants.plt` with `ero_biofac = 0` | output | Checked in code |
| KD-071 | .107 | Arnold | Leap-year and `ndays` logic runs only after warm-up years (stale month-day table during warm-up) | `time_control` | Runs with `nyskip > 0` | output (suspected) | Effect not confirmed |
| KD-073 | .107 | swat-model #293 | POU demand reaching the daily duty does not zero the HRU's irrigation: water applied that was never withdrawn | `irr_wallo` action | Water-allocation decks using `irr_wallo` | output (water created) |  |
| KD-074 | not traced | — | Every `fert` line in Ames_sub1 has `null` in the fertilizer-name column, so the deck applies no fertilizer | `refdata/Ames_sub1/management.sch` | Ames_sub1 and baselines built from it | input | Reported in swat-model #349 |
| KD-104 | before .60 | — | Under `cswat = 0`, `pl_manure` puts the `rtof` share of manure organic N and P (half by default) in `tot%n` and `tot%p`, which no `cswat = 0` routine reads (`rsd_decomp`, `nut_nminrl`, `nut_orgn` and `nut_psed` never touch `tot`). That N and P is never mineralized or eroded. `rtof` is meant to send that share to fresh residue: `pl_fert` sends its `rtof` share to `pl(1)%rsd`, which `rsd_decomp` decomposes. The `1 − rtof` share works (`hact%n`, `hsta%p`) | `pl_manure` (`cswat = 0` block, lines 87–96; since `aa13477`, 2024-12-09) | Every `cswat = 0` deck with `manu` operations, decision-table manure or grazing (`pl_graze` calls `pl_manure`) | output (N and P lost to the crop) | Confirmed at `fix_pl_fert` `b7e3e00` (2026-12-15): Ames_sub1 at `cswat = 0`, one `manu` of 5,000 kg `mw_bf_sl` on 1975-04-20. HRU 1 `tot%n` +71.20 and `tot%p` +12.34 kg/ha (= 0.5 × applied organic N and P), unchanged through 1980; `hact%n` +71.5 falls to +22.1 as it mineralizes. Fix: send the `rtof` share to `pl(1)%rsd(l)%abg%n`/`%p` instead of `tot`. Keep `rtof` in `pl_manure` (Frank: manure is partly undecomposed residue) |
| KD-109 | .112 | swat-model dev (Arnold `c48007c`) | Bank-erosion critical velocity is now `vcr_coef` × `cov` × 0.265·exp(0.021·clay), with `vcr_coef` from `hyd-sed-lte.cha` and no guard. `vcr_coef` 0 divides by zero (`v_vc` infinite); a small value has the same effect. Either way the velocity factor is 1, so bank erosion runs at `e_max` × the flow factor. In a Debug build the logistic `exp(−2(v_vc − 1))` underflows and the run stops | `sd_channel_sediment3` | SWAT-deg channel decks with `vcr_coef` 0 or near 0; Osu_1hru (0.001, KD-110) | output; Debug stop | Measured: Osu_1hru bank erosion 6.9e-5 → 2.1e-4 t/yr; a Debug build stops on day 1 at `sd_channel_sediment3.f90:258` |
| KD-110 | before .60 | — | `Osu_1hru/hyd-sed-lte.cha` has the rev 60.5 column names (`erod_fact cov_fact wd_rto eq_slp … bed_load`). The reader takes columns by position, so `erod_fact` 0.01 → `w_yr`, `cov_fact` → `cov`, `wd_rto` 27.4 → sinuosity, `eq_slp` 0.001 → `vcr_coef`, `bed_load` 0.5 → `bankfull_flo` | `refdata/Osu_1hru/hyd-sed-lte.cha` | Osu_1hru | input | Sinuosity and `bankfull_flo` were read this way before `.112`; `vcr_coef` and `w_yr` take effect at `.112` (KD-109, KD-066) |
| KD-111 | .112 | swat-model dev (Arnold `c48007c`) | The `irr_demand` action sets `irrig%applied` and `irrig%runoff` from the day's demand for every source. Water allocation is meant to cut them back, so an `irr_demand` whose source is not `unlim` irrigates the HRU even when no water-allocation object withdraws the water. The `unlim` amount (`irr.ops` `amt_mm`) is overwritten by the demand. The `ponding` branch never sets `irrop`, so it uses the `irr.ops` row from the previous irrigation action (row 0 defaults on the first call) | `actions` (`irr_demand`) | Decks with `irr_demand` actions | output (water created; suspected) | Read in code. No shipped deck reaches it: Osu_1hru has `irr_demand` tables, but its HRU output did not move |
| KD-112 | .112 | swat-model dev (Arnold `c48007c`) | Channel-to-HRU irrigation in `wallo_withdraw`: `irrig(ihru)` is indexed by the loop counter instead of the HRU number. `irrig(j)`, `hru(j)` and the `mgt_out` line use `j`, the channel number. The duty is read from `pou%pod(ipod)` with the global POD number. `outflo_om` is set, then added to again (counted twice), and overwritten for each HRU. In `wallo_start_day` the HRUs' summed demand is overwritten by `rate_max` on the next line, and `irrig%demand` is zeroed before `wallo_withdraw` reads it | `wallo_withdraw`, `wallo_start_day` | Water-allocation decks irrigating from a channel | output (suspected) | Read in code. The commit message says irrigation in water allocation is still in progress. No shipped deck has water allocation |
| KD-113 | .112 | swat-model dev (Arnold `c48007c`) | The average-annual `ch_sedbud` row ends with `w_yr` = `ebank_m / chw`, which has no header column and is declared INTEGER, so it is always 0. The header `num_ob_days` (13 characters) is cut to `num_ob_day` by its 12-character field | `ch_sedbud_output`, `sd_channel_module` | Decks printing `ch_sedbud` average annual | output file format | Measured on Osu_1hru: 21 header columns, 22 values |

## Unverified (6)

| ID | Release | Source | Defect | Where | Affects | Effect | Notes |
|---|---|---|---|---|---|---|---|
| KD-009 | .63 | #92 | Kill and tuber harvest act on the first growing plant, not the scheduled one; `ipl = 0` if nothing grows | `pl_rootfr`, `mgt_killop`, `mgt_harvtuber` | Multi-plant communities with kill or tuber harvest | output / crash | No later status recorded |
| KD-012 | .65 | #97, swat-model #156 | Sub-daily flow conversions in `hru_hyds` and `ru_control` disagree by 3600× (m³/h vs m³/s) | `hru_hyds`, `ru_control` | Sub-daily Green-Ampt runs | output | No later status recorded |
| KD-025 | .74 | #111 | Photodegradation removes 1 %/day of surface residue; C, N, P not routed anywhere | `cbn_surfrsd_decomp_3` | `cswat = 3` (CSU CENTURY, renumbered 1 at `.79`) | output (mass lost) | No later status recorded |
| KD-036 | .81 | #122 | Probable: daily biomix zeroes combined `tillagef` below the biomix depth, so deep-tillage stimulation lasts one day | `mgt_tillfactor` | CENTURY, tillage deeper than `bmix_depth` | output | Found by reading code, not run; tillage reworked again at `.82`/`.84` |
| KD-042 | .84 | #127 | A shallow tillage zeroes the residual tillage factor of deeper layers | `mgt_tillfactor` | CENTURY with tillage | output | No later status recorded; file unchanged `.106`→`.107` |
| KD-044 | .84 | — | Ames_sub1 harvest ops reference `residue`, absent from `harv.ops`, so they do nothing | `refdata/Ames_sub1` | Ames_sub1 | input | No later status recorded |

## Fixed (77)

| ID | Release | Source | Defect | Where | Affects | Effect | Fixed in | Notes |
|---|---|---|---|---|---|---|---|---|
| KD-001 | before .60 | — | Soil-test carbon scaled against weighted sand instead of weighted carbon | soil-test adjustment (`soils_test_adjust`) | Decks with soil-test rows, any carbon mode | output | `.64` on `main` (#94); `.60.2` hotfix (#113) |  |
| KD-002 | before .60 | `191fbcb` (2024-12-09) | Active humus P of layers 1–2 replaced by stable humus P plus new organic P at each organic-P fertilizer application | `pl_fert` | `carbon = 0` with `forgp > 0` fertilizer | output | `.107` (#166 `fix_pl_fert`) |  |
| KD-003 | before .60 | — | Manure allocation reads `src(0)`, credits one source, adds January production every month | `mallo_control` | Decks with `manure_allo.mnu` | crash / output | `.107` (#167 `fix_pl_manure`) | Feature could not run before `.107` |
| KD-004 | .61 | swat-model #145 | `nut_nminrl` uses a stale module-level `decomp`: surface-residue N/P credited to every unfrozen layer daily | `nut_nminrl` | All `carbon = 0` | output | `.65` (#96, swat-model #155) |  |
| KD-005 | .61 | swat-model #145 | Tillage/biomix copy surface residue into soil without debiting the surface pool | tillage and biomix paths | All tillage; CENTURY biomix | output (mass created) | after `.95` (last present `.95`, `carbon = 0` tillage path) |  |
| KD-006 | .61 | swat-model #145 | CENTURY surface residue decomposed EPIC-style; its C never enters `meta`/`str`/`lig` | `rsd_decomp` | All CENTURY | output | `.67` (swat-model #161) |  |
| KD-007 | .61 | swat-model #145 | `cbn_rsd_decomp` N/P split dimensionally wrong | `cbn_rsd_decomp` | All CENTURY | output | `.80` (#121) | Live to `.79` |
| KD-008 | .61 | swat-model #145 | Residue-N erosion mis-indexed; layer-1 litter C no longer eroded | `nut_orgnc2` | All CENTURY | output | by `.97` | Release document says "to `.97`" |
| KD-010 | .63 | #92 | `hru_rsdc_stat.txt` write aborts (format has 8 F for 10 reals) | `hru_rsdc_stat` output | CENTURY decks printing `hru_rsdc_stat` | crash | `.65` |  |
| KD-011 | .64 | #94 | CENTURY surface residue never decomposes (`rsd_decomp` skipped, no replacement) | `rsd_decomp` call | All CENTURY | output | `.67` (swat-model #161) |  |
| KD-013 | .67 | swat-model #161 | `cbn` applied twice: initial organic C/N/P × cbn/58 | `soil_nutcarb_init` | All carbon modes | output (initial pools) | `.69` (#104) |  |
| KD-014 | .67 | swat-model #161 | Net-mineralization excess moved from nitrate to ammonium every day | `cbn_zhang2` | All CENTURY | output (N created) | `.99` (#153) |  |
| KD-015 | .67 | swat-model #161 | Layer-1 leached microbial C removed and never added to layer 2 | `nut_orgnc2` | All CENTURY | output (C lost) | `.106` (swat-model #254) |  |
| KD-017 | .67 | swat-model #161 | Stale `c_microb_sed` drains microbial C | `nut_orgnc2` | All CENTURY | output | `.97` (#149) |  |
| KD-019 | .67 | swat-model #161 | Perennials planted mid-run lose dead roots; tuber dead roots go to soil layers instead of surface | `pl_rootfr`, root fractions | Perennials with die-off; tuber harvest; kills | output (mass leak) | `.79` / `.89` (swat-model #186, #134) |  |
| KD-020 | .67 | swat-model #161 | `wallo_control` never called for objects with `cha_ob = 'n'` | `wallo_control` call | Water-allocation decks | output | `.74` |  |
| KD-021 | .67 | swat-model #161 | `rsd_tot` not updated by CENTURY surface decomposition and tillage transfer | `cbn_surfrsd_decomp` | All CENTURY | output (cover, C factor) | `.68` (#103) |  |
| KD-022 | .74 | #111, swat-model #178 | Day-1 segfault: unallocated `wtp_om_out`/`wuse_om_out`/`res_ob` reset daily | water-allocation arrays | Every deck without water-allocation inputs (gfortran) | crash | `.84` (`d7ecb7a`) | Confirmed by a run |
| KD-023 | .74 | #111, swat-model #178 | Day-1 crash: `recall_read` self-comparison reads only the first recall object | `recall_read` | Decks with ≥ 2 recall objects | crash | `.99` (#152) | Reader later restructured (moot at `.106`) |
| KD-026 | .75 | #114 | `rsd_tot` inflated at each kill | kill path | All runs with kill operations | output | `.76` (#116) |  |
| KD-027 | .75 | #114 | Tillage factor `tf` never assigned; `till_eff` stuck at 1 | tillage path | CENTURY with `idc_till = 3` | output | `.76` (#116) |  |
| KD-028 | .75 | #114 | Stale `zz` used to invert `tillagef` (0/0 on first call) | tillage path | CENTURY | output | `.77` (#117) |  |
| KD-029 | .76 | #116 | Initial litter pools set to 100 % of layer C on top of humus (initial SOC ×2) | `soil_nutcarb_init` | CENTURY | output (initial pools) | `.77` (#117) |  |
| KD-030 | .76 | #116 | `org_con` reset to defaults each layer: `tn`/`top`/`tx` inputs ignored, `top` forced to 30 °C | `cbn_zhang2` | CENTURY | output | `.81` (#122) |  |
| KD-031 | .77 | #117 | Day-1 abort: `cbn_rsd_decomp` indexes `cswat_3_part_fracs`, allocated only for `cswat = 3` | `cbn_rsd_decomp` | `cswat = 2` (incl. Ames_sub1) | crash | `.79` | Confirmed by a run |
| KD-032 | .77 | #117 | Debug line forces layer-3 soil temperature to −1 °C on biomix days | `mgt_biomix` | `cswat = 3` | output | `.78` (#118) |  |
| KD-034 | .79 | #120 | Leftover C-FARM blocks fire under CENTURY: manure duplicated into `soil1%man`; grazing mineral N and labile P doubled | `pl_manure`, `pl_graze` | CENTURY with manure or grazing | output | `pl_graze` `.84` (swat-model #191); `pl_manure` `.106` |  |
| KD-038 | .84 | #125 | Structural C quadratic in application rate; `meta_fr` pinned at 0.01 | `pl_manure` | CENTURY with `manu` | output (C created) | `.87` (#132) |  |
| KD-043 | .84 | #128 | Residue harvest: divide-by-zero, negative removal creating residue, wrong-plant stover C | `mgt_harvresidue` | Decks with residue harvest | output / crash | `.105` (#159) |  |
| KD-045 | .84 | #125 | Organic fertilizer given carbon at an assumed 10:1 C:N with no input source | `pl_fert` | CENTURY with organic `fertilizer.frt` entries | output (C created) | `.107` (#166 `fix_pl_fert`) |  |
| KD-046 | .86 | #131 | Structural C rebuilt from lignin every day: C created/destroyed without CO₂ | `cbn_zhang2` | All CENTURY | output | `.93` |  |
| KD-047 | .86 | #131 | `co2fstr` (lignin + non-lignin) passed to both structural flows | `cbn_zhang2` | All CENTURY | output (N created) | `.102` (#156) |  |
| KD-048 | .87 | #132 | `meta_n` unit error: `hs` + `meta` + `str` receive 1.5× applied organic N at `rtof = 0.5` | `pl_manure` | CENTURY with `manu`, decision-table `manure`, grazing | output (N created) | `.107` (#167 `fix_pl_manure`) |  |
| KD-049 | .90–.92 | #135, #137 | Mathers initialization: two unit errors, stale `hs%c` read, pool fractions not summing to 1 | `soil_nutcarb_init` | CENTURY with `mathers_method` on | output (initial pools) | `.93`–`.94` (#144, #145) |  |
| KD-050 | before .95 | — | Non-lignin structural C added to a nitrogen field (~82.5 % lost) | `pl_graze`, `pl_manure`, `pl_fert` | CENTURY with manure, fertilizer or grazing | output (C lost) | `.95` (#146, #147) |  |
| KD-051 | before .99 | — | Multi-day grazing reads the most recently written grazing operation (module-level scalar) | `hru_control`, `mgt_sched` | Runs with > 1 grazing operation and multi-day grazing | output | `.99` (#151) |  |
| KD-052 | before .100 | — | Decision-table irrigation condition latches off permanently | decision-table irrigation | `lum.dtl` with `irr_year` | output | `.100` (#154) |  |
| KD-053 | .100 | #154 | Southern-hemisphere `irr_yr` never reset at year end | `time_control` | Southern-hemisphere HRUs with decision-table irrigation | output | `.107` (`d40ccc4`, swat-model #384) |  |
| KD-054 | .101 | #155 | Soil-test reader lost in the rel-62 merge | soil-test input | Decks with soil-test data | input | `.103` (#157) |  |
| KD-055 | .101 | #155, rel-62 merge | `exco` point-source hydrograph never copied to its object: point sources add nothing | `exco` loop | Decks with `exco` point sources | output | `.107` (swat-model #300) |  |
| KD-056 | before .104 | — | `soil%zmx` rooting-depth ratchet | `mgt_plantop` | Multi-crop rotations | output | `.104` (#158) |  |
| KD-057 | never released | `393a3e3` (swat-model `dev`) | `wq_k2m`/`wq_semianalyt` zero-residence guards dropped by the merge | `wq_k2m`, `wq_semianalyt` | All channels | crash | `.106` itself (#161); swat-model #380 | Never in a CSU release |
| KD-060 | .106 | — | Zero-depth tillage leaves `mix_org` allocated; the next tillage aborts | tillage | Decks with zero-depth tillage | crash | `.107` (swat-model #326) |  |
| KD-075 | not traced | swat-model #296 | Reservoir/wetland at or below `nsed` released no sediment while water flowed out | `res_sediment` | Reservoirs and wetlands | output | `.107` (swat-model #297) |  |
| KD-076 | not traced | — | Perennial LAI stays high all winter when day-length dormancy begins before senescence ends | `pl_dormant` | `perennial` plants | output | `.107` (swat-model #382) |  |
| KD-077 | not traced | — | Saved local `igrow` lets a perennial inherit the previous plant's start day; `phumat` depends on HRU order | `plant_init` | Perennials with `days_mat > 0` | output | `.107` (swat-model #381) |  |
| KD-078 | not traced | — (`ch_temp` arrived `.84`) | `ch_temp` reads `hin_d(0)` / out of bounds for channels whose first inflow is a channel or that have no inflows | `ch_temp` | All channel decks | output (nondeterministic) / crash | `.107` (swat-model #302, #328) |  |
| KD-079 | not traced | — | Decision-table `manure` action applied manure entry 0 (no nutrients) | `actions` | Decision tables with `manure` | output | `.107` (swat-model #354) |  |
| KD-080 | not traced | — | Decision-table `tillage` action ran with a blank zero-depth implement | `actions` | Decision tables with `tillage` | output / crash | `.107` (swat-model #315) |  |
| KD-081 | not traced | — | `actions` read an unallocated `sdr`; installed tiles never drained | `actions` | Decision tables with install actions | crash / output | `.107` (swat-model #320) |  |
| KD-082 | not traced | — | Tile at or below the profile bottom left `ldrain = 0` and still removed water (up to 726 mm/yr lost) | tile drainage | Tile-drained HRUs | output (water lost) | `.107` (swat-model #316) |  |
| KD-083 | not traced | — | gwflow calibration: `aquifer_delay` misapplied, `stream_*` rows skipped, storage change double-counted | gwflow calibration and output | gwflow decks | output | `.107` (swat-model #303, #304, #306) |  |
| KD-084 | not traced | — | Initial soil pathogen zeroed in layer 1 instead of layer *i* | pathogen initialization | Pathogen decks | output | `.107` (swat-model #338) |  |
| KD-085 | not traced | — | `pest_hru.ini` with three or more sets silently dropped the last ones | `pest_hru.ini` reader | Pesticide decks | input | `.107` (swat-model #330) |  |
| KD-086 | not traced | — | Without `om_water.ini` sets, reservoirs, wetlands and channels started from out-of-bounds memory | water-body initialization | Decks without `om_water.ini` sets | output | `.107` (swat-model #351) |  |
| KD-087 | not traced | — | `ch_watqual4` reused a stale algal growth rate | `ch_watqual4` | Channel water-quality decks | output | `.107` (swat-model #295) |  |
| KD-088 | not traced | — | Climate path over 80 characters cut silently; empty file created; later segfault | climate readers | Long climate paths | crash | `.107` (swat-model #312) |  |
| KD-089 | not traced | — | Assorted startup and loop crashes | `area_calc.out`, `pest.com`, `pest_metabolite.pes`, salt, constituents, aquifer init, H06 release, channel order, Windows link | Feature-specific | crash | `.107` (swat-model #301, #321, #322, #313, #324, #339, #359, #373, #361) |  |
| KD-090 | before .60 | — | `soils.sol dp_tot` overwritten with the profile bottom; no soil rooting limit could be entered | `hydro_init` | Soils with a restrictive layer above the profile bottom | output | `.108` (#173/#176 `fix_soil_zmx`) |  |
| KD-091 | before .60 | — | Water-uptake compensation allowed all unsupplied demand from above (epco nearly inert); no low-water uptake reduction | `pl_waterup` | All decks with plants | output | `.108` (#174/#177 `fix_pl_waterup`) |  |
| KD-092 | not traced | — | Initial aquifer water table read with the record number into a per-aquifer array | `aqu_initial` | Aquifer numbers ≠ `aquifer.aqu` record numbers | output / out of bounds | `.108` (swat-model #395) |  |
| KD-093 | not traced | — | Initial aquifer pesticide/pathogen read with the aquifer number from `aquifer.aqu` records | `aqu_read_init_cs` | Same, with pesticides or pathogens | output | `.108` (swat-model #396) |  |
| KD-094 | not traced | — | Pesticide kd and depressional-storage OM from `soil1%tot(1)%c` (0 under `carbon = 0`; kg/ha under `carbon = 2`) | `pest_pesty`, `swr_depstor` | Pesticide or depressional-storage decks | output | `.108` (swat-model #308) |  |
| KD-095 | not traced | — | Reservoir pesticide mixing velocity `MW·φ` (not `MW^−2/3·φ·69.35/365`), from the sediment record at the reservoir number | `res_initial` | Reservoirs with pesticides | output / out of bounds | `.108` (swat-model #341, #325) |  |
| KD-096 | not traced | — | Channel initial bed pesticide depth from the wrong `pesticide.pes` record; pathogen initial set mis-indexed | `sd_hydsed_init` | Channels with initial pesticide/pathogen sets | output | `.108` (swat-model #329) |  |
| KD-097 | not traced | — | Pathogen parameters read at the HRU set number; runoff removed the whole surface store daily; negative sediment term | `path_ls_*` | Pathogen decks | output | `.108` (swat-model #348, #355) |  |
| KD-098 | not traced | — | Pesticide/pathogen yearly accumulators never reset (channel values overflow in 13–15 years); pathogen flux columns print 0; balance stocks last plant only; header names run together | pesticide and pathogen output | Pesticide and pathogen decks | output file | `.108` (swat-model #307, #333, #332, #347, #357) |  |
| KD-099 | not traced | — | gwflow solute zeroing loop wrong index; grid solute totals not allocated | `gwflow_*` | gwflow solute decks | output / crash | `.108` (swat-model #389) |  |
| KD-100 | before .60 | — | Negative `days_mat` (heat units to maturity) set `phumat = -phumat` while `phumat` is still 0: the plant never develops; `pl_partition` divides by `phumat` (Debug SIGFPE, Release NaN) | `plant_init` | Plants with a negative `days_mat` in `plants.plt` (none in refdata) | output / crash | `.109` (#183 `fix_days_mat`) | Present from the initial import (`df07e3f`, 2024-03-05). Goodwater winter wheat 0 → 0.35 t/ha (comparison run) |
| KD-101 | before .60 | — | Daily LAI growth scaled by `Sqrt(strsw)`, water stress only: temperature, N, P, aeration and salt stress never slowed leaf growth (SWAT2012 `grow.f` used `Sqrt(reg)`, the most limiting stress) | `pl_leaf_gro` | All decks with growing plants | output | `.110` (#184 `fix_leaf_gro_stress`) | Present from the initial import (`df07e3f`, 2024-03-05). Measured: OC-136 |
| KD-102 | before .60 | — | Aeration stress from whole-profile water above field capacity, `(sw − sumfc)/(sumul − sumfc)`: water below the roots counted, and a dry layer cancelled a saturated one | `pl_waterup` | Decks with wet layers in or below the root zone | output | `.110` (#185, #186 `fix_aeration_root_zone`) | Present from the initial import. Measured: OC-137 |
| KD-035 | .79 | #120 | `pl_fert_wet` gate: fertilizer never enters ponded water unless `carbon = 2` | `pl_fert_wet` | `carbon ≠ 2` decks fertilizing ponded HRUs/paddies | output | `.111` (#190 `fix_pl_fert`) | Checked at `.107`; Gate commented out in `pl_fert_wet` (`10e4c26`); org_n to ammonia N in the water, org_p to sediment P |
| KD-072 | .107 | Arnold `9360565` | `ch_sedbud` header one column short of the data (`ob_days` unlabelled) | channel sediment-budget output | Decks printing `ch_sedbud` | output file format | `.111` (swat-model #368) | Headers gained `ob_days` |
| KD-103 | before .60 | — | Every `Osu_1hru` `plants.plt` row fails to read: `days_mat` is written `140.00000`, a decimal, but `plant_db%days_mat` is INTEGER, so the list-directed read stops with iostat 5010 at column 5. Only name, type, trigger and `nfix_co` load; all other parameters keep their `plant_db` defaults (rice140: `days_mat` 110 not 140, `aeration` 0.2 not 1.0). The error is ignored: `.60`–`.106` checked only end of file, and from `.107` (`9360565`) the stop that #293 added is commented out | `plant_parm_read`; `refdata/Osu_1hru/plants.plt` | Osu_1hru (all 261 plants); any `plants.plt` with a decimal in an INTEGER column (`days_mat`, `mat_yrs`) | input (silent) | `.111` (swat-model #387) | Found at `.110` with a debug build (iostat 5010 on the rice140 row). Ames_sub1 and Clayton write `days_mat` as integers and load. Fix in the deck (integers) and stop on `ios /= 0`; Deck rewritten in the 58-column layout with whole-number `days_mat`; the reader now stops on a read error. Osu_1hru rice 0.79 → 1,826 kg/ha a year (comparison run `.110` → `.111`) |
| KD-106 | before .60 | — | Manure allocation (`manure_allo.mnu`) never applies manure, and would apply it wrongly if it did. In `mallo_control`: (1) the apply test `app_t_ha > 0 .and. frt_kg > stor` is always false because `frt_kg` was just set to 0, so `pl_fert` is never called; (2) `isrc = 0` indexes `src(0)`, but `src` is allocated from 1 (out of bounds) when adding monthly production; (3) production uses `prod_mon(time%day_mo)` (always 1 there) instead of `prod_mon(time%mo)`; (4) `app_t_ha` (t/ha) is passed to `pl_fert` as kg/ha; (5) the `mgt_out` line writes `j` from the decision-table loop, not the HRU fertilized; (6) manure goes through `pl_fert` with a `fertilizer.frt` index (`manure_allocation_read` xwalks `manure_typ` to `fertdb`) instead of `pl_manure` and `manure_db`, so it gets no carbon and no `rtof` split. Once manures are removed from `fertilizer.frt` the xwalk finds nothing and leaves index 0 Also found while testing: (7) `mallo_control` passes the `dtbl_lum` number to `conditions`/`actions`, which index the HRU's own table slots (`pcom%dtbl`), so any deck that uses it reads out of bounds (Debug stops at once; the Release test segfaulted on 2008-02-15); (8) the `manure_demand` action's `const2` limit is checked but the applications are never counted; (9) `stor_init` is read but never used, and `stor_max` is never enforced; (10) the `mgt_out` write uses a stale plant index `ipl` (out of bounds) | `mallo_control`; `manure_allocation_read` (source xwalk) | Any deck with `manure_allo.mnu` (none of Ames_sub1, Clayton, Osu_1hru) | output (manure never applied; crash) | `.111` (#192 `fix_pl_manure`) | Found 2026-12-16 reviewing `pl_fert` callers on `fix_pl_fert`. Code unchanged since `df07e3f` (2024-03-05, .61). Independent of the `fix_pl_fert` changes: the fix uses `manure_db`/`pl_manure`, which dev already has. (6), (2), (3) and the read-before-set part of (1) were already fixed on `fix_pl_manure` (781dfd7, 72f23a3; in CSU-OWSI main via #167/#171; swat-model #403). Celray's #403 review raised (7), (10) and the storage part; also found: `manure_source_output` zeroed all of `bal_d` daily, storage included. The rest fixed on `fix_pl_manure` 91bd5ed (2026-12-16; the separate `fix_mallo`, PR #191, closed). Test case in `tmp/pr_plan/fix_mallo/`; Test deck `tmp/pr_plan/fix_mallo/`: 10 t/ha on 1–3 April, 5.63 t/ha on 4 April |
| KD-107 | .107 | #166/#170 `fix_pl_fert` | Under `carbon = 2`, `pl_fert` added a `fertilizer.frt` entry's organic N and P to slow humus `hs` in full and, in the same loop, the `rtof` share to `tot`: 1.5× the applied amount at `rtof` 0.5, and `hs` P is never mineralized by `cbn_zhang2` | `pl_fert` | CENTURY decks applying `fertilizer.frt` rows with `org_n` or `org_p` (none of the shipped or CSU validation decks) | output | `.111` (#189/#190 `fix_pl_fert`) | Reported by Celray James Chawanda in the swat-model #402 review (0.30 kg P/ha organic: mineral P +0.254 on dev, +0.108 with the PR). Fixed by treating `org_n` as urea-type N (to ammonium) and sending `org_p` to `tot%p` only |
| KD-108 | .111 | #190 `fix_pl_fert` (`10e4c26`) | The new `fert_parm_read` warnings for `org_n` > 0.466 or `org_p` > 0 tell the user to move the entry to `manure_om.frt` and apply it with `manu`, but `manu` finds its product by name in `manure_db.frt` (`read_mgtops`), which points to `manure_om.frt` through `org_min` | `fert_parm_read` (warning text) | Users following the warning | message (advice incomplete) | `.112` (#197 `fix_pl_fert`, `91f7b75`) | Raised in the swat-model #402 review. Both messages now name `manure_db.frt`, with the composition (incl. `fcbn`) in the `manure_om.frt` row named in `org_min` |
