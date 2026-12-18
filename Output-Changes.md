# Output changes — CSU-OWSI/swatplus

Ledger of every change, by release, that moves model output: from source code (part A) or
from the shipped reference decks (part B). **As of `61.0.2.112-odav` (`e42aa44`, 2026-12-18).**

Seeded from §2 of *CSU-OWSI swatplus releases `.60`–`.107`* (compiled 2026-12-04; `.108` rows added 2026-12-10; `.109` rows 2026-12-11; `.110` rows 2026-12-14; `.111` rows 2026-12-17; `.112` rows 2026-12-18). The text of
each row is that document's; this file adds IDs, a kind, links to
[`known_defects.md`](Known-Defects) and a measurement column.

## How to maintain this file

- **IDs are permanent.** Add rows for each new release at the end of each part with the next
  free ID; never renumber.
- **Kind**: *fix* (corrects a defect), *change* (deliberate new method, parameter or default),
  *defect* (a change that introduced a defect), *break* (an input-format or numbering change
  that stops old decks or silently changes their meaning). Combine with "+".
- **Defects** lists the [`known_defects.md`](Known-Defects) IDs a row introduces or fixes.
- **Measured** says where a size of effect comes from: "PR body" (the PR author's test),
  "run" (a comparison run of consecutive tags, or of a commit between them, with deck and
  variable), or "—" (not measured).
  OC-135 (`.109`) is the first row measured by a comparison run; earlier rows were not.
- Release numbers use the `carbon` numbering live at that release (`.79`–`.105`: CENTURY is
  `cswat = 1`; `.106` on: `cswat = 2`).

## A. Source changes

| ID | Release | Source | Kind | Decks affected | Effect | Defects | Measured |
|---|---|---|---|---|---|---|---|
| OC-001 | .60.2 | #113 | fix | Any deck with soil_test rows in carb_coefs.cbn, any cswat (incl. shipped Ames_sub1, HRUs 1 and 3) | Tested-layer carbon was multiplied by test_cbn / weighted mean SAND; fixed to weighted mean carbon. Ames_sub1 topsoil C rises ~14x (HRU 3) and ~29x (HRU 1) vs .60; main already had the fix from .64 | KD-001 | Release document estimate |
| OC-002 | .61 | swat-model #145 | defect | All cswat=0 | nut_nminrl uses a stale module-level decomp: surface-residue N/P credited to NO3/labile P in every unfrozen layer daily (even fallow); soil residue debited by the wrong amount. Fixed .65 | KD-004 | — |
| OC-003 | .61 | swat-model #145 | fix | All cswat=0 | Duplicate daily nut_nitvol call removed (nitrification/volatilization was run twice per day through .60) |  | — |
| OC-004 | .61 | swat-model #145 | defect | All tillage; cswat=2 daily biomix (bmix_eff default 0.2) | Tillage/biomix copies surface residue into soil layers without debiting the surface pool; mixed share of soil residue dropped. Persists in cswat=0 tillage through .95 | KD-005 | — |
| OC-005 | .61 | swat-model #145 | defect | All cswat=2 | Surface residue decomposed EPIC-style by rsd_decomp, its C never enters meta/str/lig (fixed .67); cbn_rsd_decomp N/P split dimensionally wrong (live to .79); nut_orgnc2 residue-N erosion mis-indexed (to .97) and layer-1 meta/str/lig C no longer eroded | KD-006, KD-007, KD-008 | — |
| OC-006 | .61 | swat-model #145 | change | All | Per-plant residue decay rate pldb%rsdco_pl replaces community average rsdco_plcom |  | — |
| OC-007 | .61 | #79 / swat-model #130 | change | All sd_ch channels | Floodplain area, duration scaling and meander arc-length coefficients changed; bed erosion (previously zeroed) now adds sediment |  | — |
| OC-008 | .61 | #79 / swat-model #130 | change | Subdaily (Green-Ampt) runs | CN updated within the day; rainfall test sign fix (> -12 -> > 12); infiltration indexing reworked |  | — |
| OC-009 | .61 | #79 / swat-model #130 | break | Water-allocation users | Rewritten allocation (demand -> transfer); .wro format change and seven new .wal input files (compatibility break) |  | — |
| OC-010 | .61 | #79 | change | cswat=2 with biomix | Rock fraction no longer mixed by biological mixing |  | — |
| OC-011 | .61 | swat-model #135 | fix | Calibration of perco in (1e-9, 1e-6] | perco_lim = 0 instead of NaN |  | — |
| OC-012 | .63 | #92 | defect | Multi-plant communities with kill or tuber harvest; perennials with die-off; cswat=2 runs printing hru_rsdc_stat | Kill/tuber harvest act on first growing plant (ipl overwritten by pl_rootfr; ipl=0 if none growing); daily root distribution; hru_rsdc_stat.txt write aborts (format 10 has 8 F for 10 reals; fixed .65) | KD-009, KD-010 | — |
| OC-013 | .64 | #94 | defect | All cswat=2 | rsd_decomp skipped for cswat=2 with no replacement: surface residue never decomposes (.64-.66; restored .67) | KD-011 | — |
| OC-014 | .64 | #94 | break | cswat=2 decks with soil_test rows | Test rows become per-layer values instead of profile weighted averages (old carbon branch used sand by mistake); old nmbr_soil_tests decks abort |  | — |
| OC-015 | .64 | swat-model #152 | change | cswat=2, layer-days with meta%c <= 1e-12 | Decomposed N/P routed to structural instead of metabolic (.62 guard) |  | — |
| OC-016 | .65 | #96 (swat-model #155) | fix | All cswat=0 runs with soil residue | Soil-layer residue decomposition/mineralization now computed from each layer's own residue (was: last surface decomp subtracted from every layer-plant, NO3 credited per layer, clamps created mass) — defect present .61-.64 | KD-004 | — |
| OC-017 | .65 | #96 (swat-model #155) | fix | gwflow with solutes | hru_soil reset daily; aquifer->soil solute transfer accumulated |  | — |
| OC-018 | .65 | #97 (swat-model #156) | defect | Sub-daily Green-Ampt runs | hru_hyds and ru_control flow conversions divided by step length; the two disagree by 3600x (m3/h vs m3/s) | KD-012 | — |
| OC-019 | .67 | swat-model #161 | defect | All carbon models | soil_nutcarb_init applies cbn twice: initial organic C/N/P x cbn/58 (~1/29 at 2% OC); fixed .69 | KD-013 | — |
| OC-020 | .67 | swat-model #161 | defect | All cswat=2 | cbn_zhang2 moves (no3 - rnmn) from NO3 to NH4 on every net-mineralizing day; fixed .99 (#153) | KD-014 | — |
| OC-021 | .67 | swat-model #161 | change + defect | All cswat=2 | Surface residue decomposes again (new cbn_surfrsd_decomp; rsd_tot not updated until .68) | KD-021 | — |
| OC-022 | .67 | swat-model #161 | defect | All cswat=2 | nut_orgnc2: layer-1 leached microbial C lost (c_vert=0; fixed .106), runoff/lateral C uses vertical conc (still at .106), stale c_microb_sed drains microbial C (fixed .97) | KD-015, KD-016, KD-017 | — |
| OC-023 | .67 | swat-model #161 | defect | cswat=0 with pesticides / DRAINMOD depstor | soil1%tot zeroed at init for cswat=0; restored only if carbon output printed (pest_pesty kd, swr_depstor) — still at .106 | KD-018 | — |
| OC-024 | .67 | swat-model #161 | defect | Perennials with die-off; tuber harvest; kills | Per-plant rtfr; computed only at init/kill/tuber; perennials planted mid-run lose dead roots (mass leak); tuber dead roots to soil layers not surface (fixed .79/.89) | KD-019 | — |
| OC-025 | .67 | swat-model #161 | change | All models with tillage | Tillage transfers emix*frac_dep of surface residue to soil residue |  | — |
| OC-026 | .67 | swat-model #160/#161 | change | Decision-table reservoirs | pvol/evol targets no longer halved: reservoirs hold more water |  | — |
| OC-027 | .67 | swat-model #161 | defect | Water-allocation objects with cha_ob='n' | wallo_control never called (.67-.73; restored .74) | KD-020 | — |
| OC-028 | .67 | swat-model #161 | change | Paddy wetlands | Weir release only (was decision-table release plus weir) |  | — |
| OC-029 | .67 | swat-model #163 | fix | HRUs with filter strips | sed_remove2 uses surq_remove2 |  | — |
| OC-030 | .68 | #103 | fix | cswat=2 | pl_mass%rsd_tot now tracks surface decomposition and tillage transfer (cover, C factor, residue N fraction) | KD-021 | — |
| OC-031 | .69 | #104 | fix | All carbon models | Initial organic C/N/P restored to pre-.67 magnitude (x58/cbn vs .67/.68) | KD-013 | — |
| OC-032 | .69 | #104 (swat-model #165) | fix | All (output column only) | hru_ls usle column populated (was always 0; shadowed local) |  | — |
| OC-033 | .73 | #109 | change | cswat=3 | Scheduled and decision-table tillage use mgt_newtillmix_3; biomixing x fcgd(soil temp); biomix skipped while tillage_switch=1 |  | — |
| OC-034 | .73 | #109 | change | cswat=2/3 decks setting till_eff_days != 30 | hru_control tillage window uses till_eff_days |  | — |
| OC-035 | .73 | swat-model #171 | change | Decision tables using snow_change | New action changes HRU snow parameters |  | — |
| OC-036 | .74 | #111 (swat-model #178) | defect | Every deck without water-allocation treatment/use inputs (incl. shipped Ames_sub1), gfortran builds | Day-1 segfault: unallocated wtp_om_out / wuse_om_out / res_ob reset daily (.74–.83; confirmed by a run; fixed .84, d7ecb7a) | KD-022 | Crash confirmed by a run |
| OC-037 | .74 | #111 | change | cswat=2 and 3 (incl. Ames_sub1) | tillagef recomputed from scratch on biomix days and zeroed below the mixing depth |  | — |
| OC-038 | .74 | #111 | defect | cswat=3 | 1%/day of surface residue removed by photodegradation (C, N, P not routed anywhere) | KD-025 | — |
| OC-039 | .74 | #111 (swat-model #178) | defect | Decks with >=2 recall objects | Day-1 crash: recall_read self-compare skips reading all but the first object (fixed .99, PR #152) | KD-023 | — |
| OC-040 | .74 | #111 (swat-model #178) | break | Water-allocation decks | New actions (irr_wallo, divert, transfer), new readers, water_allocation.wro layout change |  | — |
| OC-041 | .74 | #111 (swat-model #179) | change | Soils whose top two layers lie within 20 mm | Layer 1 no longer forced to 20 mm |  | — |
| OC-042 | .75 | #114 | defect | All runs (any cswat) with kill operations | pl_mass%rsd_tot inflated at each kill (albedo, soil evaporation, erosion); this release only | KD-026 | — |
| OC-043 | .75 | #114 | defect | cswat=2/3 with idc_till=3 (incl. Ames_sub1) | till_eff stuck at 1 (tf never assigned); fixed .76 | KD-027 | — |
| OC-044 | .75 | #114 | defect | cswat=2/3 | Tillage path inverts tillagef with stale zz (0/0 if first call); per-layer clay in zz; fixed .77 | KD-028 | — |
| OC-045 | .75 | #114 | change | cswat=3 | meta_frac = 1 - str_frac (lignin share no longer lost); tilled surface residue routed to soil1%pl%rsd |  | — |
| OC-046 | .76 | #116 | defect | cswat=2/3 (incl. Ames_sub1) | Initial litter pools = 100% of layer C on top of humus (initial SOC x2); this release only | KD-029 | — |
| OC-047 | .76 | #116 | defect | cswat=2/3 | Decomposition temperature optimum 35 -> 30 C regardless of carb_coefs.cbn (org_con reset to defaults each layer until .81) | KD-030 | — |
| OC-048 | .76 | #116 | fix | cswat=2/3 idc_till=3; all runs with kills | Tillage effect restored; .75 rsd_tot inflation ended | KD-026, KD-027 | — |
| OC-049 | .77 | #117 | defect | cswat=2 (incl. shipped Ames_sub1) | Day-1 abort: cbn_rsd_decomp indexes cswat_3_part_fracs, allocated only for cswat=3 (.77–.78; confirmed by a run) | KD-031 | Crash confirmed by a run |
| OC-050 | .77 | #117 | change + defect | cswat=3 | New daily biomixing (depth-averaged, stops at frozen layer); layer-3 soil temperature forced to -1 C on biomix days (this release only) | KD-032 | — |
| OC-051 | .77 | #117 | change | cswat=3 | Tillage rewrite: soil residue pooled from the layer (not surface) but still non-conservative; stale-zz fixed; litter init back to 0 |  | — |
| OC-052 | .78 | #118 | fix | cswat=3 | Layer-3 -1 C override removed; layer straddling bmix_depth gets 1 + tillagef instead of a depth-scaled value | KD-032 | — |
| OC-053 | .79 | #119 (swat-model #189) | change | All decks | USLE C factor reformulated (APEX biomass/ground cover); plants.plt usle_c unused; erosion output columns change |  | — |
| OC-054 | .79 | #119 (swat-model #186) | fix | All decks | pl_rootfr resets rtfr; zero-depth branch uses layer 1 (root fractions could previously sum > 1) |  | — |
| OC-055 | .79 | #120 | defect | cswat=0 decks fertilizing ponded HRUs/paddies | pl_fert_wet gate >=0 -> ==1: fertilizer never enters the water (still at .106 as ==2) | KD-035 | — |
| OC-056 | .79 | #120 | break | Decks with carbon=2 or 3 | No organic cycling, no pool init, no organic N runoff, no carbon outputs - silently | KD-033 | — |
| OC-057 | .79 | #120 | break | Decks with carbon=1 (meant C-FARM) | Now run CSU CENTURY |  | — |
| OC-058 | .79 | #120 | defect | cswat=1 with manure/grazing | C-FARM man-pool block now also fires: organic C/N/P duplicated into soil1%man (reported, nut_psed); grazing mineral N and labile P doubled until .84 | KD-034 | — |
| OC-059 | .79 | #119/#120 | change | cswat=1 (former 3) | Humus x0.95 + 5% initial litter; proportional N/P split in cbn_rsd_transfer |  | — |
| OC-060 | .80 | #121 | fix | cswat=1 (incl. Ames_sub1) | Layer-1 litter N/P from surface-residue decomposition partitioned like C (heuristic drove meta N/P negative) | KD-007 | — |
| OC-061 | .80 | #121 | fix | Any run where an exp_w argument exceeds 80 | Clamped to exp(80) with a warning |  | — |
| OC-062 | .81 | #122 | change | cswat=1 | Biomixing runs during tillage windows, ramped by tillage_days/till_eff_days; tillagef = tillmix + biomix parts |  | — |
| OC-063 | .81 | #122 | defect | cswat=1 with tillage deeper than bmix_depth | Probable defect: daily biomix zeroes combined tillagef below the biomix depth, so deep tillage stimulation lasts one day | KD-036 | — |
| OC-064 | .81 | #122 | fix | cswat=1 decks setting tn/top/tx in carb_coefs.cbn | Values now used (org_con reset removed); Ames tn -0.5 vs default -5 lowers cdg except at optimum | KD-030 | — |
| OC-065 | .82 | #123 | change | All cswat=1 with idc_till=3 (default) | tillagef_tillmix decays up to 2%/day (hard-coded consf) instead of holding until till_eff_days; biomix no longer zeroed at tillage; tillage on frozen layers no longer accumulates |  | — |
| OC-066 | .83 | #124 | defect | cswat=1 with bmix_eff > 0 | Boundary-layer biomix efficiency uses the temperature of the layer above (stale stemp; all tmpf values; still at .106); ramp fixed at 30 days when till_eff_days differs; new tmpf=3 curve | KD-037 | — |
| OC-067 | .84 | swat-model #192 (via #125) | change | All decks with channels | Stream temperature from ch_temp component-mixing model instead of 5+0.75*tave |  | — |
| OC-068 | .84 | swat-model #192 (via #125) | change | gwflow=1 | gwflow rewritten (27 files) |  | — |
| OC-069 | .84 | swat-model #188 (via #125) | fix | Reservoirs with days/weir release; all wetlands with release | Double outflow subtraction removed; wetland outflow now subtracted for all release types |  | — |
| OC-070 | .84 | swat-model #190 (via #125) | defect | Salt/constituent runs with fert ops | salt_fert/cs_fert calls commented out for fert ops (still at .106) | KD-040 | — |
| OC-071 | .84 | swat-model #191 (via #125) | fix | cswat=1 with grazing | Live CENTURY pl_graze block removed: mineral N/P from grazing manure no longer double-added; no man-pool additions | KD-034 | — |
| OC-072 | .84 | swat-model #193 (via #125) | change | Water allocation from aquifers (gwflow=0) | Available water = 10*area*stor |  | — |
| OC-073 | .84 | #125 | change + defect | cswat=1 with manu ops | pl_manure rewritten on manure_om; str_c quadratic in rate (C fabrication) and meta_fr pinned at 0.01 until .87; liquid fraction added as soil water | KD-038 | — |
| OC-074 | .84 | #125 | change + defect | cswat=1 with organic fertilizer (fertilizer.frt forgn>0) | Applied organic C = 10*forgn*mass instead of 0.42*mass | KD-045 | — |
| OC-075 | .84 | #127 | change + defect | All cswat=1 (idc_till=3 default) | Tillage factor decays 5x faster (till_consf 0.10); shallow tillage zeroes deeper tillmix; boundary layer scaled by untilled fraction; biomix recovers via bio_consf (~7 d) instead of 30-d ramp | KD-041, KD-042 | — |
| OC-076 | .84 | #128 | change + defect | Decks whose harv ops reach mgt_harvresidue | Removal = eff*harv_idx limited by bm_min; ships divide-by-zero, negative removal and wrong-plant stover C (fixed .105) | KD-043 | — |
| OC-077 | .86 | #131 | defect | All cswat=1 | str%c reset daily to 2*lig%c - lslncta (nonlig computed from lig): C created/destroyed without CO2 until .93 | KD-046 | — |
| OC-078 | .86 | #131 | fix + defect | All cswat=1 | Non-lignin structural C now decomposes when N not limiting (lslncat typo fixed); co2fstr = lignin + non-lignin sum, passed to both structural nut_np_flow calls (double use fixed .102) | KD-047 | — |
| OC-079 | .86 | #130 | change | All cswat=1 | Metabolic-litter potential transformation <= 1e-6 zeroed (negligible) |  | — |
| OC-080 | .86 | swat-model #197 (direct merge 65e20a8) | change | lum.dtl decks with plant actions | num_actions <= const2 limit removed; plant action fires each time conditions hold |  | — |
| OC-081 | .87 | #132 | fix + defect | cswat=1 with manu operations | str_c no longer quadratic in application rate; meta_fr C:N-dependent; litter mass = C/0.58; meta_n = org_c*rtof*forgn*meta_fr (unit error, shifts N to structural; still at .106) | KD-038, KD-048 | — |
| OC-082 | .88 | #133 | change | cswat=1 with tillage and soil freezing inside till_eff_days | Frozen layer's stored bmix zeroed, so post-tillage biomix recovery restarts from 0 after thaw |  | — |
| OC-083 | .89 | #134 | change | All cswat=1 (binding mainly after tillage) | Combined decomposition factor cs capped at 15 instead of 10 |  | — |
| OC-084 | .89 | #134 | fix | Plants with year-end die-off (ab_gr above bmx_peren) | Dead roots distributed by current root profile (pl_rootfr now called daily from pl_root_gro) | KD-019 | — |
| OC-085 | .90 | #135 | change + defect | All `cswat=1` with `mathers_method` on | Humus pools sized from soil texture instead of fixed fractions | KD-049 | — |
| OC-086 | .91 | #136 | change | All `cswat=1` | Every humus pool ~5.3% larger (`frac_seq` multiplier removed) |  | — |
| OC-087 | .92 | #137 | change + defect | All `cswat=1` with `mathers_method` on | Regression moved slow → passive pool; passive `%m`/`%n`/`%p` read a stale `hs%c` | KD-049 | — |
| OC-088 | .92 | #138 | fix | All `cswat=1` | Litter pools ~105% of layer carbon → 5% (factor ~21) |  | — |
| OC-089 | .93 | #144 | fix | All `cswat=1` with `mathers_method` on | Unit errors fixed; low-texture branch reachable for the first time | KD-049 | — |
| OC-090 | .94 | #145 | fix | All `cswat=1` with `mathers_method` on | Pool fractions now sum to 1 on the normal path | KD-049 | — |
| OC-091 | .95 | #146, #147 | fix | All `cswat=1` | Structural C no longer lost to a N field (~82.5% of manure/fertilizer structural C) | KD-050 | — |
| OC-092 | .96 | #148 | change | Any using `graz` | Grazing manure now from manure DB, surface-only |  | — |
| OC-093 | .97 | #149 | change | All `cswat=1` | Less soil C sequestered; −5.9% top-300 mm by 2025 (Clayton) |  | PR body |
| OC-094 | .99 | #151 | fix | Multi-graze-op, multi-day grazing | Biomass on grazed HRUs up to ~27% | KD-051 | PR body |
| OC-095 | .99 | #153 | fix | All `cswat=1` | Calibration-breaking; yields +39–80% | KD-014 | PR body |
| OC-096 | .100 | #154 | fix | `lum.dtl` with `irr_year` | Irrigation 1,066 → 22,352 mm / 36 yr (test case) | KD-052 | PR body |
| OC-097 | .101 | #155 | break | All | Carbon input format replaced; legacy decks abort |  | — |
| OC-098 | .102 | #156 | fix | All `cswat=1` | Calibration-breaking; N creation +13,069 → −1.7 kg N/ha | KD-047 | PR body |
| OC-099 | .103 | #157 | fix | `Ames_sub1` only | Basin soil C +2.9%; baselines need regenerating | KD-054 | PR body |
| OC-100 | .104 | #158 | fix | Any multi-crop rotation | Corn +1.6 to +6.9%; ET up, percolation down | KD-056 | PR body |
| OC-101 | .105 | #159 | fix | Multi-plant communities running a `residue` harvest; any residue harvest with the crop below `bm_min` | Residue no longer removed from — or created on — the wrong plant; pools below `bm_min` no longer inflated | KD-043 | — |
| OC-102 | .106 | #161 (swat-model #254) | fix | All CENTURY (cswat=2) | nut_orgnc2 finding #7: layer-1 percolating microbial C no longer deleted; soil C up (contributor: +0.73% Clayton 18 yr, +0.07% Ames) | KD-015 | PR body |
| OC-103 | .106 | #161 (swat-model #254) | break | Decks with codes.bsn carbon = 1 (CENTURY at .101-.105) | Silently run with no residue decomposition, no N/P mineralization, uninitialized humus pools; must change to carbon = 2 | KD-033 | — |
| OC-104 | .106 | #161 (swat-model #252) | change + defect | Any deck simulating pesticides | parameters.bsn exp_sed=1.0 now read as temp_decay -> Q10 temperature-adjusted decay everywhere (aquifer at 0 C); new aquifer, root-uptake, harvest, filter, tillage pesticide logic; CENTURY tillage inflates pesticide mass (csmix never reset) | KD-058 | — |
| OC-105 | .106 | #161 (swat-model #259) | change | SWAT-deg channel decks | Rating-curve velocity; bed erosion no longer on meander velocity (Robit bed -61%, bank -23%); Manning n floor 0.05 -> 0.01; bankfull_flo/fp_inun_days/d50/bed_exp hard-coded |  | PR body (Robit) |
| OC-106 | .106 | #161 (swat-model #264/#274) | fix | Paddy/wetland HRUs | Soil evaporation skipped while ponded; pond evap no longer double-counted in ET output; seepage and weir-spill fixes |  | — |
| OC-107 | .106 | #161 (swat-model #267) | fix | Calibrations of nperco_lchtile | Value now applied to nperco_lchtile instead of overwriting msk_x |  | — |
| OC-108 | .106 | #161 (swat-model #251) | fix | Perennials growing at simulation start | phuacc_p initialized; root depth no longer floored at 25.4 mm |  | — |
| OC-109 | .106 | #161 (swat-model #254) | change | Soils with a lower layer at cbn = 0 | 0.001% carbon floor now applied to every layer, not just layer 1 |  | — |
| OC-110 | .107 | swat-model dev (Arnold `def20c0`/`d40ccc4`) | change | All decks | New USLE C factor: exp(−2·ero_rsdfac·(residue+1)/1000)·exp(−ero_biofac·above-ground biomass/1000), per plant; usle_c removed |  | — |
| OC-111 | .107 | swat-model dev (Arnold `def20c0`/`d40ccc4`) | change + defect | All decks | pl_partition rewritten: leaf fraction from lmf_mat (read from the wrong plant row, pldb(ipl); annual term ≈ lmf_mat all season; perennial term integer-divided); N/P fill seed→leaf→root→stem; seed P target uses cnyld | KD-061, KD-062, KD-063, KD-064, KD-065 | — |
| OC-112 | .107 | swat-model dev (Arnold `9360565`/`d40ccc4`) | change + fix | All decks with perennials | Leaf senescence moves 60% of leaf N/P to stem daily; dormancy drops seed only; root depth from rt_depco; new herb_perennial type; swat-model #382 caps LAI at lai_min at dormancy (dormant ET down); #381 resets igrow per plant | KD-076, KD-077, KD-068, KD-069 | — |
| OC-113 | .107 | swat-model dev (Arnold `def20c0`) | defect | carbon = 0 | rsd_decomp: surface residue decays at flat decr_min (0.01/day) above 0 °C — computed rate overwritten | KD-067 | — |
| OC-114 | .107 | swat-model dev (Arnold `9360565`) | change | Curve-number decks (gampt = 0) | Canopy interception no longer simulated |  | — |
| OC-115 | .107 | swat-model dev (Arnold `9360565`) | fix | Penman-Monteith decks (pet = 1) | LAI-based ep_max no longer overrides et_pot's value |  | — |
| OC-116 | .107 | swat-model dev (Arnold) | change + defect | SWAT-deg channel decks | New bank-erosion model; full channel length erodes; Hill-curve overbank fraction; cov = 1.0 and w_yr = 0.02 hard-coded every call | KD-066 | — |
| OC-117 | .107 | swat-model dev (Arnold `9360565`) | fix | Decks with reservoirs | br1 = psa/pvol^0.9 (was (psa/pvol)^0.9); lnvol real |  | — |
| OC-118 | .107 | swat-model #300 | fix | Decks with exco point sources | Point sources deliver their loads again (nothing delivered .101–.106) | KD-055 | — |
| OC-119 | .107 | swat-model #297 | fix | Decks with reservoirs or wetlands | Sediment released when storage is at or below nsed | KD-075 | — |
| OC-120 | .107 | swat-model #316, #320, #354, #315 | fix | Tile drains below the profile; decision-table tile_install, manure and tillage actions | Lost tile water stops; installed tiles drain; dtbl manure applies nutrients; dtbl `tillage` mixes | KD-082, KD-081, KD-079, KD-080 | — |
| OC-121 | .107 | swat-model #302, #303, #304, #306, #330, #338, #351, #295 | fix | Channel temperature, gwflow calibration, pesticide sets, pathogens, decks without om_water.ini sets, channel algae | Out-of-bounds reads and silently skipped inputs fixed (see §4 .107, part 4) | KD-078, KD-083, KD-085, KD-084, KD-086, KD-087 | — |
| OC-122 | .107 | #167 `fix_pl_manure` | fix | CENTURY (carbon = 2) with manu, dtbl manure or grazing | hs+meta+str receive the applied organic N once (was 1.5× at rtof 0.5); metabolic N no longer scaled by fcbn | KD-048 | — |
| OC-123 | .107 | #166 `fix_pl_fert` | fix | CENTURY with organic fertilizer.frt entries | No carbon added (was 10:1 C:N into hs/meta/str/lig/nonlig); organic N/P to slow humus only | KD-045 | — |
| OC-124 | .107 | #166 `fix_pl_fert` | fix | carbon = 0 with organic-P fertilizer | Active humus P no longer replaced by stable humus P at each application | KD-002 | — |
| OC-125 | .107 | #167 `fix_pl_manure` | fix | Decks using manure allocation | Feature runs for the first time; manure applied through pl_manure | KD-003 | — |
| OC-126 | .108 | #173/#176 `fix_soil_zmx` | fix | HRUs with soils.sol dp_tot above the profile bottom | Roots stop at min(rt_dp_max, dp_tot); on tiled HRUs dp_tot is also the impermeable-layer depth. No change where dp_tot = profile bottom (all fixtures) | KD-090 | Goodwater runoff bias −39.6% → −4.2% (CSU validation) |
| OC-127 | .108 | #174/#177 `fix_pl_waterup` | fix | All decks with plants | SWAT2012 uptake compensation (epco × unsupplied demand) and exp(5·(4·st/fc − 1)) reduction below 25% of available water | KD-091 | PR test deck: transpiration −28 mm/yr, soil evaporation +26 mm/yr, corn −5%, soybean −10% |
| OC-128 | .108 | swat-model #389 (#364) | change | gwflow with heat transport | Channel temperature from gwflow heat mixing; used by ch_watqual4 and sd_channel_control3. Other decks keep 5 + 0.75·tave | — | — |
| OC-129 | .108 | swat-model #389 | fix | gwflow decks | gwflow output rows made consistent; solute zeroing index; grid solute totals allocated | KD-099 | — |
| OC-130 | .108 | swat-model #395, #396 | fix | Aquifer numbers ≠ aquifer.aqu record numbers | Initial water table, pesticide and pathogen from the aquifer's own record | KD-092, KD-093 | — |
| OC-131 | .108 | swat-model #308 | fix | Pesticide or depressional-storage decks | kd and OM from percent carbon; under carbon = 0 pesticide now leaves HRUs on sediment | KD-094, KD-018 | — |
| OC-132 | .108 | swat-model #341, #325, #329 | fix | Reservoirs and channels with pesticides or pathogens | Reservoir mixing velocity by the documented formula (~10⁵× slower); own sediment record; channel bed depth and pathogen sets from their own records | KD-095, KD-096 | — |
| OC-133 | .108 | swat-model #348, #355 | fix | Pathogen decks | Each pathogen's own parameters; surface store no longer emptied daily; sediment term ≥ 0 | KD-097 | — |
| OC-134 | .108 | swat-model #307, #333, #332, #347, #357 | fix | Pesticide and pathogen output | Yearly accumulators reset; flux columns filled; stocks over all plants; headers separated. Output files only | KD-098 | — |
| OC-135 | .109 | #183 `fix_days_mat` | fix | Plants with a negative days_mat in plants.plt | phumat = −days_mat (was left at 0): such plants develop and yield; pl_partition divide-by-zero removed | KD-100 | run: .108 vs .109, Release. refdata Ames_sub1/Clayton/Osu_1hru, Mead US-Ne1/2/3 and Riesel identical (line 1 skipped); Goodwater Field 1 wheat 0 → 0.35 t/ha, eplant 288 → 331 mm/yr, runoff bias −4.1% → −6.4% |
| OC-136 | .110 | #184 `fix_leaf_gro_stress` | fix | All decks with growing plants | Daily LAI growth reduced by Sqrt of the most limiting stress (water, temperature, N, P, aeration, salt), as SWAT2012, not water stress alone | KD-101 | run: .109 vs b33e608 (.109 + #184), Release. Ames_sub1 corn 14.35 → 14.26 t/ha; Clayton corn 13.43 → 13.28, soybean 3.50 → 3.33; Osu_1hru rice 4.10 → 0.77 kg/ha, plant transpiration 491 → 168 mm/yr (plants on defaults, KD-103) |
| OC-137 | .110 | #185, #186 `fix_aeration_root_zone` | fix | Decks with wet layers in or below the root zone | Aeration stress from the root-weighted saturation (0–1) of each rooted layer, not whole-profile water above field capacity | KD-102 | run: b33e608 vs .110, Release. Ames_sub1 unchanged; Clayton corn 13.28 → 13.09 t/ha, soybean 3.33 → 3.46; Osu_1hru ~unchanged. With OC-136 (.109 → .110): Mead US-Ne1/2/3 and Riesel soil-water RMSE and runoff within .0002 and 0.1 mm; Goodwater Field 1 wheat 0.35 → 1.42, corn 4.08 → 4.56, soybean 1.46 → 1.97 t/ha, aeration-stress days 49 → 3 |
| OC-138 | .111 | #189/#190 `fix_pl_fert` | fix + change | Decks whose fertilizer.frt rows have org_n or org_p > 0 | org_n is urea-type N: to ammonium the day applied for every carbon value, no rtof; carbon = 2 adds its carbon (C:N 0.43) to soil CO₂ (hsc_d%rsp_c). org_p to hsta%p (carbon = 0) or tot%p (carbon = 2). Ends the 1.5× organic N and P under carbon = 2. Warnings for org_n > 0.466 and any org_p | KD-107 fixed; KD-108 introduced | run: .110 vs .111, Release. Ames_sub1, Clayton, Mead US-Ne1/2/3, Riesel and Goodwater identical (none applies such a row) |
| OC-139 | .111 | #190 `fix_pl_fert` | fix | Ponded HRUs, wetlands, paddies fertilized under carbon ≠ 2 | pl_fert_wet adds fertilizer to ponded water for every carbon value (was carbon = 2 only) | KD-035 | — |
| OC-140 | .111 | #192 `fix_pl_manure` | fix | Decks using manure allocation | No out-of-bounds dtbl read or mgt_out crash; storage kept between days (stor_init, stor_max), tons/kg/ha consistent, const2 counted, end-of-period storage in monthly/yearly output | KD-106 | run: Clayton test deck, 10 t/ha on 1–3 April then 5.63 t/ha |
| OC-141 | .111 | swat-model #387 | break + fix | Every deck (plants.plt format); Osu_1hru | One 58-column plants.plt layout for every carbon value (NAM 55-column still read); a line that does not read stops the run instead of running on defaults | KD-103 | run: .110 vs .111 (code and deck together). Osu_1hru rice 0.79 → 1,826 kg/ha a year, plant transpiration 167 → 380 mm/yr, soil evaporation 291 → 197, water yield 640 → 560 mm |
| OC-142 | .111 | swat-model #368, #370 | fix | Decks printing channel sediment budgets | ob_days labelled in ch_sedbud/chanbud_order headers; basin_sedbud only with channels (no stray fort.3152–3155). Output files only | KD-072 | — |
| OC-143 | .112 | #195 `fix_aeration_soil_temp` | change | Decks with crops under aeration stress | Aeration stress × 1 − 1/(1 + exp((T − 10)/2)), T the thickness-weighted root-zone soil temperature: none at or below 0 °C, half at 10 °C |  | run: .111 vs .112 (split by 74a1b43), Release. Ames_sub1, Osu_1hru, Mead US-Ne1/2/3 and Riesel unchanged; Clayton corn 13.085 → 13.097 t/ha, soybean 3.456 → 3.457, aeration-stress days 1.47 → 1.42 a year; Goodwater Field 1 wheat 1.42 → 1.43 t/ha, aeration-stress days 2.9 → 2.0 |
| OC-144 | .112 | #194 `fix_cold_annual_dormancy` | change | Cold annuals with plants.plt gro_trig = thawed_gro (opt-in; no shipped HRU) | hru_control: dormant on days with mean air ≤ 0 °C or a frozen layer starting above 50 mm, active otherwise, heat units never reset; temp_gro keeps day-length dormancy |  | run: Goodwater Field 1, .112, wwht temp_gro vs thawed_gro: wheat 1.43 → 2.37 t/ha, r 0.59 → 0.16, NSE −0.77 → −0.03, heat-unit fraction 0.79 → 1.01, weir bias −5.4% → −6.2% |
| OC-145 | .112 | #197 `fix_pl_fert` | fix | Decks with fertilizer.frt org_n > 0.466 or org_p > 0 | Warning text only: names manure_db.frt (with the manure_om.frt composition) | KD-108 | run: diagnostics.out wording only (Riesel, Osu_1hru) |
| OC-146 | .112 | swat-model dev (Arnold `c48007c`) | change + defect | SWAT-deg channel decks | Bank-erosion critical velocity from vcr_coef × cov × 0.265·exp(0.021·clay) (was 0.8 × cov × 0.87·exp(0.0202·clay)); input w_yr used (was 0.02); flow ratio uses bankfull_flo × bankfull rate; bed erosion 0.00001·v/v_cr over half the length (was 0.0001·(v/v_cr)^bed_exp, full length) | KD-109; KD-066 (part) | run: Osu_1hru bank erosion 6.9e-5 → 2.1e-4 t/yr, channel sediment out +0.03% |
| OC-147 | .112 | swat-model dev (Arnold `c48007c`) | change + defect | Decks with irr_demand actions; water allocation | irr_demand sets applied water and runoff from the demand for every source; channel-to-HRU irrigation moved to wallo_withdraw; outside sources read their om_osrc.wal row | KD-111, KD-112 | — (no shipped deck reaches it) |
| OC-148 | .112 | swat-model dev (Arnold `c48007c`) | fix | Transplanted plants | Initial LAI from transplant.plt (line had been commented out; LAI started at 0) |  | — |
| OC-149 | .112 | swat-model dev (Arnold `c48007c`) | change + defect | Decks printing channel sediment budgets | ch_sedbud and chanbud_order gain order, area, slope, vel_cr and channel count; December no longer counted twice in yearly totals; unlabelled INTEGER w_yr in the average-annual row. Output files only | KD-113 | — |

## B. Reference-data changes

**Input?** says whether the model reads what changed. Where it is *no*, fixture output does
not move, however large the diff.

| ID | Release | Files | Deck(s) | Input? | What it does |
|---|---|---|---|---|---|
| RD-001 | .61 | data/ -> refdata/ rename (237 files); data/hru-data.hru, landuse.lum, management.sch deleted; Ames_sub1/carb_coefs.cbn; Ames_sub1/parameters.bsn | Ames_sub1 | Yes (2 files); rename and deleted root files no | Rename is content-neutral (235 of 237 byte-identical). The 3 deleted files were stray copies at the data/ root, not a deck. carb_coefs.cbn adds tn -0.5 / top 35 / tx 50 (tn is 1/10 of the code default -5: CENTURY decomposition factor down to 0.49x at 5 C); parameters.bsn sw_init 0 -> 0.5 (initial soil water fixed at half FC instead of precipitation-derived) |
| RD-002 | .64 | Ames_sub1/carb_coefs.cbn | Ames_sub1 | Yes | Soil-test block converted to nmbr_soil_test_layers format and expanded to 4 layer rows for soil_01-h1 (0-150, 150-250 mm) and soil_03-h3 (0-125, 125-150 mm); HRUs 1 and 3 get new bd/cbn/texture |
| RD-003 | .68 | Ames_sub1/hru-data.hru, landuse.lum, management.sch | Ames_sub1 | Yes | HRU 2 switched from cosy_lum (mgt_01) to new mntill_corn_lum (corn_comm, mgt_08); duplicate cosy_lum and dangling corn_lum (CORN_rot) rows removed; mgt_02 op count 245->246 (mgt_02 now unreferenced) |
| RD-004 | .70 | Ames_sub1/plants.plt | Ames_sub1 | No (in practice) | Cut from 460 to 125 plants, reformatted, three lignin columns added; corn/soyb values unchanged and carbon=2 discards the new columns; agrr/sbaf/upwn removed but unused by any HRU |
| RD-005 | .71 | Ames_sub1/carb_coefs.cbn | — | No | Removes meta_frac/str_frac/lig_frac lines that the reader stopped reading in .70 |
| RD-006 | .74 | Ames_sub1/tillage.til | Ames_sub1 | Yes | Wholesale replacement: chisplow 0.30/150 -> 0.65/225, fldcult 0.30 -> 0.50, biomix 0.20 -> 0.01 (daily cswat=2 biomixing), 21 new ops; title line missing so the first row (bedderd) is read as the header and lost (inert for Ames; still at .106) |
| RD-007 | .75 | Ames_sub1/carb_coefs.cbn | Ames_sub1 | Yes (zz_emix_coefs) / no (others) | Adds zz_bmix_coefs (= defaults), zz_emix_coefs 3 10 -5.5 (b differs from default 5 -> active), photo_degrade_factor .01 (= default; cswat=3 only, Ames is 2) |
| RD-008 | .79 | Ames_sub1/codes.bsn, Ames_sub1/carb_coefs.cbn | Ames_sub1 | Yes | carbon 2 -> 1 (original port -> CSU CENTURY); zz_emix b 10 -> 15 and photo_degrade_factor .01 -> .001 active; org_frac row = defaults; top 35 -> 30 inert (tn/top/tx reset to defaults in cbn_zhang2 until .81) |
| RD-009 | .81 | Ames_sub1/carb_coefs.cbn | Ames_sub1 | Yes | soil_test rows + nmbr_soil_test_layers deleted (soils_test_adjust no longer applied to HRUs 1 and 3); zz_emix_coefs c -5.5 -> -3.5; cbn_factor_approaches 2 1 (= defaults); header says 'cswat == 2 or cswat == 3' (wrong for this numbering, not parsed) |
| RD-010 | .82 | Ames_sub1/carb_coefs.cbn | — | No | Comment-only: tmpf option 3 listed; trailing comment on cbn_factor_approaches row, which list-directed read ignores. No value changes |
| RD-011 | .84 | Ames_sub1/carb_coefs.cbn, harv.ops, manure_db.frt, manure_om.frt; Osu_1hru/management.sch, manure_db.frt, manure_om.frt, print.prt, mgt_out.txt | Ames_sub1, Osu_1hru | Yes (carb_coefs org_frac swap 0.54/0.44 -> 0.44/0.54, till_eff_days 30 -> 100); no (manure files unused, harv.ops rename unreferenced, cbn_diagnostics output-only); Osu mgt_out.txt is model output | Ames initial humus pools change via org_frac swap; harvest ops in Ames reference op 'residue' absent from harv.ops so are no-ops; Osu gains manu op from swat-model #190 |
| RD-012 | .85 | Ames_sub1/carb_coefs.cbn | — | No | Comment-only: documents that hru_n_p_pool_stat is printed when cbn_diagnostics = 0 |
| RD-013 | .87 | Ames_sub1/carb_coefs.cbn | — | No | Comment-only: cbn_diagnostics 1 file list updated |
| RD-014 | .89 | Ames_sub1/print.prt | Ames_sub1 | Output selection only | use_obj_lbls y; basin/region/lsu/channel/etc. rows dropped (default n); hru_wb/nb/pw daily; hru_cb and hru_cb_vars added as daily-by-layer. Output file set changes; simulated values do not |
| RD-015 | .90 | `Ames_sub1/carb_coefs.cbn` | Ames_sub1 | **Yes** | Adds `mathers_method 1`, switching the fixture onto the new texture-driven pool initialization introduced by the same PR. The header comment is also corrected from `cswat == 2 or cswat == 3` to `cswat == 0 or cswat == 1` |
| RD-016 | .91 | `Ames_sub1/carb_coefs.cbn`, `Ames_sub1/codes.bsn` | Ames_sub1 | **Yes** / no | The `.cbn` `org_frac` row is renamed `frac_seq` → `frac_litter` and its first value 0.95 → 0.05 — the companion edit the new reader requires, not an independent retune. The `codes.bsn` edit (`cn` 2 → 0) is **inert**: `bsn_cc%cn` is declared `!! not used` at `basin_module.f90:42` and appears nowhere else in `src/` |
| RD-017 | .92 | `Ames_sub1/carb_coefs.cbn` | — | No | Comment-only. Ten lines of explanation added for `org_frac` and the consolidation factors, and "slow pool" corrected to "passive pool" in the `mathers_method` note to match the code change. No value changes |
| RD-018 | .93 | `Ames_sub1/carb_coefs.cbn`; 48 new `IA-Clayton_Test_Case/*` | Ames_sub1 | **Yes — and easy to miss** | See the note below |
| RD-019 | .96 | `Ames_sub1/manure_db.frt`, `Ames_sub1/manure_om.frt` | — | No, in practice | Twelve `*_fr` fresh-manure rows **appended** to each, so `graze.ops` names crosswalk to the manure database. Purely additive, and neither shipped deck runs a `graz` operation — `management.sch` contains no `graz` line in `Ames_sub1` or `IA-Clayton_Test_Case` — so no fixture output moves |
| RD-020 | .97 | 58 deletions | — | No | 55 checked-in *model output* files under `Ames_sub1` (`basin_*.txt`, `hru_*.txt`, `*.out`), 2 under `Osu_1hru`, plus `IA-Clayton_Test_Case/READ.me.txt`. This is where the −59,923 lines come from. No input file is touched |
| RD-021 | .98 | `Ames_sub1/.testfiles.tst` (new), `Ames_sub1/manure_om.frt`, `IA-Clayton_Test_Case/fertilizer.frt`, `IA-Clayton_Test_Case/manure_om.frt` | — | No | `Northern Plains_…` → `Northern_Plains_…` and similar, in the **trailing description column only**. Read-inert both ways: `fert_parm_read` does `read (107,*) fertdb(it)` into a six-field type and discards the rest of each record, so the description is never parsed at all; `manure_orgmin_read` does read it, but `manure_om%description` is assigned at `manure_orgmin_read.f90:50` and referenced nowhere else in `src/`. `.testfiles.tst` is the test-harness manifest, replacing the `.testfiles.txt` deleted in `.97` |
| RD-022 | .101 | 17 files across all three decks | all three | **Yes — format replacement** | `carb_coefs.cbn` deleted; `carbon.bsn` and `carbon_lyr.bsn` added for `Ames_sub1` and `IA-Clayton_Test_Case`; `codes.bsn`, `file.cio`, `parameters.bsn` and `print.prt` edited. `Osu_1hru` additionally gains `om_water.ini` and `plant.ini`, with `cal_parms.cal` and `wetland.wet` edited. Every deck's carbon inputs are re-expressed |
| RD-023 | .103 | `Ames_sub1/soil_test.sol` (new) | Ames_sub1 | **Yes** | The fixture now supplies measured soil test data, so the reader restored by the same PR fires and `soils_test_adjust` overwrites `bd`, `cbn` and texture over the tested depths. Quantified in §4: basin soil C +2.9%, corn yield −0.06% |
| RD-024 | .106 | IA-Clayton_Test_Case/* -> Clayton/* (49, rename); Ames_sub1/codes.bsn; Clayton/codes.bsn; Osu_1hru/lum.dtl | Ames_sub1, Clayton | Yes (codes.bsn) / no (lum.dtl comment, rename) | carbon 1 -> 2 in both carbon fixtures to stay on CENTURY under the new numbering; deck directory renamed with 48 of 49 files byte-identical; Osu_1hru lum.dtl typo in a header comment (read-inert) |
| RD-025 | .107 | Ames_sub1/plants.plt; Clayton/plants.plt (swat-model #293) | Ames_sub1, Clayton | Yes | 57 → 58 columns (class added); columns 28/50/52/53 reinterpreted: corn/soyb lmf_mat and rt_depco 0 (defaults 0.03, 0.2 apply), rsd_cov 0.34–0.53 → 0.75, bio_cov 0.05 → 0.1. Required: the .106 layout no longer loads |
| RD-026 | .107 | Ames_sub1/exco.exc, exco_om.exc (swat-model #300) | Ames_sub1 | No | New example files, not referenced by file.cio |
| RD-027 | .107 | Ames_sub1/manure_db.frt (#162 `fix_manu_db`) | Ames_sub1 | No (in practice) | 80 names lose a trailing underscore (np_, nw_, se_, sp_, sw_ regions); none used by the deck |
| RD-028 | .111 | Ames_sub1/fertilizer.frt; Clayton/fertilizer.frt (#189/#190 `fix_pl_fert`) | Ames_sub1, Clayton | No (in practice) | Manures removed; urea and 46_00_00 as org_n 0.46 (were min_n); uan_28/30/32 added (Ames); 10_10_10 min_p 0.44 → 0.044; Clayton or_n/or_p removed. Ames fert lines name null (KD-074); Clayton applies only mi_n/mi_p |
| RD-029 | .111 | Ames_sub1/management.sch (#189/#190) | Ames_sub1 | No | 8_46_00 → 18_46_00 in mgt_05, which no land use runs; the name is in the application-method column (KD-074) |
| RD-030 | .111 | Osu_1hru/plants.plt (swat-model #387) | Osu_1hru | Yes | 58-column layout, whole-number days_mat; columns 50/52/53 to plant_db defaults, lignin 0.12, class none. Plants load for the first time (KD-103); see OC-141 |
| RD-031 | .112 | Ames_sub1/plants.plt; Clayton/plants.plt (#194 `fix_cold_annual_dormancy`) | Ames_sub1, Clayton | No (in practice) | wwht gro_trig temp_gro → thawed_gro; no HRU plants wwht (run: output identical) |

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
