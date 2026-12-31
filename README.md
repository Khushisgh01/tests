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

## 2. Medium Test

Planned

## 3. Hard Test

Planned
