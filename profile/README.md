<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/OncoSyn/.github/main/profile/assets/hero-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/OncoSyn/.github/main/profile/assets/hero-light.svg" />
    <img alt="OncoSyn — Turn tumour evidence into the next experiment. Model-agnostic R&amp;D workbench and Neoantigen Decision Audit. Research use only." src="https://raw.githubusercontent.com/OncoSyn/.github/main/profile/assets/hero-light.svg" width="100%" />
  </picture>
</p>

<p align="center"><a href="https://oncosyn.com"><strong>oncosyn.com</strong></a> &nbsp;·&nbsp; <a href="mailto:contact@oncosyn.com?subject=OncoSyn%20early-access%20application"><strong>Early Access</strong></a> &nbsp;·&nbsp; <a href="https://www.linkedin.com/company/oncosyn/"><strong>LinkedIn</strong></a> &nbsp;·&nbsp; <a href="mailto:contact@oncosyn.com"><code>contact@oncosyn.com</code></a> &nbsp;·&nbsp; Manipal, India</p>

---

## Why OncoSyn exists

Computational pipelines export ranked peptide shortlists. Wet-lab teams then spend scarce synthesis and assay capacity while dealing with missing tumour RNA tracks, discordant variant callers, tied HLA alleles, and undocumented filtering cutoffs.

Published cancer-vaccine studies show how wide that gap remains:

