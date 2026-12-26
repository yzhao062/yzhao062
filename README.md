<a id="readme-top"></a>

<div align="center">

# Yue Zhao (赵越)

**AI Agent Auditing, Agent Behavior, and Anomaly Detection at USC**

USC Assistant Professor · <!-- [Auditable AI paused 2026-09] Founder of Auditable AI · -->Open-source author

[![Homepage](https://img.shields.io/badge/Homepage-USC-990000)](https://viterbi-web.usc.edu/~yzhao010/)
[![Google Scholar](https://img.shields.io/badge/Google%20Scholar-14k%2B%20citations-4285F4?logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=zoGDYsoAAAAJ)
[![PyOD stars](https://img.shields.io/github/stars/yzhao062/pyod?style=flat&label=PyOD&color=990000)](https://github.com/yzhao062/pyod)
[![PyOD downloads](https://static.pepy.tech/badge/pyod)](https://pepy.tech/project/pyod)

[Homepage](https://viterbi-web.usc.edu/~yzhao010/) &nbsp;·&nbsp;
[Audit Commons](https://auditcommons.org/) &nbsp;·&nbsp;
[Research](#research) &nbsp;·&nbsp;
[Open Source](#open-source) &nbsp;·&nbsp;
[FORTIS Lab](#fortis-lab) &nbsp;·&nbsp;
[Community](#community) &nbsp;·&nbsp;
[Contact](#contact)

</div>

<h3><a href="https://auditcommons.org/"><img src="assets/audit-commons.svg" alt="AC logo" width="48" height="48" align="absmiddle"> Audit Commons</a></h3>

I founded and edit **Audit Commons**, an independent news and learning site about AI auditing. Find research updates, practical guides, and a searchable collection of tools, benchmarks, datasets, and standards, in English and Chinese.

[Latest updates](https://auditcommons.org/latest/) · [Learn](https://auditcommons.org/learn/) · [Resources](https://auditcommons.org/resources/) · [中文版](https://auditcommons.org/zh/)

> [!NOTE]
> Assistant Professor at USC Computer Science, PI of the **FORTIS Lab**, and Associate Co-Director of the **USC Institute on Ethics and Trust in Computing**. I study how to audit AI agents and detect anomalies in data. My lab is now exploring how people and agents shape one another’s behavior over time. I created **PyOD** and have authored over 100 peer-reviewed papers. The projects I lead or co-develop have **30k+ GitHub stars and 70M+ downloads**. Applications range from anomaly detection in telemetry from the European Space Agency’s OPS-SAT satellite to outlier detection in official statistics at Germany’s central bank and scientific research at Oak Ridge National Laboratory. In industry, Genentech has integrated ADBench into its open-source data validation framework, while OpenAI has listed PyOD among the technical qualifications in its job postings. My anomaly detection tools are named or cited in 259 patents. My collaborative work on TrustLLM has been cited in reports by a U.S. Senate committee and NIST, as well as in two consecutive editions of the International AI Safety Report. I have worked as a scientist and advisor at several startups.

---

## Research

I study the behavior and risks of AI agents. My lab develops methods to audit their actions and investigates how people and agents adapt to each other. We continue to develop algorithms and open-source tools for anomaly detection, a longtime focus of my work.

### [The Auditable AI Ecosystem](https://viterbi-web.usc.edu/~yzhao010/#ecosystem)

We develop the **science of auditing** AI agents. What must an agent record so we can verify that it had permission to act? [Auditable Agents](https://doi.org/10.1145/3806096.3844816) defines five dimensions of auditability. We build [auditable](https://github.com/yzhao062/auditable) to record decisions and [GRADE](https://arxiv.org/abs/2606.22741) to trace which steps a decision depended on. [CatchBench](https://arxiv.org/abs/2608.22808) tests how early an auditor can identify a failure.

Our work on [agent risk](https://arxiv.org/abs/2610.16280) asks what past runs tell us about the risks of changing an agent. [Insurable Agents](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7797978) studies how an insurer can evaluate a claim when the insured supplies the evidence ([code and data](https://github.com/yzhao062/insurable-agents)).

### [The Social Development of AI Agents](https://viterbi-web.usc.edu/~yzhao010/#social-development)

How do people and AI agents change one another over time? We study which [past interactions](https://arxiv.org/abs/2606.02976) matter when a user’s preferences change and how [one user’s information](https://arxiv.org/abs/2604.01350) can affect an agent’s decisions for someone else.

### [The Anomaly Detection Ecosystem](https://viterbi-web.usc.edu/~yzhao010/#anomaly-detection)

How can we find outliers when few or no examples are labeled? We build [PyOD](https://github.com/yzhao062/pyod) to run detectors, [ADBench](https://github.com/Minqi824/ADBench) to compare them, and [MetaOD](https://github.com/yzhao062/metaod) to select a detector for a new dataset. [SUOD](https://proceedings.mlsys.org/paper_files/paper/2021/hash/37385144cac01dff38247ab11c119e3c-Abstract.html) and [TOD](https://www.vldb.org/pvldb/vol16/p546-zhao.pdf) reduce the cost of running many detectors.

---

## Open Source

**30k+ GitHub stars and 70M+ downloads across the projects I lead or co-develop**. Featured below (full list on the [homepage](https://viterbi-web.usc.edu/~yzhao010/opensource.html)):

| Project | Research area or role | Stars | What It Does |
|---|---|---|---|
| [**PyOD**](https://github.com/yzhao062/pyod) | Anomaly detection | [![PyOD GitHub stars](https://img.shields.io/github/stars/yzhao062/pyod?style=flat&label=%20&color=990000)](https://github.com/yzhao062/pyod) | PyOD 3 provides 60+ anomaly detectors for tables, time series, graphs, text, and images. Users can select and run detectors in plain English. |
| [**auditable**](https://github.com/yzhao062/auditable) | AI auditing | [![auditable GitHub stars](https://img.shields.io/github/stars/yzhao062/auditable?style=flat&label=%20&color=990000)](https://github.com/yzhao062/auditable) | System of record for AI-agent decisions: capture, replay against live state, roll back. |
| [**GRADE**](https://github.com/yzhao062/grade) | AI auditing | [![GRADE GitHub stars](https://img.shields.io/github/stars/yzhao062/grade?style=flat&label=%20&color=990000)](https://github.com/yzhao062/grade) | The method `auditable` is built on: a typed two-layer graph of agent execution and dependency. [arXiv](https://arxiv.org/abs/2606.22741) |
| [**agent-audit**](https://github.com/HeadyZhang/agent-audit) | AI auditing | [![agent-audit GitHub stars](https://img.shields.io/github/stars/HeadyZhang/agent-audit?style=flat&label=%20&color=990000)](https://github.com/HeadyZhang/agent-audit) | Static security and over-privilege scanner for AI-agent code. |
| [**awesome-auditable-ai**](https://github.com/yzhao062/awesome-auditable-ai) | AI auditing | [![awesome-auditable-ai GitHub stars](https://img.shields.io/github/stars/yzhao062/awesome-auditable-ai?style=flat&label=%20&color=990000)](https://github.com/yzhao062/awesome-auditable-ai) | Curated map of papers, tools, datasets, and standards for reliable, auditable AI agents. |
| [**agentpile**](https://github.com/yzhao062/agentpile) | Data infrastructure | [![agentpile GitHub stars](https://img.shields.io/github/stars/yzhao062/agentpile?style=flat&label=%20&color=990000)](https://github.com/yzhao062/agentpile) | Reads 14 public agent trajectory datasets, trace files, and live runs into ATIF v1.7 records for pandas, NetworkX, or OTLP tracing. [PyPI](https://pypi.org/project/agentpile/) |
| [**anywhere-agents**](https://github.com/yzhao062/anywhere-agents) | Supporting tooling | [![anywhere-agents GitHub stars](https://img.shields.io/github/stars/yzhao062/anywhere-agents?style=flat&label=%20&color=990000)](https://github.com/yzhao062/anywhere-agents) | One config for Claude Code and Codex across every project and session. |
| [**agent-style**](https://github.com/yzhao062/agent-style) | Supporting tooling | [![agent-style GitHub stars](https://img.shields.io/github/stars/yzhao062/agent-style?style=flat&label=%20&color=990000)](https://github.com/yzhao062/agent-style) | 21 writing rules loaded into AI agents at generation time. |

> [!TIP]
> **External adoption of PyOD.** Named by [OpenAI](https://openai.com/careers/technical-intelligence-analyst-san-francisco/) in its job qualifications, shipped as a first-class ModelHandler in [Apache Beam](https://github.com/apache/beam/blob/master/sdks/python/apache_beam/ml/anomaly/detectors/pyod_adapter.py) (Apache Software Foundation), running the live-traffic alerting subsystem in [PostHog](https://github.com/PostHog/posthog/tree/master/posthog/tasks/alerts/detectors/pyod_detectors), the canonical anomaly-detection flavor in [MLflow](https://github.com/mlflow/mlflow/blob/master/docs/docs/classic-ml/community-model-flavors/index.mdx) community-flavor docs, and embedded in [Genentech (Roche)](https://github.com/Genentech/data-detective) data validators. It is also used by Walmart and Databricks, runs inside published procurement audits by the Brazilian federal government, and is deployed in a UK Government care service. About 5,600 public repositories and 160 packages depend on PyOD (September 2026 snapshot). The U.S. DoD CDAO lists PyOD; researchers used it to benchmark anomaly detection on telemetry from ESA’s OPS-SAT spacecraft. PyOD is featured in five published books. The anomaly-detection tools I lead or co-develop are named or cited in 259 patents.

<details>
<summary><b>Other Notable Projects</b></summary>

- [**PyGOD**](https://github.com/pygod-team/pygod) [![PyGOD GitHub stars](https://img.shields.io/github/stars/pygod-team/pygod?style=flat&label=%20&color=990000)](https://github.com/pygod-team/pygod): graph outlier detection, sister project to PyOD.
- [**Aegis**](https://github.com/Justin0504/Aegis) [![Aegis GitHub stars](https://img.shields.io/github/stars/Justin0504/Aegis?style=flat&label=%20&color=990000)](https://github.com/Justin0504/Aegis) (contributor): pre-execution firewall that gates each agent tool call.
- [**TrustLLM**](https://github.com/HowieHwong/TrustLLM) [![TrustLLM GitHub stars](https://img.shields.io/github/stars/HowieHwong/TrustLLM?style=flat&label=%20&color=990000)](https://github.com/HowieHwong/TrustLLM) (co-author): LLM trustworthiness benchmark cited by NIST AI 100-2e2025, the FLI AI Safety Index, U.S. Senate HSGAC, and DoD CDAO.
- [**Therapeutics Data Commons**](https://github.com/mims-harvard/TDC) [![Therapeutics Data Commons GitHub stars](https://img.shields.io/github/stars/mims-harvard/TDC?style=flat&label=%20&color=990000)](https://github.com/mims-harvard/TDC) (co-author): supplied the training data for Google Research's Tx-LLM and the prediction tasks in Google DeepMind's TxGemma.
- [**AD-AGENT**](https://github.com/USC-FORTIS/AD-AGENT) [![AD-AGENT GitHub stars](https://img.shields.io/github/stars/USC-FORTIS/AD-AGENT?style=flat&label=%20&color=990000)](https://github.com/USC-FORTIS/AD-AGENT): LLM-driven multi-agent anomaly detection platform.
- [**ADBench**](https://github.com/Minqi824/ADBench) [![ADBench GitHub stars](https://img.shields.io/github/stars/Minqi824/ADBench?style=flat&label=%20&color=990000)](https://github.com/Minqi824/ADBench): NeurIPS 2022 official anomaly detection benchmark.
- [**Anomaly-Detection-Resources**](https://github.com/yzhao062/anomaly-detection-resources) [![Anomaly-Detection-Resources GitHub stars](https://img.shields.io/github/stars/yzhao062/anomaly-detection-resources?style=flat&label=%20&color=990000)](https://github.com/yzhao062/anomaly-detection-resources): curated resource hub for anomaly detection.
- [**CS-Paper-Checklist**](https://github.com/yzhao062/cs-paper-checklist) [![CS-Paper-Checklist GitHub stars](https://img.shields.io/github/stars/yzhao062/cs-paper-checklist?style=flat&label=%20&color=990000)](https://github.com/yzhao062/cs-paper-checklist): practical sanity checklist for CS paper writing.
- [**agent-config**](https://github.com/yzhao062/agent-config): personal working repo and canonical source for `anywhere-agents`.

</details>

---

## FORTIS Lab

I lead the [FORTIS Lab](https://viterbi-web.usc.edu/~yzhao010/lab.html) at USC, where PhD, master's, and undergraduate researchers study AI agent auditing, the social development of AI agents, and anomaly detection.

I received the 2026 [INFORMS Design Science Award](https://www.informs.org/Recognizing-Excellence/Community-Prizes/Information-Systems-Society/The-Design-Science-Award) for my work on the open-source anomaly detection ecosystem. My research has also earned the Best Short Paper Award at ACM SIGSPATIAL, a CCC Second Prize at IEEE ICDM’s BlueSky Track, and research awards from Amazon (twice), NVIDIA, and Capital One. My lab’s support includes NSF grants, an SFF Speculation Grant, and support from the Foresight Institute, AMD, and Meta. I was selected for AAAI New Faculty Highlights and Google Cloud Research Innovators.

---

## Community

Founder & Maintainer of **[博士栈 · CSPhD.org](https://csphd.org)**, a non-profit community for CS / AI / EE / Stats PhDs. Since 2022 it has grown to several thousand members and helped many land PhD positions, internships, and full-time roles, with a searchable board of 500+ PhD, RA, and postdoc openings.

---

## Contact

- 🌐 [Homepage](https://viterbi-web.usc.edu/~yzhao010/) · [Google Scholar](https://scholar.google.com/citations?user=zoGDYsoAAAAJ) · [LinkedIn](https://www.linkedin.com/in/yzhao062/) · [X](https://x.com/yzhao010)
- ✉️ `yue.z [AT] usc.edu`
<!-- [Auditable AI paused 2026-09] - 💼 Auditable AI, for investors and design partners: [hello@auditable.run](mailto:hello@auditable.run) -->

<div align="center">

<sub><a href="#readme-top">↑ back to top</a></sub>

</div>
