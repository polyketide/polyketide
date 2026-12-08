# polyketide

Deterministic Python tooling for enzymology, protein engineering, structural biology, wet-lab data parsing, and reproducible research workflows.

Every package below is built around local/offline execution over sensitive research data, explicit refusal when inputs are insufficient (`flag, never fabricate`), and self-tests that verify the checks can still fail.

![polyketide open-source scientific Python toolkit map](assets/toolkit_map.svg)

## Interactive Browser Apps (Mode A: Zero-Install Web · Mode B: CLI `--html`)

Users can either run these tools **directly in a browser with zero installation** (`EN / 日本語` toggle; pure-stdlib packages execute locally in browser memory via WebAssembly with `0` bytes uploaded) or pass `--html report.html` on the command line to emit a **zero-CDN standalone offline HTML report**:

| Live Web App (Zero-Install) | Mode | What you can try in browser right now |
| :--- | :--- | :--- |
| [**protbench Web App**](https://polyketide.github.io/protbench/) | Local Python WASM + `--html` | Drag & drop any Sanger `.ab1` trace for 4-color zoomable chromatogram & mixed-peak QC, or paste a FASTA for biophysical preflight |
| [**enzfit Web App**](https://polyketide.github.io/enzfit/) | Local Python WASM + `--html` | Fit multi-batch Michaelis–Menten curves with profile-SSR 95% confidence intervals and test sub-$K_m$ / $F$-test refusal gates |
| [**clonebench Web App**](https://polyketide.github.io/clonebench/) | Local Python WASM + `--html` | Design partial-overlap / QuikChange mutagenesis primers (SantaLucia $T_m$) and verify circular overlap assemblies |
| [**prottopo Web App**](https://polyketide.github.io/prottopo/) | Local Python WASM + `--html` | Live-edit declarative protein topology layout specs (Dijkstra orthogonal routing) and render ESPript-style MSA SVGs |
| [**ligplot2d Viewer**](https://polyketide.github.io/ligplot2d/) | Interactive SVG + `--html` | Inspect 2D protein–ligand diagrams with bidirectional residue hover highlighting across H-bonds, hydrophobic contacts & near-misses |
| [**catgeom Dashboard**](https://polyketide.github.io/catgeom/) | Interactive UI + `--html` | Sweep NAC bond-forming distance cutoffs live across crystal copies and inspect 3D CIP stereochemistry & metal coordination shells |
| [**artifactaudit Portal**](https://polyketide.github.io/artifactaudit/) | Local Python WASM + Citation Graph | Run deterministic manuscript/SI numeric reconciliation & egress checks, or drop `.bib`/`.ris`/`.json` into the offline citation graph |

## Open-Source Research Tooling

| Repository | Focus | Web App | Dependencies | CI |
| :--- | :--- | :---: | :--- | :--- |
| [**molcharge**](https://github.com/polyketide/molcharge) | Offline net charge vs. pH, ionisable pKa sites, and pI from SMILES (Dimorphite-DL 2.1.0 + RDKit) | CLI + SVG | RDKit, Dimorphite-DL | [![ci](https://github.com/polyketide/molcharge/actions/workflows/ci.yml/badge.svg)](https://github.com/polyketide/molcharge/actions/workflows/ci.yml) |
| [**catgeom**](https://github.com/polyketide/catgeom) | Catalytic geometry & reactive trajectory evaluator for enzyme–ligand complexes (RMSD, 3D CIP, metal shell, covalent bonds, NAC sweep, Bürgi–Dunitz angle, prochiral face) | [**Live UI**](https://polyketide.github.io/catgeom/) | RDKit | [![ci](https://github.com/polyketide/catgeom/actions/workflows/ci.yml/badge.svg)](https://github.com/polyketide/catgeom/actions/workflows/ci.yml) |
| [**lownbo**](https://github.com/polyketide/lownbo) | Low-N Bayesian optimization (`N < 5` space-filling guard), zero-variance constant-block stripping, LOO-$R^2$ ablation, ParEGO, and two-wave regional recombination | CLI + JSON | NumPy, SciPy, scikit-learn | [![ci](https://github.com/polyketide/lownbo/actions/workflows/ci.yml/badge.svg)](https://github.com/polyketide/lownbo/actions/workflows/ci.yml) |
| [**enzfit**](https://github.com/polyketide/enzfit) | Variable-projection joint Michaelis–Menten kinetics with profile-SSR 95% intervals, ICH M10 linearity gates, and 9 biophysical interaction sensors | [**Live WASM**](https://polyketide.github.io/enzfit/) | Standard library only | [![ci](https://github.com/polyketide/enzfit/actions/workflows/ci.yml/badge.svg)](https://github.com/polyketide/enzfit/actions/workflows/ci.yml) |
| [**prottopo**](https://github.com/polyketide/prottopo) | Declarative protein secondary-structure topology diagrams with Dijkstra orthogonal connector routing and ESPript-style annotated MSA SVGs | [**Live WASM**](https://polyketide.github.io/prottopo/) | Standard library only | [![ci](https://github.com/polyketide/prottopo/actions/workflows/ci.yml/badge.svg)](https://github.com/polyketide/prottopo/actions/workflows/ci.yml) |
| [**ligplot2d**](https://github.com/polyketide/ligplot2d) | Scriptable LigPlot-style 2D protein–ligand interaction diagrams as editable SVG, contacts TSV, and interactive HTML | [**Live UI**](https://polyketide.github.io/ligplot2d/) | gemmi, RDKit, NumPy, SciPy | [![ci](https://github.com/polyketide/ligplot2d/actions/workflows/ci.yml/badge.svg)](https://github.com/polyketide/ligplot2d/actions/workflows/ci.yml) |
| [**labio**](https://github.com/polyketide/labio) | Zero-GUI parsers for wet-lab instrument exports: GraphPad `.prism`, LightCycler `-dF/dT` melt $T_m$, Shimadzu HPLC & LLS-SNIP baselines, and binary Windows `.emf` chromatograms | CLI + JSON | NumPy | [![ci](https://github.com/polyketide/labio/actions/workflows/ci.yml/badge.svg)](https://github.com/polyketide/labio/actions/workflows/ci.yml) |
| [**protbench**](https://github.com/polyketide/protbench) | Sequence biophysical preflight, A280/cofactor concentration & aliquot planner, and pure-Python Sanger `.ab1` 4-color chromatogram QC & linker verification | [**Live WASM**](https://polyketide.github.io/protbench/) | Standard library only | [![ci](https://github.com/polyketide/protbench/actions/workflows/ci.yml/badge.svg)](https://github.com/polyketide/protbench/actions/workflows/ci.yml) |
| [**clonebench**](https://github.com/polyketide/clonebench) | Bench calculators for PCR, mutagenesis primers, molar ratios, overlap assembly, and SnapGene `.dna` files | [**Live WASM**](https://polyketide.github.io/clonebench/) | Standard library only | [![ci](https://github.com/polyketide/clonebench/actions/workflows/ci.yml/badge.svg)](https://github.com/polyketide/clonebench/actions/workflows/ci.yml) |
| [**pymol-figure-kit**](https://github.com/polyketide/pymol-figure-kit) | Headless PyMOL pocket-cutaway drivers with measured geometry gates and JSON sidecars | Headless CLI | PyMOL, NumPy, Pillow | [![selftest](https://github.com/polyketide/pymol-figure-kit/actions/workflows/ci.yml/badge.svg)](https://github.com/polyketide/pymol-figure-kit/actions/workflows/ci.yml) |
| [**artifactaudit**](https://github.com/polyketide/artifactaudit) | Artifact-integrity checks, literature verification, interactive offline citation graph, and host confinement for unpublished research data | [**Live WASM**](https://polyketide.github.io/artifactaudit/) | Standard library only | [![ci](https://github.com/polyketide/artifactaudit/actions/workflows/ci.yml/badge.svg)](https://github.com/polyketide/artifactaudit/actions/workflows/ci.yml) |
| [**guardset**](https://github.com/polyketide/guardset) | Pre-commit checks for LLM-introduced repository errors, with health checks that verify every guard fires | Git Hook CLI | Standard library only | [![ci](https://github.com/polyketide/guardset/actions/workflows/ci.yml/badge.svg)](https://github.com/polyketide/guardset/actions/workflows/ci.yml) |

### Other Public Projects

- [**catmed**](https://github.com/polyketide/catmed) — Evidence-referenced feline health guides whose CI rebuilds the PubMed archive on every push and checks 938 verbatim excerpts byte-for-byte ([**Live Web Portal**](https://polyketide.github.io/catmed/)).
