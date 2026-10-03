# csu-owsi/swatplus — Source and Reference-Data Changes by Release

**Releases 61.0.2.90-odav through 61.0.2.105-odav**

| | |
|---|---|
| Repository | `github.com/odav/swatplus` |
| Range | `61.0.2.90-odav` (2026-05-22) … `61.0.2.105-odav` (2026-09-02) |
| Releases covered | 16 |
| Pull requests | 25 (23 with content, 2 back-merges) |
| Scope | `src/` and `refdata/` only |
| Compiled | 2026-09-04 |

---

## 1. Summary

| Release | Date | PRs | src files | src ±| refdata files | refdata ± | Moves output | Headline |
|---|---|---|---|---|---|---|---|---|
| **[.90](https://github.com/odav/swatplus/releases/tag/61.0.2.90-odav)** | 2026-05-22 | #135 | 3 | +40 / −7 | 1 | +8 / −1 | Code + data | **Mathers pool initialization introduced** (3 latent bugs) |
| **[.91](https://github.com/odav/swatplus/releases/tag/61.0.2.91-odav)** | 2026-05-28 | #136 | 3 | +22 / −23 | 2 | +3 / −3 | Code + data | **`frac_seq` dropped from every pool — not just a rename** |
| **[.92](https://github.com/odav/swatplus/releases/tag/61.0.2.92-odav)** | 2026-06-05 | #137, #138 | 1 | +44 / −28 | 1 | +10 / −2 | Code | **Mathers moved to passive pool; litter init 105% → 5%** |
| **[.93](https://github.com/odav/swatplus/releases/tag/61.0.2.93-odav)** | 2026-07-02 | #139–#142, #144 | 6 | +62 / −49 | 49 | +21150 / −32 | Code + data | **Unit errors fixed**; IA-Clayton_Test_Case dataset added |
| **[.94](https://github.com/odav/swatplus/releases/tag/61.0.2.94-odav)** | 2026-07-03 | #145 | 1 | +1 / −1 | 0 | — | Code | **One line — first self-consistent Mathers release** |
| **[.95](https://github.com/odav/swatplus/releases/tag/61.0.2.95-odav)** | 2026-07-06 | #146, #147 | 10 | +67 / −12 | 0 | — | Code | **Non-lignin structural C was being added to a N field** |
| **[.96](https://github.com/odav/swatplus/releases/tag/61.0.2.96-odav)** | 2026-07-07 | #148 | 5 | +22 / −66 | 2 | +26 / −0 | Code | Grazing manure routed through `pl_manure` |
| **[.97](https://github.com/odav/swatplus/releases/tag/61.0.2.97-odav)** | 2026-07-20 | #149 | 36 | +420 / −491 | 58 | −59923 | Code | **Above/below-ground residue split** |
| **[.98](https://github.com/odav/swatplus/releases/tag/61.0.2.98-odav)** | 2026-07-22 | #150 | 0 | — | 4 | +92 / −50 | **—** | Reference-data cleanup only |
| **[.99](https://github.com/odav/swatplus/releases/tag/61.0.2.99-odav)** | 2026-07-31 | #151, #152, #153 | 19 | +172 / −77 | 0 | — | Code | **Three independent defect fixes** |
| **[.100](https://github.com/odav/swatplus/releases/tag/61.0.2.100-odav)** | 2026-08-06 | #154 | 2 | +7 / −3 | 0 | — | Code | **Decision-table irrigation restored** |
| **[.101](https://github.com/odav/swatplus/releases/tag/61.0.2.101-odav)** | 2026-08-20 | #155 | 44 | +4012 / −2829 | 17 | +93 / −84 | Code + data | **rel-62 merge; carbon input format replaced** |
| **[.102](https://github.com/odav/swatplus/releases/tag/61.0.2.102-odav)** | 2026-08-28 | #156 | 2 | +10 / −6 | 0 | — | Code | **CENTURY nitrogen conservation restored** |
| **[.103](https://github.com/odav/swatplus/releases/tag/61.0.2.103-odav)** | 2026-08-31 | #157 | 3 | +217 / −3 | 1 | +6 / −0 | Code + data | **`soil_test.sol` reader restored** |
| **[.104](https://github.com/odav/swatplus/releases/tag/61.0.2.104-odav)** | 2026-09-02 | #158 | 4 | +45 / −8 | 0 | — | Code | **`soil%zmx` rooting-depth ratchet fixed** |
| **[.105](https://github.com/odav/swatplus/releases/tag/61.0.2.105-odav)** | 2026-09-02 | #159 | 4 | +45 / −29 | 0 | — | Code | **Residue harvest targeted to one plant; residue creation below `bm_min` fixed** |

**Moves output** separates the two independent reasons a run can change. **Code** — a
`src/` change alters results for *any* deck meeting the stated condition, including yours.
**Data** — a `refdata/` change alters the *inputs* of a shipped fixture, so that fixture's
results and regression baselines move even under identical code, while your own decks are
untouched. `.98` alone moves nothing on either count. Section 4 gives both in full;
§4.2 in particular flags a substantial `Ames_sub1` parameter retune at `.93` that the
`refdata ±` count above hides.

---

## 2. Cross-cutting themes

The 16 releases group into eight threads.

**A. Carbon-pool initialization rework** *(.90 → .94; PRs #135, #136, #137, #138, #144, #145)*
Not six independent changes but **one feature introduced and then debugged over five
PRs** — the Mathers humus-pool initialization in `soil_nutcarb_init.f90`. Along the way:
the `frac_seq` multiplier is dropped from every pool (+5.3%), litter-pool initialization is
corrected from ~105% of layer carbon to 5%, the regression is moved from the slow pool to
the passive pool, and two unit errors plus a stale-variable read are fixed. `.94` is the
first internally consistent version. Every PR in the arc has an empty body; §3 opens with a
reconstruction.

**B. Non-lignin pool tracking** *(.95; PRs #146, #147)*
Ten files gain consistent creation and tracking of the non-lignin residue pool across
residue transfer, decomposition, tillage, fertilizer, grazing, and manure paths.

**C. Above/below-ground residue split** *(.97; PR #149)*
The largest single science change in the range. Soil residue gains an origin
(`abg`/`blg`) so each is decomposed with its own lignin fraction, plus a `plants.plt`
lignin column mis-read fix and three carbon-accounting bug fixes.

**D. Manure and grazing unification** *(.96, .98; PRs #148, #150)*
The `graz` operation stops using the fertilizer database and routes through
`pl_manure` with the manure constituent databases, surface-only.

**E. CENTURY nitrogen conservation** *(.99, .102; PRs #153, #156)*
Two PRs fixing four defects that let `cswat=1` create nitrogen. Together the most
calibration-significant work in the range.

**F. Robustness for large watersheds and decision tables** *(.99, .100; PRs #151, #152, #154)*
A recall-reader segfault, zero-flow floating-point exceptions, channel-P
ill-conditioning, a shared-state grazing bug, and decision-table irrigation latching off.

**G. Input-format modernization and restoration** *(.101, .103, .104; PRs #155, #157, #158)*
The rel-62 merge replaces `carb_coefs.cbn` with `carbon.bsn` + `carbon_lyr.bsn`;
subsequent PRs restore the `soil_test.sol` reader lost in that merge and fix a rooting-
depth ratchet.

**H. Per-plant harvest targeting** *(.105; PR #159)*
`mgt_harvresidue` took no plant index and looped over the whole community, discarding the
targeting both its callers had already done. Removed with the loop: a divide-by-zero, a
negative `reduction_frac` that created residue instead of removing it, and a harvested-
stover carbon figure that reported the wrong plant. A fourth fix clamps an unguarded
`Exp()` in `pl_leaf_gro` whose underflow trap masked all three — the same
`-ffpe-trap=underflow` sensitivity seen in `.99` (PR #152).

---

## 3. Release-by-release detail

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

### [61.0.2.90-odav](https://github.com/odav/swatplus/releases/tag/61.0.2.90-odav) — 2026-05-22

**[PR #135](https://github.com/odav/swatplus/pull/135)** — *Added the Mather's method in carb_coefs.cbm and soil_nutcarb_init.f90 and other miscellaneous clean up.* — **body empty.**

**Executables** — [linux/gnu](https://github.com/odav/swatplus/releases/download/61.0.2.90-odav/swatplus-61.0.2.90-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/odav/swatplus/releases/download/61.0.2.90-odav/swatplus-61.0.2.90-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/odav/swatplus/releases/download/61.0.2.90-odav/swatplus-61.0.2.90-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/odav/swatplus/releases/download/61.0.2.90-odav/swatplus-61.0.2.90-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/odav/swatplus/releases/download/61.0.2.90-odav/swatplus-61.0.2.90-odav-gnu-win_amd64-Rel.zip)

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

### [61.0.2.91-odav](https://github.com/odav/swatplus/releases/tag/61.0.2.91-odav) — 2026-05-28

**[PR #136](https://github.com/odav/swatplus/pull/136)** — *Changed frac_seq to frac_litter in carb_coefs.cbn file* — **body empty.**

**Executables** — [linux/gnu](https://github.com/odav/swatplus/releases/download/61.0.2.91-odav/swatplus-61.0.2.91-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/odav/swatplus/releases/download/61.0.2.91-odav/swatplus-61.0.2.91-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/odav/swatplus/releases/download/61.0.2.91-odav/swatplus-61.0.2.91-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/odav/swatplus/releases/download/61.0.2.91-odav/swatplus-61.0.2.91-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/odav/swatplus/releases/download/61.0.2.91-odav/swatplus-61.0.2.91-odav-gnu-win_amd64-Rel.zip)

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

### [61.0.2.92-odav](https://github.com/odav/swatplus/releases/tag/61.0.2.92-odav) — 2026-06-05

**[PR #137](https://github.com/odav/swatplus/pull/137)** — *Changed soil_nutcarb_init to use mathers equations to calculate slow pool and updated comments in carb_coef.cbn file.* — **body empty. The title describes the opposite of what the commit does.**

**Executables** — Not generated specifically for this pull request, but its changes are included in the release associated with [PR #138](https://github.com/odav/swatplus/pull/138).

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

**[PR #138](https://github.com/odav/swatplus/pull/138)** — *Made adjustments to correct an error in adding litter pools on initialization* — body is the tail of the truncated title, "…lization".

**Executables** — [linux/gnu](https://github.com/odav/swatplus/releases/download/61.0.2.92-odav/swatplus-61.0.2.92-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/odav/swatplus/releases/download/61.0.2.92-odav/swatplus-61.0.2.92-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/odav/swatplus/releases/download/61.0.2.92-odav/swatplus-61.0.2.92-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/odav/swatplus/releases/download/61.0.2.92-odav/swatplus-61.0.2.92-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/odav/swatplus/releases/download/61.0.2.92-odav/swatplus-61.0.2.92-odav-gnu-win_amd64-Rel.zip)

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

### [61.0.2.93-odav](https://github.com/odav/swatplus/releases/tag/61.0.2.93-odav) — 2026-07-02

Five PRs and 783 commits, but the bulk is documentation, Codespaces configuration, and
workshop notebooks. **PR #140 alone accounts for 716 of those commits and touches no
`src/` or `refdata/` file at all**; PR #142 likewise touches neither.

**[PR #139](https://github.com/odav/swatplus/pull/139)** — *Updated the codespaces docker and .json files and other misc stuff*

**Executables** — Not generated specifically for this pull request, but its changes are included in the release associated with [PR #144](https://github.com/odav/swatplus/pull/144).

Adds the complete **`refdata/IA-Clayton_Test_Case` dataset — 48 new files**, including
three 6,578-line weather series (`wth.pcp`, `wth.slr`, `wth.tmp`), and rewrites
`Ames_sub1/carb_coefs.cbn`. Source changes are cleanup: removal of commented-out litter
arithmetic superseded by PR #138, and trailing-newline fixes.

| Source | ± | | Reference data | ± |
|---|---|---|---|---|
| `src/soil_nutcarb_write.f90` | +3 / −3 | | `refdata/IA-Clayton_Test_Case/*` | 48 files added (+21129) |
| `src/soil_nutcarb_init.f90` | +0 / −6 | | `refdata/Ames_sub1/carb_coefs.cbn` | +21 / −32 |
| `src/mgt_tillfactor.f90` | +1 / −1 | | | |

**[PR #140](https://github.com/odav/swatplus/pull/140)** — *Changes to workshop jupyter notebook…* — 716 commits, **no `src/` or `refdata/` changes**.

**Executables** — Not generated for this pull request, which changes no `src/` or `refdata/` files; the release for this interval is associated with [PR #144](https://github.com/odav/swatplus/pull/144).

**[PR #141](https://github.com/odav/swatplus/pull/141)** — *reference data changes for swatplus workshop* — removes a stale `external`
declaration for the deleted `mgt_newtillmix_cswat3`. `src/hru_control.f90` +2/−2;
`refdata/IA-Clayton_Test_Case/print.prt` +5/−4.

**Executables** — Not generated specifically for this pull request, but its changes are included in the release associated with [PR #144](https://github.com/odav/swatplus/pull/144).

**[PR #142](https://github.com/odav/swatplus/pull/142)** — *Workshop Greece 2026 documentation changes.* — no `src/` or `refdata/` changes.

**Executables** — Not generated for this pull request, which changes no `src/` or `refdata/` files; the release for this interval is associated with [PR #144](https://github.com/odav/swatplus/pull/144).

**[PR #144](https://github.com/odav/swatplus/pull/144)** — *Adjusted soil_nutcarb_init to initialize carbon pools using mather's approach to estimate passive pool carbon.* — **body empty. This is the release's substantive change: it is the bug-fix PR for #135 and #137.**

**Executables** — [linux/gnu](https://github.com/odav/swatplus/releases/download/61.0.2.93-odav/swatplus-61.0.2.93-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/odav/swatplus/releases/download/61.0.2.93-odav/swatplus-61.0.2.93-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/odav/swatplus/releases/download/61.0.2.93-odav/swatplus-61.0.2.93-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/odav/swatplus/releases/download/61.0.2.93-odav/swatplus-61.0.2.93-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/odav/swatplus/releases/download/61.0.2.93-odav/swatplus-61.0.2.93-odav-gnu-win_amd64-Rel.zip)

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

### [61.0.2.94-odav](https://github.com/odav/swatplus/releases/tag/61.0.2.94-odav) — 2026-07-03

**[PR #145](https://github.com/odav/swatplus/pull/145)** — *Corrected the calculation of frac_hum_slow pool in soil_nutcarb_init.f90* — **body empty.**

**Executables** — [linux/gnu](https://github.com/odav/swatplus/releases/download/61.0.2.94-odav/swatplus-61.0.2.94-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/odav/swatplus/releases/download/61.0.2.94-odav/swatplus-61.0.2.94-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/odav/swatplus/releases/download/61.0.2.94-odav/swatplus-61.0.2.94-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/odav/swatplus/releases/download/61.0.2.94-odav/swatplus-61.0.2.94-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/odav/swatplus/releases/download/61.0.2.94-odav/swatplus-61.0.2.94-odav-gnu-win_amd64-Rel.zip)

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

### [61.0.2.95-odav](https://github.com/odav/swatplus/releases/tag/61.0.2.95-odav) — 2026-07-06

A different thread: the **non-lignin structural carbon pool**. CENTURY splits structural
litter into lignin and non-lignin, and `cbn_zhang2` reconstitutes `str%c` as
`nonlig%c + lig%c`. Several routines were adding structural carbon to the whole-struct pool
but never to `nonlig%c`, so the reconstitution silently discarded it.

**[PR #146](https://github.com/odav/swatplus/pull/146)** — *Correction to set up non-lignin pools in cbn_rsd_tranfer and cbn_surfresidue_decomp* — **body empty.** Three distinct fixes, recoverable only from the code comments:

**Executables** — Not generated specifically for this pull request, but its changes are included in the release associated with [PR #147](https://github.com/odav/swatplus/pull/147).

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

**[PR #147](https://github.com/odav/swatplus/pull/147)** — *Changes to routines to create and track non-lignin pool consistently.* — **body empty.**

**Executables** — [linux/gnu](https://github.com/odav/swatplus/releases/download/61.0.2.95-odav/swatplus-61.0.2.95-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/odav/swatplus/releases/download/61.0.2.95-odav/swatplus-61.0.2.95-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/odav/swatplus/releases/download/61.0.2.95-odav/swatplus-61.0.2.95-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/odav/swatplus/releases/download/61.0.2.95-odav/swatplus-61.0.2.95-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/odav/swatplus/releases/download/61.0.2.95-odav/swatplus-61.0.2.95-odav-gnu-win_amd64-Rel.zip)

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

### [61.0.2.96-odav](https://github.com/odav/swatplus/releases/tag/61.0.2.96-odav) — 2026-07-07

**[PR #148](https://github.com/odav/swatplus/pull/148)** — *Graze operation deposits manure via manure_om (surface-only), like manu*

**Executables** — [linux/gnu](https://github.com/odav/swatplus/releases/download/61.0.2.96-odav/swatplus-61.0.2.96-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/odav/swatplus/releases/download/61.0.2.96-odav/swatplus-61.0.2.96-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/odav/swatplus/releases/download/61.0.2.96-odav/swatplus-61.0.2.96-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/odav/swatplus/releases/download/61.0.2.96-odav/swatplus-61.0.2.96-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/odav/swatplus/releases/download/61.0.2.96-odav/swatplus-61.0.2.96-odav-gnu-win_amd64-Rel.zip)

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

### [61.0.2.97-odav](https://github.com/odav/swatplus/releases/tag/61.0.2.97-odav) — 2026-07-20

**[PR #149](https://github.com/odav/swatplus/pull/149)** — *Abg blg rsd changes* — 36 source files, the largest science change in the range.

**Executables** — [linux/gnu](https://github.com/odav/swatplus/releases/download/61.0.2.97-odav/swatplus-61.0.2.97-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/odav/swatplus/releases/download/61.0.2.97-odav/swatplus-61.0.2.97-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/odav/swatplus/releases/download/61.0.2.97-odav/swatplus-61.0.2.97-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/odav/swatplus/releases/download/61.0.2.97-odav/swatplus-61.0.2.97-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/odav/swatplus/releases/download/61.0.2.97-odav/swatplus-61.0.2.97-odav-gnu-win_amd64-Rel.zip)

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

### [61.0.2.98-odav](https://github.com/odav/swatplus/releases/tag/61.0.2.98-odav) — 2026-07-22

**[PR #150](https://github.com/odav/swatplus/pull/150)** — *Updated above/below ground residue and added helper utilities in test folder…*

**Executables** — [linux/gnu](https://github.com/odav/swatplus/releases/download/61.0.2.98-odav/swatplus-61.0.2.98-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/odav/swatplus/releases/download/61.0.2.98-odav/swatplus-61.0.2.98-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/odav/swatplus/releases/download/61.0.2.98-odav/swatplus-61.0.2.98-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/odav/swatplus/releases/download/61.0.2.98-odav/swatplus-61.0.2.98-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/odav/swatplus/releases/download/61.0.2.98-odav/swatplus-61.0.2.98-odav-gnu-win_amd64-Rel.zip)

**No source changes.** Reference data only.

| Reference data | ± | |
|---|---|---|
| `refdata/Ames_sub1/.testfiles.tst` | +42 / −0 | added |
| `refdata/IA-Clayton_Test_Case/fertilizer.frt` | +48 / −48 | |
| `refdata/Ames_sub1/manure_om.frt` | +1 / −1 | |
| `refdata/IA-Clayton_Test_Case/manure_om.frt` | +1 / −1 | |

---

### [61.0.2.99-odav](https://github.com/odav/swatplus/releases/tag/61.0.2.99-odav) — 2026-07-31

Three unrelated defect fixes.

**[PR #151](https://github.com/odav/swatplus/pull/151)** — *Fix continuous grazing applying the wrong operation's parameters on multi-day grazing*

**Executables** — Not generated specifically for this pull request, but its changes are included in the release associated with [PR #153](https://github.com/odav/swatplus/pull/153).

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

**[PR #152](https://github.com/odav/swatplus/pull/152)** — *Fix crashes and numerical robustness that blocked large watersheds*

**Executables** — Not generated specifically for this pull request, but its changes are included in the release associated with [PR #153](https://github.com/odav/swatplus/pull/153).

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

**[PR #153](https://github.com/odav/swatplus/pull/153)** — *Fix CENTURY (cswat=1) net mineralization dumping the whole nitrate pool into ammonium*

**Executables** — [linux/gnu](https://github.com/odav/swatplus/releases/download/61.0.2.99-odav/swatplus-61.0.2.99-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/odav/swatplus/releases/download/61.0.2.99-odav/swatplus-61.0.2.99-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/odav/swatplus/releases/download/61.0.2.99-odav/swatplus-61.0.2.99-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/odav/swatplus/releases/download/61.0.2.99-odav/swatplus-61.0.2.99-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/odav/swatplus/releases/download/61.0.2.99-odav/swatplus-61.0.2.99-odav-gnu-win_amd64-Rel.zip)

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

### [61.0.2.100-odav](https://github.com/odav/swatplus/releases/tag/61.0.2.100-odav) — 2026-08-06

**[PR #154](https://github.com/odav/swatplus/pull/154)** — *Fix decision-table irrigation silently stopping after the first few years*

**Executables** — [linux/gnu](https://github.com/odav/swatplus/releases/download/61.0.2.100-odav/swatplus-61.0.2.100-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/odav/swatplus/releases/download/61.0.2.100-odav/swatplus-61.0.2.100-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/odav/swatplus/releases/download/61.0.2.100-odav/swatplus-61.0.2.100-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/odav/swatplus/releases/download/61.0.2.100-odav/swatplus-61.0.2.100-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/odav/swatplus/releases/download/61.0.2.100-odav/swatplus-61.0.2.100-odav-gnu-win_amd64-Rel.zip)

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

### [61.0.2.101-odav](https://github.com/odav/swatplus/releases/tag/61.0.2.101-odav) — 2026-08-20

**[PR #155](https://github.com/odav/swatplus/pull/155)** — *Merge of rel 62 code base with CSU codebase* — 44 source files, +4,012 / −2,829.

**Executables** — [linux/gnu](https://github.com/odav/swatplus/releases/download/61.0.2.101-odav/swatplus-61.0.2.101-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/odav/swatplus/releases/download/61.0.2.101-odav/swatplus-61.0.2.101-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/odav/swatplus/releases/download/61.0.2.101-odav/swatplus-61.0.2.101-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/odav/swatplus/releases/download/61.0.2.101-odav/swatplus-61.0.2.101-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/odav/swatplus/releases/download/61.0.2.101-odav/swatplus-61.0.2.101-odav-gnu-win_amd64-Rel.zip)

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

### [61.0.2.102-odav](https://github.com/odav/swatplus/releases/tag/61.0.2.102-odav) — 2026-08-28

**[PR #156](https://github.com/odav/swatplus/pull/156)** — *Fix three defects that let the CENTURY (cswat=1) soil model create nitrogen*

**Executables** — [linux/gnu](https://github.com/odav/swatplus/releases/download/61.0.2.102-odav/swatplus-61.0.2.102-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/odav/swatplus/releases/download/61.0.2.102-odav/swatplus-61.0.2.102-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/odav/swatplus/releases/download/61.0.2.102-odav/swatplus-61.0.2.102-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/odav/swatplus/releases/download/61.0.2.102-odav/swatplus-61.0.2.102-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/odav/swatplus/releases/download/61.0.2.102-odav/swatplus-61.0.2.102-odav-gnu-win_amd64-Rel.zip)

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

### [61.0.2.103-odav](https://github.com/odav/swatplus/releases/tag/61.0.2.103-odav) — 2026-08-31

**[PR #157](https://github.com/odav/swatplus/pull/157)** — *Restore soil test input (soil_test.sol), fix a carbon.bsn error message, document nbstripout setup*

**Executables** — [linux/gnu](https://github.com/odav/swatplus/releases/download/61.0.2.103-odav/swatplus-61.0.2.103-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/odav/swatplus/releases/download/61.0.2.103-odav/swatplus-61.0.2.103-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/odav/swatplus/releases/download/61.0.2.103-odav/swatplus-61.0.2.103-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/odav/swatplus/releases/download/61.0.2.103-odav/swatplus-61.0.2.103-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/odav/swatplus/releases/download/61.0.2.103-odav/swatplus-61.0.2.103-odav-gnu-win_amd64-Rel.zip)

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

### [61.0.2.104-odav](https://github.com/odav/swatplus/releases/tag/61.0.2.104-odav) — 2026-09-02

**[PR #158](https://github.com/odav/swatplus/pull/158)** — *Fix the soil%zmx rooting-depth ratchet, document `perco`'s real transform, finish the carbon_lyr.bsn message fix*

**Executables** — [linux/gnu](https://github.com/odav/swatplus/releases/download/61.0.2.104-odav/swatplus-61.0.2.104-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/odav/swatplus/releases/download/61.0.2.104-odav/swatplus-61.0.2.104-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/odav/swatplus/releases/download/61.0.2.104-odav/swatplus-61.0.2.104-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/odav/swatplus/releases/download/61.0.2.104-odav/swatplus-61.0.2.104-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/odav/swatplus/releases/download/61.0.2.104-odav/swatplus-61.0.2.104-odav-gnu-win_amd64-Rel.zip)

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

### [61.0.2.105-odav](https://github.com/odav/swatplus/releases/tag/61.0.2.105-odav) — 2026-09-02

**[PR #159](https://github.com/odav/swatplus/pull/159)** — *Harvest residue from the targeted plant only; fix a divide-by-zero, silent residue creation, and an unclamped `Exp()`*

**Executables** — [linux/gnu](https://github.com/odav/swatplus/releases/download/61.0.2.105-odav/swatplus-61.0.2.105-odav-gnu-lin_x86_64-Rel.zip) · [linux/ifx](https://github.com/odav/swatplus/releases/download/61.0.2.105-odav/swatplus-61.0.2.105-odav-ifx-lin_x86_64-Rel.zip) · [mac arm64/gnu](https://github.com/odav/swatplus/releases/download/61.0.2.105-odav/swatplus-61.0.2.105-odav-gnu-mac_arm64-Rel.zip) · [mac x86_64/ifort](https://github.com/odav/swatplus/releases/download/61.0.2.105-odav/swatplus-61.0.2.105-odav-ifo-mac_x86_64-Rel.zip) · [windows/gnu](https://github.com/odav/swatplus/releases/download/61.0.2.105-odav/swatplus-61.0.2.105-odav-gnu-win_amd64-Rel.zip)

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

## 4. What moves model output — and why

Two independent mechanisms, and some releases carry both.

**Code** — a `src/` change alters results for *any* deck that meets the stated condition,
including decks you maintain yourself. §4.1.

**Reference data** — a `refdata/` change alters the *inputs* of a shipped fixture, so that
fixture's results and its regression baselines move even under byte-identical code. Your
own decks are untouched by these. §4.2.

The distinction matters when a fixture comparison comes out different and you need to know
whether the model changed or the deck did. It also matters in the other direction: a
`refdata/` line count says nothing about whether anything in it is read. Of the nine
releases in this range that touch `refdata/`, only five change an input the model actually
consumes.

### 4.1 Source changes that move output

| Release | PR | Affected datasets | Effect |
|---|---|---|---|
| .90 | #135 | All `cswat=1` with `mathers_method` on | Humus pools sized from soil texture instead of fixed fractions |
| .91 | #136 | All `cswat=1` | Every humus pool ~5.3% larger (`frac_seq` multiplier removed) |
| .92 | #137 | All `cswat=1` with `mathers_method` on | Regression moved slow → passive pool; passive `%m`/`%n`/`%p` read a stale `hs%c` |
| .92 | #138 | All `cswat=1` | Litter pools ~105% of layer carbon → 5% (factor ~21) |
| .93 | #144 | All `cswat=1` with `mathers_method` on | Unit errors fixed; low-texture branch reachable for the first time |
| .94 | #145 | All `cswat=1` with `mathers_method` on | Pool fractions now sum to 1 on the normal path |
| .95 | #146, #147 | All `cswat=1` | Structural C no longer lost to a N field (~82.5% of manure/fertilizer structural C) |
| .96 | #148 | Any using `graz` | Grazing manure now from manure DB, surface-only |
| .97 | #149 | All `cswat=1` | Less soil C sequestered; −5.9% top-300 mm by 2025 (Clayton) |
| .99 | #151 | Multi-graze-op, multi-day grazing | Biomass on grazed HRUs up to ~27% |
| .99 | #153 | All `cswat=1` | Calibration-breaking; yields +39–80% |
| .100 | #154 | `lum.dtl` with `irr_year` | Irrigation 1,066 → 22,352 mm / 36 yr (test case) |
| .101 | #155 | All | Carbon input format replaced; legacy decks abort |
| .102 | #156 | All `cswat=1` | Calibration-breaking; N creation +13,069 → −1.7 kg N/ha |
| .103 | #157 | `Ames_sub1` only | Basin soil C +2.9%; baselines need regenerating |
| .104 | #158 | Any multi-crop rotation | Corn +1.6 to +6.9%; ET up, percolation down |
| .105 | #159 | Multi-plant communities running a `residue` harvest; any residue harvest with the crop below `bm_min` | Residue no longer removed from — or created on — the wrong plant; pools below `bm_min` no longer inflated |

**None of the `.90`–`.95` entries was quantified by its PR** — all six releases have empty
PR bodies, and the effects above were derived from the diffs. They are nonetheless the
releases most likely to invalidate an older `cswat=1` calibration, because they change the
*initial* pool sizes rather than a daily rate: a run started under `.90` and one started
under `.94` do not begin from the same soil. `.98` is the one release in the range with no
source change at all, and its reference-data edits turn out to be read-inert — see §4.2.

### 4.2 Reference-data changes

Nine releases touch `refdata/`. The column that matters is **Input?** — whether the model
actually reads what changed. Where it is *no*, the fixture's output is unaffected however
large the diff.

| Release | Files | Deck(s) | Input? | What it does |
|---|---|---|---|---|
| .90 | `Ames_sub1/carb_coefs.cbn` | Ames_sub1 | **Yes** | Adds `mathers_method 1`, switching the fixture onto the new texture-driven pool initialization introduced by the same PR. The header comment is also corrected from `cswat == 2 or cswat == 3` to `cswat == 0 or cswat == 1` |
| .91 | `Ames_sub1/carb_coefs.cbn`, `Ames_sub1/codes.bsn` | Ames_sub1 | **Yes** / no | The `.cbn` `org_frac` row is renamed `frac_seq` → `frac_litter` and its first value 0.95 → 0.05 — the companion edit the new reader requires, not an independent retune. The `codes.bsn` edit (`cn` 2 → 0) is **inert**: `bsn_cc%cn` is declared `!! not used` at `basin_module.f90:42` and appears nowhere else in `src/` |
| .92 | `Ames_sub1/carb_coefs.cbn` | — | No | Comment-only. Ten lines of explanation added for `org_frac` and the consolidation factors, and "slow pool" corrected to "passive pool" in the `mathers_method` note to match the code change. No value changes |
| .93 | `Ames_sub1/carb_coefs.cbn`; 48 new `IA-Clayton_Test_Case/*` | Ames_sub1 | **Yes — and easy to miss** | See the note below |
| .96 | `Ames_sub1/manure_db.frt`, `Ames_sub1/manure_om.frt` | — | No, in practice | Twelve `*_fr` fresh-manure rows **appended** to each, so `graze.ops` names crosswalk to the manure database. Purely additive, and neither shipped deck runs a `graz` operation — `management.sch` contains no `graz` line in `Ames_sub1` or `IA-Clayton_Test_Case` — so no fixture output moves |
| .97 | 58 deletions | — | No | 55 checked-in *model output* files under `Ames_sub1` (`basin_*.txt`, `hru_*.txt`, `*.out`), 2 under `Osu_1hru`, plus `IA-Clayton_Test_Case/READ.me.txt`. This is where the −59,923 lines come from. No input file is touched |
| .98 | `Ames_sub1/.testfiles.tst` (new), `Ames_sub1/manure_om.frt`, `IA-Clayton_Test_Case/fertilizer.frt`, `IA-Clayton_Test_Case/manure_om.frt` | — | No | `Northern Plains_…` → `Northern_Plains_…` and similar, in the **trailing description column only**. Read-inert both ways: `fert_parm_read` does `read (107,*) fertdb(it)` into a six-field type and discards the rest of each record, so the description is never parsed at all; `manure_orgmin_read` does read it, but `manure_om%description` is assigned at `manure_orgmin_read.f90:50` and referenced nowhere else in `src/`. `.testfiles.tst` is the test-harness manifest, replacing the `.testfiles.txt` deleted in `.97` |
| .101 | 17 files across all three decks | all three | **Yes — format replacement** | `carb_coefs.cbn` deleted; `carbon.bsn` and `carbon_lyr.bsn` added for `Ames_sub1` and `IA-Clayton_Test_Case`; `codes.bsn`, `file.cio`, `parameters.bsn` and `print.prt` edited. `Osu_1hru` additionally gains `om_water.ini` and `plant.ini`, with `cal_parms.cal` and `wetland.wet` edited. Every deck's carbon inputs are re-expressed |
| .103 | `Ames_sub1/soil_test.sol` (new) | Ames_sub1 | **Yes** | The fixture now supplies measured soil test data, so the reader restored by the same PR fires and `soils_test_adjust` overwrites `bd`, `cbn` and texture over the tested depths. Quantified in §3: basin soil C +2.9%, corn yield −0.06% |

No `refdata/` change at all in `.94`, `.95`, `.99`, `.100`, `.102`, `.104` or `.105` — those
releases move output through code alone.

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

## 5. Appendix — verification record

**Commit attribution.** Every non-merge commit in `61.0.2.89-odav..61.0.2.105-odav` was
assigned to exactly one PR. Per-release counts (range total = attributed total):

```
.90    4 = 4      .95    7 = 7      .100   2 = 2
.91    4 = 4      .96    1 = 1      .101  30 = 30
.92    5 = 5      .97    9 = 9      .102   4 = 4
.93  783 = 783    .98   11 = 11     .103   5 = 5
.94    1 = 1      .99    8 = 8      .104   3 = 3
                                    .105   2 = 2
```

**File-set reconciliation.** For each release, the union of per-PR `src/` + `refdata/`
file sets was compared against the net `tag_prev..tag_cur` diff. All 16 releases: zero
extra files, zero missing files.

```
.90   net=4    prunion=4     .97   net=94   prunion=94
.91   net=5    prunion=5     .98   net=4    prunion=4
.92   net=2    prunion=2     .99   net=19   prunion=19
.93   net=55   prunion=55    .100  net=2    prunion=2
.94   net=1    prunion=1     .101  net=61   prunion=61
.95   net=10   prunion=10    .102  net=2    prunion=2
.96   net=7    prunion=7     .103  net=4    prunion=4
                             .104  net=4    prunion=4
                             .105  net=4    prunion=4
```

**Excluded merges.** PR #208 (`37458be`, 2026-05-20) and PR #209 (`5ccf6f0`, 2026-05-22),
both back-merges from `odav/main` into the contributing fork, appear on the first-parent
chain between `.90` and `.91` but introduce no new commits. Their diffs against their
first parents show 14 and 4 files respectively; all of that content was already released
in `.89` and `.90`.

**Release tag commits.**

```
.90  53103d16   PR #135      .98   87d4b0cd   PR #150
.91  203aa66e   PR #136      .99   16a18294   PR #153
.92  4e3b1b63   PR #138      .100  0325266    PR #154
.93  a989a209   PR #144      .101  64017b0    PR #155
.94  ee917117   PR #145      .102  ab6f6ab    PR #156
.95  a4466e89   PR #147      .103  e61515c    PR #157
.96  918eb3b7   PR #148      .104  7a90487    PR #158
.97  f256eba7   PR #149      .105  743f122    PR #159
```

**Sources.** Git history of `github.com/odav/swatplus` at `61.0.2.105-odav`
(`743f122`), and PR titles and bodies from the GitHub REST API
(`/repos/odav/swatplus/pulls/{135..159}`). Descriptions of PRs with empty bodies
(#135–#138, #139–#142, #144–#147, #150, #155) were derived by reading the commit
messages and diffs directly.
