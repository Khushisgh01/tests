# animint2 Qualification Tests

My qualification test solutions for the **animint2** GSoC project.

**Contributor:** Khushi (`@Khushisgh01`)

## 1. Easy Test — Earthquakes in and around India

Interactive visualization of M4.5+ earthquakes in and around India (2007–2026) using four linked `animint2` plots: annual counts, coastline map, depth vs. magnitude, and cumulative magnitude–frequency (`N(M >= m)` on a `log10` axis), with a 3-second animation over `year`.

- [Live Visualization](https://khushisgh01.github.io/india-earthquakes-viz/)
- [Source Code](https://github.com/Khushisgh01/india-earthquakes-src)
- [R Script](https://github.com/Khushisgh01/india-earthquakes-src/blob/main/india_earthquakes.R)
- [Visualization Repo](https://github.com/Khushisgh01/india-earthquakes-viz)

**Key details:**
- Data: USGS Earthquake Catalog (8,098 quakes, 2007–2026; 1 incomplete 2006 record excluded).
- Intermediate-depth quakes (70–300 km) cluster in the Hindu Kush, India–Myanmar, and Sumatra; 39.3% (3,182) have depth fixed at USGS's 10 km default, and only 2 exceed 300 km.
- Validation: `tests/validate.R` passes all `stopifnot()` checks (`All validation checks passed.`).
- Deployed to a separate GitHub Pages repo with `animint2pages()`.


## 2. Medium Test

Planned — will be added under `medium/`.

## 3. Hard Test

Planned — will link to the `animint/animint2` fork branch and PR.
