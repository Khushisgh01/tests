# animint2 Qualification Tests

My qualification test solutions for the **animint2** GSoC project.

**Contributor:** Khushi (`@Khushisgh01`)

## 1. Easy Test — Earthquakes in and around India

Four linked `animint2` plots of M4.5+ earthquakes in and around India (2007–2026): annual counts, coastline map, depth vs. magnitude, and cumulative magnitude–frequency (`log10` y-axis), animated over `year` (3 s).

- [Live Visualization](https://khushisgh01.github.io/india-earthquakes-viz/)
- [Source Code](https://github.com/Khushisgh01/india-earthquakes-src)
- [R Script](https://github.com/Khushisgh01/india-earthquakes-src/blob/main/india_earthquakes.R)
- [Visualization Repo](https://github.com/Khushisgh01/india-earthquakes-viz)

**Key details:** 8,098 USGS quakes (2007–2026; 1 incomplete 2006 row dropped); intermediate-depth quakes cluster in the Hindu Kush, India–Myanmar, and Sumatra; 39.3% (3,182) are fixed at USGS's 10 km default depth; only 2 exceed 300 km. All `stopifnot()` checks in `tests/validate.R` pass. Deployed with `animint2pages()`.

**`ggplot2` conflict** (R 4.6.2, `ggplot2` 4.0.5): loading `ggplot2` after `animint2` overwrote 15 S3 methods and masked core functions, causing:
```text
Error in animint2dir(x, x$out.dir, ...) :
  list items must be ggplots or option lists, problem: p
```
Fix: restart R and load only `library(animint2)`.

## 2.1 Medium Test — Moving Block (Solar Cycles)

Interactive `animint2` port of `animation::moving.block()` on R's built-in `sunspot.month` dataset (1749–2024.8), comparing **9, 11, and 13-year** sliding windows over 132 steps (every 24 months) with three linked plots: full series, inside-the-block zoom, and block-mean summary with clickable `geom_tallrect` step bands and length lines.

- [Live Visualization](https://khushisgh01.github.io/moving-block-viz/)
- [Source Code](https://github.com/Khushisgh01/moving-block-src)
- [R Script](https://github.com/Khushisgh01/moving-block-src/blob/main/moving_block.R)
- [Visualization Repo](https://github.com/Khushisgh01/moving-block-viz)
- [Original Animation](https://yihui.org/animation/example/moving-block/)

**Key details:** All 396 blocks pass built-in `stopifnot()` checks (length, bounds, step coverage, exact means and peaks). All lengths peak at **398.2**; mean ranges are **16.4–148.7** (9 yr), **24.1–135.4** (11 yr), and **29.4–145.9** (13 yr). Animated over `step` (800 ms) and deployed with `animint2pages()`.

### 2.2 Ecological Death Simulation

Interactive port of `animation::ecol.death.sim()` exploring the stochastic evolution of two competing plant species on a **10 × 10 grid**. Each step randomly selects a plant for death and replaces it according to the remaining species proportions.

- [Live Visualization](https://khushisgh01.github.io/ecol-death-sim-viz/)
- [Source Code](https://github.com/Khushisgh01/ecol-death-sim-src)
- [R Script](https://github.com/Khushisgh01/ecol-death-sim-src/blob/main/ecol_death_sim.R)
- [Visualization Repo](https://github.com/Khushisgh01/ecol-death-sim-viz)

**Key details:** 100 plants, two species initially containing 50 plants each, and 300 reproducible simulation steps using `set.seed(1)`. Includes a linked field visualization, population trajectories, clickable step selection and hover tooltips.

**Validation:** Built-in `stopifnot()` checks verify population conservation, valid death-cell selection and species-count changes of at most one per step.

## 3. Medium-Hard Test — Animint2 Animation Gallery

A reproducible R Markdown gallery organizing all 28 animation ports collected from the official Animint wiki across six categories, alongside a separate gallery of my own visualizations.

- [Personal Gallery](https://khushisgh01.github.io/animint-gallery/)
- [Animation Ports Gallery](https://khushisgh01.github.io/animint-gallery/ports.html)
- [Gallery Source](https://github.com/Khushisgh01/animint-gallery/tree/gh-pages)

**Key details:** Automated wiki extraction, contributor attribution, searchable and sortable entries, category filters, 11 available animation previews, and preservation of legacy entries with missing screenshots.

**Validation:** All gallery completeness and integrity checks passed. Successfully integrated `animint2::update_gallery()` and deployed through GitHub Pages.

## 4. Hard Test — Moving Block Chunk Equivalence

A `testthat` renderer test using Chromote and `animint2HTML()`, inspired by my Medium Test, verifying rendering equivalence between chunked and unchunked layers.

- [Live Visualization](https://khushisgh01.github.io/moving-block-hard-test-viz/)
- [Test Source](https://github.com/Khushisgh01/animint2/blob/test-moving-block-chunk-equivalence/tests/testthat/test-renderer3-moving-block-chunks.R)
- [Visualization Repo](https://github.com/Khushisgh01/moving-block-hard-test-viz)
- Demo Video: Pending verification.

**Coverage:** Chunk metadata, exact observation IDs, SVG coordinate equivalence, window expansion/contraction, state restoration, selector-order independence and asynchronous download synchronization.

**Validation:** 69/69 assertions passed across five consecutive runs with zero warnings or skips. Two negative controls produced 6 and 4 expected failures, respectively. All 69 assertions passed after restoration. No production code modified.