- In [TESLA](https://pmc.ncbi.nlm.nih.gov/articles/PMC7652061/) (*Cell*, 2020; 6 patients, 25 pipelines), median top-100 overlap across teams was **13%**, and **37 of 608** preselected peptides (**6.09%**) showed T-cell reactivity.
- In [IMPROVE](https://www.frontiersin.org/journals/immunology/articles/10.3389/fimmu.2024.1360281/full) (*Frontiers in Immunology*, 2024; 70 patients), **467 of 17,520** candidates (**2.7%**) were reported recognized under distinct patient-selection and pre-filtering rules.

OncoSyn replaces static shortlist exports with an auditable **Neoantigen Decision Audit** — keeping the full candidate pool, each proof layer, missing measurements, human decisions, and returned bench readouts connected across immutable `ResearchState` snapshots.

| Typical spreadsheet handoff | OncoSyn Decision Audit |
| :--- | :--- |
| Discards candidates below an early rank cutoff without a reason | Retains 100% of rows in a locked `CandidateUniverse`, including exclusions and ties |
| Merges DNA support, RNA reads, and AI binding ranks into one composite score | Separates `Observed`, `Predicted`, `Inferred`, `Assumed`, `Unknown`, and `Discordant` fields |
| Treats unmeasured RNA or failed QC like low biological signal | Enforces explicit missingness so `Unknown` never turns into zero or biological absence |
| Disconnects bench assay outcomes from earlier candidate selection rationale | Appends returned plate controls and readouts into a linked successor `ResearchState` |

---

## How the Decision Audit works

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/OncoSyn/.github/main/profile/assets/architecture-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/OncoSyn/.github/main/profile/assets/architecture-light.svg" />
    <img alt="OncoSyn Adaptive Evidence Factory architecture showing Raw, Semi-processed, and Table peer entry routes converging onto an immutable ResearchState and Decision Audit, feeding a named bench experiment and returning observations into a successor ResearchState." src="https://raw.githubusercontent.com/OncoSyn/.github/main/profile/assets/architecture-light.svg" width="100%" />
  </picture>
</p>

Each target entry route validates tumour–normal pairing, genome build (`GRCh38` / `Ensembl 113`), and data-use permissions once before converging onto one shared audit ledger:

| Entry route | Accepted inputs | Target checks &amp; processing | Shared output |
| :--- | :--- | :--- | :--- |
| **Raw sequencing** | Paired `FASTQ` (tumour DNA, matched normal DNA, tumour RNA) | Verifies tumour–normal donor match and rights; routes alignment, HLA typing, variant-to-peptide derivation, and predictor comparison | Locked `ResearchState`, full exclusion ledger, and bench assay sheet |
| **Intermediate calls** | `BAM` / `CRAM` alignments, somatic `VCF`, RNA expression tables | Checks build and caller flags, reuses validated upstream steps, and computes peptide windows, HLA calls, and binding disagreement | Disagreement ledger, `Exploit` / `Explore` / `Rescue` shortlist, and assay plan |
| **Processed tables** | `pVACseq` CSV exports or MHC ranking sheets | Audits genome build, rule drops, self-proteome exclusions, and missing RNA or HLA ties before ordering peptides | Completeness notice, retained exclusions, and paired wild-type control sheet |

> [!NOTE]
> **Model-agnostic target architecture:** Designed workflows integrate or compose external bioinformatics tools (such as `samtools`, `OptiType`, `varcode`, `MHCflurry`, `MHCnuggets`, `VEP`, or `pVACseq`) inside isolated runtime manifests rather than locking teams to a single proprietary scorer. Model disagreements remain visible beside every candidate.

---

## Scientific proof standards

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/OncoSyn/.github/main/profile/assets/evidence-layers-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/OncoSyn/.github/main/profile/assets/evidence-layers-light.svg" />
    <img alt="OncoSyn biological proof ladder L0 through L8, hard inequality L4 != L5 != L6 != L7 != L8, three firewalled evidence scopes, and separate modality contracts for Cancer Vaccine, TCR-T, and CAR-T." src="https://raw.githubusercontent.com/OncoSyn/.github/main/profile/assets/evidence-layers-light.svg" width="100%" />
  </picture>
</p>

Every biological statement stops at the highest evidence layer actually observed (`L0`–`L7`). A computational HLA binding score (`L4` prediction) never establishes natural surface presentation, TCR recognition (`L5`), live-tumour reactivity (`L6`), or functional killing (`L7`). Clinical benefit (`L8`) sits strictly outside OncoSyn software scope.

<details>
<summary><strong>Epistemic vocabulary &amp; missingness states</strong> — 6 status labels · 6 missingness flags</summary>

<br />

| Status label | Meaning | Guardrail |
| :--- | :--- | :--- |
| `Observed` | Direct measurement from sequencing or a QC-passed lab assay | Keeps instrument, software version, and specimen ID attached |
| `Predicted` | Computational model score under pinned tool version and cutoff | Never promoted into natural HLA presentation or T-cell proof |
| `Inferred` | Calculated estimate (for example, allele loss or clonal fraction) | Preserves the estimation method and stated assumptions |
| `Assumed` | Team-declared threshold, assay budget, or decision rule | Tracked separately so changing a cutoff never looks like new biology |
| `Unknown` | Track not supplied, unmeasured, or failed controls | Never converts into zero, negative biology, or safety |
| `Discordant` | Conflicting outputs from variant callers, HLA tools, or replicates | Keeps every conflicting output visible instead of averaging scores |

| Missingness state | Definition |
| :--- | :--- |
| `Present` | Sequencing or assay completed with passing positive and negative controls |
| `Not measured` | Sequencing track (such as tumour RNA) was not provided for the sample |
| `Below detection` | Assay passed controls, with signal below reliable measurement sensitivity |
| `Failed QC` | Sample preparation or plate controls failed; unusable rather than negative |
| `Not applicable` | Check does not apply to the active modality or entry route |
| `Unverified file` | Units, genome release, or identifier mapping require verification first |

</details>

<details>
<summary><strong>Benchmark &amp; population scope guardrails</strong> — TESLA · IMPROVE · DKMS-BMST · SEQC2</summary>

<br />

- **Study cohorts are never pooled:** TESLA (`37 / 608`, 6 patients) and IMPROVE (`467 / 17,520`, 70 patients) differ in cohort preselection, filtering thresholds, and assay endpoints; their hit rates cannot be ranked directly against one another.
- **Population HLA coverage stays contextual:** Public donor registries — such as the 130,518-donor Indian DKMS-BMST study showing top-10 HLA-B alleles cover `66.1%–71.1%` across regions — inform population-bias checks and never infer an individual sample's HLA alleles.
- **Open technical reference:** Public `SEQC2 HCC1395 / HCC1395BL` paired cell-line data provides a non-patient technical reference for workflow and audit-ledger illustration.
- **Fail-closed data rights:** Files without explicit licensing, redistribution, or model-training clearance remain blocked before any workflow or training step can read them.

</details>

---

## Platform architecture &amp; programme status

OncoSyn is developed across focused private engineering and research repositories as we prepare initial evaluations:

| Pillar | Scope | Current stage |
| :--- | :--- | :--- |
| **Workbench &amp; Engine** | Desktop application (`React` + `Tauri`), `FastAPI` service layer, `PostgreSQL` persistence, immutable `ResearchState` snapshots, and local `Nextflow` / OCI execution target | Active private development |
| **Science &amp; Benchmarks** | Biological layer contracts (`L0`–`L8`), fail-closed evidence rights gating, and finite-budget ranking evaluation protocols | Active private research |
| **Public Site &amp; Docs** | Editorial architecture walkthrough, interactive `SEQC2` case illustrations, and early-access enquiry workflow at [`oncosyn.com`](https://oncosyn.com) | Active private repository · deployment &amp; portal pending |
| **Organization Hub (`.github`)** | Public overview, proof standards, and collaboration contact point at [`github.com/OncoSyn`](https://github.com/OncoSyn) | Public |

> [!IMPORTANT]
> **Operating Scope &amp; Research Boundary**
> - **Research use only:** OncoSyn builds software for preclinical research planning and auditability — never clinical decision support, diagnosis, treatment selection, or safety/efficacy claims.
> - **Human authority:** Decision proposals (`Exploit`, `Explore`, `Rescue`, `Abstain`) support review; researchers own every final selection and override.
> - **No fabricated capability:** UI demonstrations, mocks, and architecture specifications do not establish clinical utility or validated biological performance.

---

## Early access &amp; contact

We welcome conversations with computational biology groups, immunopeptidomics facilities, and wet-lab immunotherapy teams who review neoantigen shortlists and design follow-on bench experiments.

- **Website:** [oncosyn.com](https://oncosyn.com)
- **Early access &amp; research enquiries:** [contact@oncosyn.com](mailto:contact@oncosyn.com?subject=OncoSyn%20early-access%20application)
- **Updates:** [OncoSyn on LinkedIn](https://www.linkedin.com/company/oncosyn/)
- **Location:** Manipal, India · Founded by Debrato Ghosh

*Please do not include patient identifiers, controlled genomic payloads, sequencing files, or confidential laboratory records in email enquiries.*

<br />

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/OncoSyn/.github/main/profile/assets/footer-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/OncoSyn/.github/main/profile/assets/footer-light.svg" />
    <img alt="OncoSyn — Evidence to experiment · Manipal, India · Research use only, not clinical decision support." src="https://raw.githubusercontent.com/OncoSyn/.github/main/profile/assets/footer-light.svg" width="100%" />
  </picture>
</p>
