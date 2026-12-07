# notadji

**Open, low-latency digital video link for drones (FPV and beyond): specification, RTL, firmware and reference models, all in one open repository.**

notadji is an attempt to design a drone video link in the open, from requirements to simulated modules. It contains:

- a written and audited specification: requirements, link budget, trade studies, and a claim audit that separates proven results from estimates;
- 33 modules with design specs, test plans and passing tests: RTL in SystemVerilog (Verilator, cocotb), firmware and reference models in Python and C;
- scripts that regenerate every derived number, the traceability matrix and a single PDF of the spec.

Keywords: FPV, drone video link, low latency, digital video, OFDM, SystemVerilog, Verilator, cocotb, open hardware.

**Maturity: research and simulation stage.** Nothing has run on real hardware yet; see [Status](#status) for exactly what is and is not done. Contributions and review are welcome, a good place to start is the open results in `design/README.md`.

## Contents

- `spec/` - requirements and design documents (Markdown, convertible to one PDF)
- `scripts/fetch_refs.sh`, `scripts/fetch_orgs.sh` - download reference open-source projects (372 repos, about 14 GB) into `reference/`; not committed, see `reference/MANIFEST.tsv` (pinned commits) and `reference/SKIPPED_LARGE.tsv`
- `scripts/link_budget.py`, `scripts/trace_matrix.py`, `scripts/build_pdf.sh` - link budget tables, generated traceability matrix, single-PDF build

## Status

- **Specification** (`spec/`): written and audited; `spec/12-claim-audit-and-feasibility.md` separates what is proven from what is an estimate.
- **Module designs and tests** (`design/`, `rtl/`, `tests/`, `fw/`): all 33 modules of `spec/18-development-plan.md` have a design specification and test plan, and an implementation with passing tests (RTL in SystemVerilog, simulated with Verilator and cocotb; firmware and reference models in Python and C; the control firmware of module 33 is 64-bit clean C built for x86-64 hosts and checked for AArch64). Per-module results: `design/README.md`.
- **Not done**: nothing has run on a target core or on real hardware; the hard video encoder (module 28) is only a behavioural stand-in; the custom codec has no RTL encoder or decoder (module 29 SL1 needs 6.8 to 7.6 times the bit rate of x264, module 32 SL2 about 1.9 to 2.0 times; luma only, synthetic motion); open results are listed in `design/README.md` (for example PHY-009 and PHY-014 not met as specified).

## Build the PDF

```
scripts/build_pdf.sh
```

Regenerates the traceability matrix, concatenates `spec/0*.md` and writes `build/notadji-spec.md` and `build/notadji-spec.pdf`. Requires `pandoc` and a LaTeX engine (`xelatex`, `pdflatex` or `lualatex`).

Run before every commit: `python3 -I scripts/audit_numbers.py` (recomputes every derived number in the spec and fails if the text disagrees),
`python3 -I scripts/trace_matrix.py` and `python3 -I scripts/claim_register.py` (regenerate the traceability matrix and the evidence register).
`scripts/build_pdf.sh` runs all three and builds the single PDF (needs pandoc and LaTeX).

Document map: see `spec/00-overview.md`. Start with `spec/12-claim-audit-and-feasibility.md` (what is proven, what is an estimate), then `spec/01-system-requirements.md`.
