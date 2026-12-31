<div align="center">

# Yue Zhao (赵越)

**Learning *from* Data. Acting *for* Us. Living *with* Us.**

**Creator of [PyOD](https://github.com/yzhao062/pyod) · Assistant Professor of Computer Science at USC · [FORTIS Lab](https://github.com/USC-FORTIS)**

[![Google Scholar: 16.7k+ citations](https://img.shields.io/badge/Google%20Scholar-16.7k%2B%20citations-2862B0?logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=zoGDYsoAAAAJ)
[![INFORMS Design Science Award 2026](https://img.shields.io/badge/INFORMS-Design%20Science%20Award%202026-990000)](https://viterbi-web.usc.edu/~yzhao010/#informs-iss-award)
[![PyOD on GitHub](https://img.shields.io/github/stars/yzhao062/pyod?style=flat&label=PyOD&color=990000)](https://github.com/yzhao062/pyod)
[![PyOD downloads](https://static.pepy.tech/badge/pyod)](https://pepy.tech/project/pyod)

[Homepage](https://viterbi-web.usc.edu/~yzhao010/) · [100+ peer-reviewed papers](https://viterbi-web.usc.edu/~yzhao010/publications.html) · [Software](https://viterbi-web.usc.edu/~yzhao010/opensource.html) · [CV](https://viterbi-web.usc.edu/~yzhao010/files/ZHAO_YUE_CV.pdf) · [Contact](#contact)

</div>

I lead the [FORTIS Lab](https://github.com/USC-FORTIS) at the University of Southern California and serve as Associate Co-Director of the [USC Institute on Ethics and Trust in Computing](https://viterbi-web.usc.edu/~yzhao010/services.html#institutional-leadership).

AI systems learn [patterns](https://viterbi-web.usc.edu/~yzhao010/#anomaly-detection) from data. When we entrust them to act on what they learn, they can [reshape our behavior](https://viterbi-web.usc.edu/~yzhao010/#social-development) and, in turn, the data we generate. My research explores this feedback loop, with a focus on **[auditing AI agents](https://viterbi-web.usc.edu/~yzhao010/#ecosystem)**.

I created [PyOD](https://github.com/yzhao062/pyod) to make it easy to compare outlier detectors on your own data. The open-source projects I lead or co-develop have attracted **30,000+ GitHub stars and 70 million downloads**.

## Research and Code

### [Anomaly Detection](https://viterbi-web.usc.edu/~yzhao010/#anomaly-detection)

**Which detector should you use when you have no labels?** [MetaOD](https://github.com/yzhao062/metaod) recommends a detector based on how different methods performed on past datasets. Run detectors with [PyOD](https://github.com/yzhao062/pyod), use [PyGOD](https://github.com/pygod-team/pygod) for graphs, or compare methods across datasets with [ADBench](https://github.com/Minqi824/ADBench).

> Researchers used PyOD in a **benchmark of 30 algorithms on satellite telemetry** from the European Space Agency’s [OPS-SAT mission](https://www.nature.com/articles/s41597-025-05035-3). [Apache Beam](https://github.com/apache/beam/blob/master/sdks/python/apache_beam/ml/anomaly/detectors/pyod_adapter.py) ships a PyOD adapter.

### [Auditable AI Systems](https://viterbi-web.usc.edu/~yzhao010/#ecosystem) · Current Focus

If an agent sends a file, its log may tell us the transfer succeeded. How can we verify that the user authorized sending **that file to that recipient**?

| Task | Start here |
| :--- | :--- |
| Compare auditing methods before, during, and after a run | [**auditable**](https://github.com/yzhao062/auditable) |
| Load datasets and traces in a common format | [**agentpile**](https://github.com/yzhao062/agentpile) |
| Reconstruct execution order and dependencies from a trace | [**GRADE**](https://github.com/yzhao062/grade) |
| Test when an auditor could first catch a failure | [**CatchBench**](https://github.com/yzhao062/catchbench) |
| Check what past runs reveal about a proposed change | [**agent-risk**](https://github.com/yzhao062/agent-risk) |

For a static check before deployment, try [Agent Audit](https://github.com/HeadyZhang/agent-audit) by [Haiyue Zhang](https://headyzhang.github.io) and colleagues. Our paper [Auditable Agents](https://viterbi-web.usc.edu/~yzhao010/auditable-agents.html) defines five dimensions of auditability. [Insurable Agents](https://viterbi-web.usc.edu/~yzhao010/insurable-agents.html) asks how an insurer can evaluate a claim when the insured party supplies the evidence.

### [The Social Development of AI Agents](https://viterbi-web.usc.edu/~yzhao010/#social-development)

**If an assistant changes teams, which habits travel with it?** Our work on agent memory asks [what an agent should recall when a user’s preferences change](https://arxiv.org/abs/2606.02976) and [how one user’s history can affect another’s results](https://arxiv.org/abs/2604.01350).

<details>
<summary><b>More open-source tools and benchmarks</b></summary>

| Task | Projects I lead or contribute to |
| :--- | :--- |
| Check tool calls before execution | [Aegis](https://github.com/Justin0504/Aegis) |
| Find papers and software | [Auditable AI resources](https://github.com/yzhao062/awesome-auditable-ai) · [Anomaly detection resources](https://github.com/yzhao062/anomaly-detection-resources) |
| Automate or scale anomaly detection | [AD-AGENT](https://github.com/USC-FORTIS/AD-AGENT) · [SUOD](https://github.com/yzhao062/SUOD) · [TOD](https://github.com/yzhao062/pytod/) |
| Evaluate language models or drug discovery models | [TrustLLM](https://github.com/HowieHwong/TrustLLM) · [Therapeutics Data Commons](https://github.com/mims-harvard/TDC) |
| Set up coding agents and review research writing | [anywhere-agents](https://github.com/yzhao062/anywhere-agents) · [agent-config](https://github.com/yzhao062/agent-config) · [agent-style](https://github.com/yzhao062/agent-style) · [CS Paper Checklist](https://github.com/yzhao062/cs-paper-checklist) |

</details>

## Impact

- **Research.** Researchers at Germany’s central bank selected [PyOD](https://viterbi-web.usc.edu/~yzhao010/opensource.html#pyod-impact) for outlier detection in official statistics. Oak Ridge National Laboratory used LSCP to verify attack detection.
- **Industry.** Genentech integrated [ADBench](https://viterbi-web.usc.edu/~yzhao010/opensource.html#adbench-impact) into its open-source data validation framework. OpenAI has listed PyOD among technical qualifications in job postings.
- **Patents.** My anomaly detection tools are named or cited in [260 patents](https://viterbi-web.usc.edu/~yzhao010/opensource.html#pyod-impact).
- **Policy.** A U.S. Senate committee, NIST and two editions of the International AI Safety Report cite [TrustLLM](https://viterbi-web.usc.edu/~yzhao010/opensource.html#trustllm-impact), a benchmark I co-authored.

[More examples and sources](https://viterbi-web.usc.edu/~yzhao010/opensource.html)

## Community

I founded and edit [**Audit Commons**](https://auditcommons.org/), where we publish [research updates](https://auditcommons.org/latest/), [guides](https://auditcommons.org/learn/) and [resources](https://auditcommons.org/resources/) on AI auditing in English and [Chinese](https://auditcommons.org/zh/).

At [**博士栈 · CSPhD.org**](https://csphd.org/), the nonprofit community I started, doctoral students and applicants share research opportunities, internships and jobs.

## Contact

For research collaborations, visiting appointments or advisory work with founders, please get in touch.

`yue.z [AT] usc.edu` · [LinkedIn](https://www.linkedin.com/in/yzhao062/) · [X](https://x.com/yzhao010) · [PhD applicants](https://viterbi-web.usc.edu/~yzhao010/lab.html#phd-applicants)
