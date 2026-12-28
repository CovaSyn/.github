# CovaSyn — a chemistry MCP server for AI agents

> **Deterministic chemistry, analytics and regulatory assessment through one [Model Context Protocol (MCP)](https://modelcontextprotocol.io) endpoint.** Connect your agent and it can run NMR and LC-MS structure elucidation, HPLC method development, ADMET and QSAR prediction, ICH M7 assessment, nitrosamine risk assessment, shelf-life estimation to ICH Q1E, design of experiments, molecular docking and retrosynthesis. On your structure, against your measured data.

A general assistant writes well and calculates badly. It will give you a shelf life, a nitrosamine limit or a scaffold count in fluent prose, and you cannot tell from the text whether the number was computed or composed. In a laboratory that difference decides whether the answer is usable. CovaSyn is the calculation behind the sentence: cheminformatics and lab-data evaluation your agent calls as tools, with the method and the limits of each statement returned alongside the result.

🌐 **[covasyn.com](https://covasyn.com/en)** · 🔌 **[Connect an agent](https://covasyn.com/en/software/docs/mcp)** · 🧪 **[Cova Sketch](https://covasyn.com/en/software/sketcher)** · 📊 **[Benchmark](https://covasyn.com/en/benchmark)** · 🧭 **[Lab problems we solve](https://covasyn.com/en/solutions)**

---

## Why tools instead of an answer

**MolecularIQ** is a benchmark we did not design. It was built by Bartmann et al. at the Klambauer Lab, JKU Linz, and published at ICLR 2026 ([arXiv:2601.15279](https://arxiv.org/abs/2601.15279)). Every answer is verified symbolically against the stored solution. No partial credit, no discretionary grading.

| Measurement | Without CovaSyn | With CovaSyn |
|---|---|---|
| Four test runs across three providers' working environments, May 2026 | 14 – 41 % correct | 76 – 92 % correct |
| Re-measured December 2026, same 910 tasks, Claude Opus 5.6 | 88.6 % correct | 96.9 % correct |

Read the second row before the first. Models have become far better at molecular graphs in seven months, and the gap a tool closes has narrowed accordingly. But on the same questions, exact calculation still removed **about two thirds of the errors that remained** (11.4 % → 3.1 % wrong). That is the honest shape of the case for tool calls in 2027: not that models cannot do chemistry, but that the last few percent are the ones that reach a report. Both December runs used the same model, the same reasoning effort and the same token budget, and neither produced a single unparsable answer. The only difference between them is whether the tools were reachable.

What the benchmark does **not** measure: interpretation of spectra, stability or toxicology data. It covers structure questions on molecular graphs. Methodology, the full per-category table and the distribution of our remaining failures are on the [benchmark page](https://covasyn.com/en/benchmark); the dataset and the evaluation code belong to the benchmark's authors and are public ([dataset](https://huggingface.co/datasets/ml-jku/moleculariq-v0.0), [code](https://github.com/ml-jku/moleculariq)).

---

## What your agent can call

259 tools in 18 families, counted in the live price list on 28 December 2026. Expect that number to move: tools are added when customers ask for them, and a tool is reworked or withdrawn when a measurement says it does not earn its place. Your key's catalogue is whatever `tools/list` returns for it.

### Analytics and structure elucidation
NMR data analysis: assignment against a structure, 2D spectra, impurity profiling, qNMR purity with an internal standard. Mass spectrometry: LC-MS data analysis, formula and structure proposals for an unknown peak, fragment annotation, extractables and leachables screening. IR and UV/Vis: processing, annotation against a structure, dissolution. Chromatography: integration, system suitability, USP <621> adjustment checks, method transfer and an ICH Q2(R2) validation protocol.
→ [Spectra interpretation](https://covasyn.com/en/solutions/spectra-interpretation) · [Unknown impurity by LC-MS](https://covasyn.com/en/solutions/impurity-identification) · [HPLC method development](https://covasyn.com/en/solutions/hplc-method-development) · [Method transfer](https://covasyn.com/en/solutions/analytical-method-transfer)

### Compliance and safety
ICH M7 assessment with structural alerts and a dual (Q)SAR verdict. Nitrosamine risk assessment: CPCA category, acceptable intake, specification limit at your daily dose, and the NDSRIs a drug substance could form. ADMET prediction and QSAR prediction across 87 trained endpoints, 45 of them in the default profile and the rest reachable by name, each with an applicability-domain statement, and each one's measured quality, hold-out surface and launch tier returned by the catalogue itself (read 28 December 2026). Ecotoxicity and environmental fate.
→ [Nitrosamine risk assessment](https://covasyn.com/en/solutions/nitrosamine-risk-assessment) · [Extractables and leachables](https://covasyn.com/en/solutions/extractables-leachables) · [ADMET profile](https://covasyn.com/en/solutions/molecule-profile-admet) · [ICH M7 classes, worked examples](https://covasyn.com/en/blog/ich-m7-classification-class-1-5-examples) · [What an applicability domain is](https://covasyn.com/en/blog/applicability-domain-qsar-explained)

### Formulation and process
Stability: study design to ICH Q1A and Q1B, poolability, out-of-trend and out-of-specification detection, shelf-life estimation to ICH Q1E. Solubility and crystallisation, including antisolvent crystallization routes and yield. Design of experiments (DoE) from screening through response surface to design space, with power analysis before the first run. Process optimisation, capability and robustness on your own data.
→ [Stability trending and OOT](https://covasyn.com/en/solutions/stability-trending-oot) · [Design of experiments](https://covasyn.com/en/solutions/design-of-experiments) · [Crystallization](https://covasyn.com/en/solutions/crystallization) · [Process optimization](https://covasyn.com/en/solutions/process-optimization)

### Research and discovery
Cheminformatics primitives: naming, format conversion, scaffolds, descriptors, standardisation, similarity. Physicochemical properties and pKa. Retrosynthesis routes and reaction feasibility. Molecular docking into a target you choose, and structure prediction from a sequence. Biologics: developability, immunogenicity, viscosity, ADC, mRNA and oligonucleotide design. Lipid nanoparticle formulation.
→ [Synthesis route planning](https://covasyn.com/en/solutions/synthesis-route-planning) · [Structure and binding](https://covasyn.com/en/solutions/structure-binding) · [Biologics developability](https://covasyn.com/en/solutions/biologics-developability) · [How to read a docking score](https://covasyn.com/en/blog/docking-score-interpretation-kcal-mol)

---

## A worked example: two legitimate answers, opposite verdicts

Ask for the nitrosamine limits of a product with two impurities, and the honest answer is not one number. Two approaches are in use, and on the same data they can disagree. CovaSyn returns both and chooses neither. Which one applies to your product and your filing is a question for your agency.

![Each impurity sits within its own limit; the cumulative approach reaches 100.4 % of the acceptable intake and the most-potent approach 205.3 %](https://raw.githubusercontent.com/CovaSyn/.github/main/profile/img/nitrosamine-limits.png)

<sub>Example values: 0.12 ppm NDMA, 0.05 ppm NDEA, 320 mg/day. Limits from the published FDA table, snapshot 24 September 2026. Acceptable intakes are revised several times a year and differ between agencies: the snapshot date and source travel with every answer.</sub>

More of these, each computed and checked: [example evaluations](https://covasyn.com/en/examples) · [nitrosamine workflow](https://covasyn.com/en/blog/nitrosamine-risk-assessment-ich-m7-workflow) · [shelf life from accelerated data](https://covasyn.com/en/blog/ich-q1e-shelf-life-calculation-accelerated-data)

---

## Cova Sketch: the same tools without an agent

<img src="https://raw.githubusercontent.com/CovaSyn/.github/main/profile/img/analysis-menu.png" width="300" align="right" alt="The analysis menu in Cova Sketch, grouped into Molecule, Structure, Lab and process, and Biologics and formulation">

Not every chemist wants to wire up an assistant. [Cova Sketch](https://covasyn.com/en/software/sketcher) is a chemistry workbench in the browser: chemical structure drawing with name, formula, logP, TPSA and pKa filling in beside the canvas as you draw.

Hold Ctrl (Cmd on a Mac) and right-click the structure, and the same tools open on that molecule: spectra prediction, toxicology, stability, method work, DoE, docking, retrosynthesis.

Upload your measured files and they are read against the structure you drew: NMR as `.fid`, JCAMP or an archive, mass spectra, IR, UV and chromatograms. Results and chat stay with the drawing in a lab notebook you can share by e-mail, read-only or as a copy.

Open and export MOL, SDF, RXN, SMILES, InChI, CDX and CDXML; export pictures as PNG at 300 dpi, SVG or JPEG. Sign-in is passwordless: a passkey, a one-time code by e-mail, or your company's single sign-on.

<br clear="right">

---

## Connect it

**Endpoint:** `https://mcp.covasyn.com/mcp`, streamable HTTP, MCP protocol version 2025-06-18.

**Claude and ChatGPT:** add a custom connector with that address. Sign-in runs through OAuth 2.1 with PKCE; no key to paste.

**Claude Code:**

```bash
claude mcp add --transport http covasyn https://mcp.covasyn.com/mcp \
  --header "X-CovaSyn-Key: <your-key>"
```

**Cursor** (`~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "covasyn": {
      "url": "https://mcp.covasyn.com/mcp",
      "headers": { "X-CovaSyn-Key": "<your-key>" }
    }
  }
}
```

**VS Code** (`.vscode/mcp.json`):

```json
{
  "servers": {
    "covasyn": {
      "type": "http",
      "url": "https://mcp.covasyn.com/mcp",
      "headers": { "X-CovaSyn-Key": "<your-key>" }
    }
  }
}
```

**Getting a key.** Create an account in [Cova Sketch](https://mcp.covasyn.com/sketch). Sign-in is passwordless: a passkey or a one-time code is enough. A free account works inside Cova Sketch itself; calling the tools from your own assistant is part of the paid plans. Keys are generated and revoked in your account. Full setup, OAuth discovery documents and error help: **[the connection docs](https://covasyn.com/en/software/docs/mcp)**.

Every call returns what it consumed and against which price version, and long GPU jobs return a job reference your agent can poll.

---

## What it does not do

- **A prediction is not a measurement.** Where a decision depends on the value, measure it. Predictions come with an applicability-domain statement, and we would rather tell you that a structure sits outside the range than give you a confident number.
- **It is not a validated GxP system.** For regulated use we talk through the evidence you will need. On what an audit trail for computed results actually has to carry, [we wrote this](https://covasyn.com/en/blog/audit-trail-ai-results-gxp-lab).
- **The gateway does not store your tool inputs or outputs.** Gateway and account database are hosted in Germany. [Security and privacy](https://covasyn.com/en/trust).
- **We do not train on your data.** Customer data is never used to train or improve our models without consent. If you want a model fitted to your own chemistry, your own endpoint or your own process, we build it and deliver it to you; what you send us never ends up in a model anyone else uses. We are aware of what that costs us: our models learn nothing from your work, while a provider that trains on everything it sees improves a little with every call. We think it is the right trade, and we would rather say so plainly than leave it in the small print.

---

## Beyond the server

Software is one of four ways we work with chemistry, pharma and biotech teams. [Scientist as a Service](https://covasyn.com/en/services) if you would rather receive the finished, reviewable evaluation; [Cova in-house](https://covasyn.com/en/services) to put your data, instruments and LIMS in order on your own servers; [workshops](https://covasyn.com/en/workshops) if your team wants to learn it. Who we build it for: [analytics, QC, QA, regulatory, CMC, process and discovery teams](https://covasyn.com/en/for).

[Blog](https://covasyn.com/en/blog) · [Status](https://covasyn.com/en/status) · [Trust and compliance](https://covasyn.com/en/trust)

---

<sub>**CovaSyn GmbH** · Naunhofer Straße 67, 04299 Leipzig, Germany · <support@covasyn.com> · [LinkedIn](https://www.linkedin.com/company/covasyn/) · Member of BioSaxony, de:hub and 5-HT · NVIDIA Inception program</sub>
