# polyketide

Deterministic Python tooling for enzymology, protein engineering, structural biology, wet-lab data parsing, and reproducible research workflows.

Every package below is built around local/offline execution over sensitive research data, explicit refusal when inputs are insufficient (`flag, never fabricate`), and self-tests that verify the checks can still fail.

![polyketide open-source scientific Python toolkit map](assets/toolkit_map.svg)

## Open-Source Research Tooling

| Repository | Focus | Dependencies | CI |
| :--- | :--- | :--- | :--- |
| [**molcharge**](https://github.com/polyketide/molcharge) | Offline net charge vs. pH, ionisable pKa sites, and pI from SMILES (Dimorphite-DL 2.1.0 + RDKit) | RDKit, Dimorphite-DL | [![ci](https://github.com/polyketide/molcharge/actions/workflows/ci.yml/badge.svg)](https://github.com/polyketide/molcharge/actions/workflows/ci.yml) |
| [**catgeom**](https://github.com/polyketide/catgeom) | Catalytic geometry & reactive trajectory evaluator for enzyme–ligand complexes (RMSD, 3D CIP, metal shell, covalent bonds, NAC sweep, Bürgi–Dunitz angle, prochiral face) | RDKit | [![ci](https://github.com/polyketide/catgeom/actions/workflows/ci.yml/badge.svg)](https://github.com/polyketide/catgeom/actions/workflows/ci.yml) |
| [**lownbo**](https://github.com/polyketide/lownbo) | Low-N Bayesian optimization (`N < 5` space-filling guard), zero-variance constant-block stripping, LOO-$R^2$ ablation, ParEGO, and two-wave regional recombination | NumPy, SciPy, scikit-learn | [![ci](https://github.com/polyketide/lownbo/actions/workflows/ci.yml/badge.svg)](https://github.com/polyketide/lownbo/actions/workflows/ci.yml) |
| [**enzfit**](https://github.com/polyketide/enzfit) | Variable-projection joint Michaelis–Menten kinetics with profile-SSR 95% intervals, ICH M10 linearity gates, and 9 biophysical interaction sensors (MST, SPR, ITC, CSP, HDX, XL-MS, FRET, AFM, proximity) | Standard library only | [![ci](https://github.com/polyketide/enzfit/actions/workflows/ci.yml/badge.svg)](https://github.com/polyketide/enzfit/actions/workflows/ci.yml) |
| [**prottopo**](https://github.com/polyketide/prottopo) | Declarative protein secondary-structure topology diagrams with Dijkstra orthogonal connector routing and ESPript-style annotated MSA SVGs | Standard library only | [![ci](https://github.com/polyketide/prottopo/actions/workflows/ci.yml/badge.svg)](https://github.com/polyketide/prottopo/actions/workflows/ci.yml) |
| [**ligplot2d**](https://github.com/polyketide/ligplot2d) | Scriptable LigPlot-style 2D protein–ligand interaction diagrams as editable SVG + contacts TSV | gemmi, RDKit, NumPy, SciPy | [![ci](https://github.com/polyketide/ligplot2d/actions/workflows/ci.yml/badge.svg)](https://github.com/polyketide/ligplot2d/actions/workflows/ci.yml) |
| [**labio**](https://github.com/polyketide/labio) | Zero-GUI parsers for wet-lab instrument exports: GraphPad `.prism`, LightCycler `-dF/dT` melt $T_m$, Shimadzu HPLC & LLS-SNIP baselines, and binary Windows `.emf` chromatograms | NumPy | [![ci](https://github.com/polyketide/labio/actions/workflows/ci.yml/badge.svg)](https://github.com/polyketide/labio/actions/workflows/ci.yml) |
| [**protbench**](https://github.com/polyketide/protbench) | Sequence biophysical preflight, A280/cofactor concentration & aliquot planner, and pure-Python Sanger `.ab1` trace QC & linker verification | Standard library only | [![ci](https://github.com/polyketide/protbench/actions/workflows/ci.yml/badge.svg)](https://github.com/polyketide/protbench/actions/workflows/ci.yml) |
| [**clonebench**](https://github.com/polyketide/clonebench) | Bench calculators for PCR, mutagenesis primers, molar ratios, overlap assembly, and SnapGene `.dna` files | Standard library only | [![ci](https://github.com/polyketide/clonebench/actions/workflows/ci.yml/badge.svg)](https://github.com/polyketide/clonebench/actions/workflows/ci.yml) |
| [**pymol-figure-kit**](https://github.com/polyketide/pymol-figure-kit) | Headless PyMOL pocket-cutaway drivers with measured geometry gates and JSON sidecars | PyMOL, NumPy, Pillow | [![selftest](https://github.com/polyketide/pymol-figure-kit/actions/workflows/ci.yml/badge.svg)](https://github.com/polyketide/pymol-figure-kit/actions/workflows/ci.yml) |
| [**artifactaudit**](https://github.com/polyketide/artifactaudit) | Artifact-integrity checks, literature verification, and host confinement for unpublished research data | Standard library only | [![ci](https://github.com/polyketide/artifactaudit/actions/workflows/ci.yml/badge.svg)](https://github.com/polyketide/artifactaudit/actions/workflows/ci.yml) |
| [**guardset**](https://github.com/polyketide/guardset) | Pre-commit checks for LLM-introduced repository errors, with health checks that verify every guard fires | Standard library only | [![ci](https://github.com/polyketide/guardset/actions/workflows/ci.yml/badge.svg)](https://github.com/polyketide/guardset/actions/workflows/ci.yml) |

### Other Public Projects

- [**catmed**](https://github.com/polyketide/catmed) — Evidence-referenced feline health guides whose CI rebuilds the PubMed archive on every push and checks 938 verbatim excerpts byte-for-byte ([site](https://polyketide.github.io/catmed/)).
