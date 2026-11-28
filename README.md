# fsQCA Calibrator for Likert data

*🇬🇧 English · [🇪🇸 Español](README.es.md)*

A methodological support tool that takes a file of 5-point Likert responses all the way to
an appendix ready for a doctoral dissertation: measurement validation, aggregation, direct
fuzzy calibration, necessity and sufficiency, Boolean minimisation and a robustness sweep.

**It reimplements no statistical computation.** It wraps `QCA`, `SetMethods`, `psych`,
`lavaan` and `NCA` — peer-reviewed, citable packages. What it contributes is what the
compared universe of tools does not document: validating reliability *before* averaging,
diagnosing the ceiling effect, requiring that every anchor be justified, and leaving a
written trace of that justification in the report.

"Not documented" is not "does not exist", and this repository draws that line itself: in
[`docs/estado-del-arte.md`](docs/estado-del-arte.md) all 14 compared tools are recorded as
`no_verificado` for `validacion_medida`, and that code **is not equivalent to `no`**.

## What external evidence exists, and what does not

The engine has been **contrasted against eight published studies**, through the package's
public functions and over the data those studies deposited: the six modules — calibration,
necessity, truth table, minimisation, fit and robustness — reproduce their published results.
[`docs/validacion-integral.md`](docs/validacion-integral.md) gives every figure with the
table it came from and the deviation measured.

That coverage is **modular**. The frozen corpus holds **zero Level A studies** — no published
study allows the whole Likert/multi-item chain to be reproduced end to end — and **nine Level
B**, which cover isolated modules. **There is no integral external validation of the complete
workflow**, and modular coverage is not added up to simulate one. The search behind that
finding is closed and frozen in
[`docs/validacion/busqueda-ampliada.md`](docs/validacion/busqueda-ampliada.md).

The same report carries, in the same body text, what did **not** reproduce, and the
**twenty-two defects the exercise found in this tool** — all of them closed, each with the
mutation that turns a test red.

## Status

[![tests](https://github.com/jnverbel/fsqca-calibrador/actions/workflows/pruebas.yml/badge.svg)](https://github.com/jnverbel/fsqca-calibrador/actions/workflows/pruebas.yml)

**Complete and working.** The suites hold
**1,091 engine tests** and **87 interface tests**,
none of them skipped, behind an eight-step Shiny interface and a Quarto report in HTML and
Word. Those two figures are not typed by hand: the CI job that runs each suite requires the
README to publish the count it has just measured, exactly once.

The calibration is **checked against a published result**: it reproduces the fuzzy
calibration Ragin published for the Lipset (1959) data, to the precision at which that
figure is published, and the recovered crossover points match the study's thresholds.

Both suites run on Linux on every push, on the environment rebuilt from `renv.lock`. The
workflow fails if a skipped test appears: a skipped test is a test that does not exist.

```sh
Rscript -e 'testthat::test_local("pkg/calibraqca")'  # the engine
Rscript tests/interfaz.R                             # the interface, in a browser
```

Every numeric constant in the engine is tabulated in
[`docs/especificacion.md`](docs/especificacion.md) together with the mutation that must turn
a specific test red. A constant that survives its mutation is a constant without a test.

**It runs on the researcher's own machine**, by double-clicking. Jargon-free instructions
for them in [`INSTALL.md`](INSTALL.md). The only prerequisite is installing R once.

## A note on language

The interface, the generated report and the source identifiers are in **Spanish**, on
purpose: this tool exists for the Spanish-speaking social-science researcher who today has
nothing to validate reliability with before averaging. The documentation an outside reader
needs — this README, the installation guide and the development guide — is in **English**.

Exported function names (`calibrar()`, `nueva_bitacora()`, `semaforo`) are Spanish and will
stay Spanish. The [specification](docs/especificacion.md) is in Spanish too; it opens with
an English summary of how to read its tables.

## Running it

Always from the repository root — that is where the `.Rprofile` that activates `renv` lives.

```bash
Rscript app/app.R                                   # the application
Rscript -e 'testthat::test_local("pkg/calibraqca")' # the tests
quarto render informe/informe.qmd                   # the report
```

Full instructions, deployment included: [`docs/development.md`](docs/development.md).

## Documentation

| Document | Contents | Language |
|---|---|---|
| [`INSTALL.md`](INSTALL.md) | For the researcher: install R and open the tool | English |
| [`INSTALAR.md`](INSTALAR.md) | The same, for the Spanish-speaking researcher | Spanish |
| [`docs/development.md`](docs/development.md) | For development: run it, build the report, deploy | English |
| [`docs/como-ejecutar.md`](docs/como-ejecutar.md) | Development log with the local-environment detail | Spanish |
| [`docs/especificacion.md`](docs/especificacion.md) | Architecture, the 8 steps, the 36 alerts, project-file schema, report and test plan | Spanish, English summary |
| [`docs/validacion-integral.md`](docs/validacion-integral.md) | External validation: what was contrasted against published studies, with which figures, and what is left out | Spanish, English summary |
| [`docs/auditoria-setmethods-4.1.md`](docs/auditoria-setmethods-4.1.md) | Audit of `SetMethods` 4.1 and `admisc` 0.40: 9 broken loops, algebraic detector, `rob.cases()` root cause, and verification on published theses | Spanish, English summary |
| [`docs/referencias/`](docs/referencias/) | `fuzzy_likert_5.R` and the reprexes for the upstream bug reports | R source |

> `fuzzy_likert_5.R` is **a different methodological route** (fuzzy Delphi with triangular
> numbers), not the engine's starting point. See section 0.4 of the specification.

## Upstream bug reports

Work on this tool surfaced defects in the packages it wraps. Each one is documented with a
reproducible example under [`docs/referencias/`](docs/referencias/):

- `SetMethods` 4.1 — the `for (i in length(test_sol))` loop appears in **9 loops across
  5 functions** (`rob.fit`, `rob.xyplot`, `rob.evaluation`, `robust.intersections`,
  `robust.rank`) and silently corrupts `RF_SC_minTS`, `RF_SC_maxTS`, `RCR_typ`, `RCR_dev`,
  `RCC_Rank`, and `rob.xyplot()` whenever ≥3 test solutions are supplied (introducing a
  systematic optimistic bias and an algebraic detector `RF_SC_minTS <= RF_cov * RF_cons`,
  verified across 8 open-access 2024–2026 studies: 3 mathematically confirmed violations
  —including Paykani & Oana (2024, *BMC Public Health*), Holstead et al. (2026,
  *Environmental Policy and Governance*), and Verdugo Rojas (2026, ICADE PhD dissertation)—
  plus 1 probable); `rob.ncutrange()` checks the wrong
  variable on line 57 (`n.cut.tl` inside the upper sweep) and aborts on low `max.runs`;
  `robust.rank()` writes `P[, 1] > -P[, 2]` on line 52. In addition, `rob.cases()` aborts on
  its own documented example due to a scoping regression in `admisc::negate()` (`admisc >= 0.38`,
  wrapper around `invert()`). Reported twice by email to the maintainer with no reply, and since
  2026-11-05 as a public issue
  ([nenaoana/SetMethods#1](https://github.com/nenaoana/SetMethods/issues/1)), still
  unanswered; full audit in [`docs/auditoria-setmethods-4.1.md`](docs/auditoria-setmethods-4.1.md)
  ([full reprex](docs/referencias/auditoria-setmethods-4.1-reprex.R),
  [`rob.fit` reprex](docs/referencias/robfit-solucion-media-ignorada.R)). The audit is
  available as a preprint: Núñez (2026), *Silent Optimistic Bias in QCA Robustness Testing*,
  SocArXiv, [doi:10.31235/osf.io/5jrha](https://doi.org/10.31235/osf.io/5jrha)
- `SetMethods` 4.1 — `esa()` excludes rows by writing directly into the `OUT` column of the
  truth-table object. That route leaves no trace in `tt$call`, so it does not survive a
  rebuild: if `minimize()` is then called with any truth-table-construction argument, the
  exclusions are dropped with no warning and the "enhanced" solution is not enhanced
  ([reprex](docs/referencias/esa-minimize-reprex.R))

The calibrator itself is not affected by either.

The second one was first reported against `QCA`
([issue #4](https://github.com/dusadrian/QCA/issues/4)). Its author replied that the
`minimize()` rebuild is **intended**, and pointed at the `esa()` hack as the thing to fix:
the supported route is `exclude=` or `change(tt, exclude = ...)`, which are recorded in
the call. The rebuild is not described as such, though: `?minimize` and the QCA book
document passing `truthTable()` arguments when the input is a data frame, not that a
truth table already built is rebuilt and replaced. The
[reprex of the `minimize()` behaviour](docs/referencias/qca-minimize-ncut-reprex.R) is
kept because it documents the mechanism, not because it is a defect of `QCA`.

## Division of responsibility

Development, deployment and maintenance are technical support. **The methodological
decisions — where the anchors come from and how they are justified — belong to the
researcher, because those are the ones defended before the committee.** The tool is designed
precisely to leave a documented record of each one.

## Licence

MIT. See [`LICENSE`](LICENSE). To cite it, see [`CITATION.cff`](CITATION.cff).
