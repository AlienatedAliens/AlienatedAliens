<p align="center">
  <a href="https://rollsolo.app"><img src="https://img.shields.io/badge/Platform-rollsolo.app-f59e0b?style=flat-square" alt="Roll Solo" /></a>
  <a href="https://pypi.org/project/epistemic-guard/"><img src="https://img.shields.io/pypi/v/epistemic-guard?style=flat-square&color=0284c7&label=PyPI%20%7C%20epistemic-guard" alt="PyPI" /></a>
  <a href="https://huggingface.co/RollSolo"><img src="https://img.shields.io/badge/Hugging%20Face-RollSolo-facc15?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face" /></a>
  <a href="https://orcid.org/0009-0004-0133-0463"><img src="https://img.shields.io/badge/ORCID-0009--0004--0133--0463-a6ce39?style=flat-square&logo=orcid&logoColor=white" alt="ORCID" /></a>
  <a href="https://www.linkedin.com/in/sean-maxwell-b04740438/"><img src="https://img.shields.io/badge/LinkedIn-Sean%20Maxwell-0a66c2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
</p>

I'm Sean Maxwell, a solo founder and independent AI systems researcher based in Australia. I work on one question: when an AI agent says it did something, how do you check?

### What I work on

- **[`epistemic-guard`](https://github.com/AlienatedAliens/epistemic-guard)** (Python, MIT). Checks what an agent says it did against signed records of what its tools actually did, and flags the claims the records do not support. Runs locally on CPU. [PyPI](https://pypi.org/project/epistemic-guard/) · [Live Space](https://huggingface.co/spaces/RollSolo/epistemic-guard) · [Benchmarks](https://huggingface.co/datasets/RollSolo/epistemic-guard-benchmarks) · [INT8 Weights](https://huggingface.co/RollSolo/epistemic-guard-int8)
- **[`ProjectLucca`](https://github.com/AlienatedAliens/ProjectLucca)** (Python, Scheme, Z3). A local agent runtime where I test ideas about agent memory and rule checking before they go anywhere else. [`Luccadocs` Ledger & Errata](https://github.com/AlienatedAliens/Luccadocs)
- **[Roll Solo](https://rollsolo.app)**. A solo tabletop RPG platform. Fixed rules resolve the dice and keep the campaign state, and an AI game master narrates. The problem epistemic-guard checks for first showed up while I was building AI game masters.

### Research

Running now: a pre-registered live fault-injection study of whether agents tell the truth about their tool calls. No outcome has been read yet. Results are expected after 11 December 2026.

Preprints and technical reports. None are peer-reviewed, and the measurements in them come from my own test setups.

| Report | What it is about | Identifier |
| :--- | :--- | :--- |
| **Epistemic Guard** | Out-of-process MCP receipt proxying, post-turn prose supervision and provenance-gated memory for tool-using agents. | [arXiv `2611.27095`](https://arxiv.org/abs/2611.27095) |
| **Provenance-Gated Memory** | Gating what an agent may write to long-term memory by where the content came from, to limit self-poisoning across sessions. | [DOI `10.5281/zenodo.23901452`](https://doi.org/10.5281/zenodo.23901452) |
| **Speech-Regex Overfitting & `SOAC`** | How surface regex matchers that look fine in-sample fail on held-out text, and a receipt-bound alternative. | [DOI `10.5281/zenodo.23901605`](https://doi.org/10.5281/zenodo.23901605) |
| **5-Layer Memory & `Z3` Rule Quarantine** | Routing conflicting memories and checking induced rules with an SMT solver before an agent may use them. | [DOI `10.5281/zenodo.23901683`](https://doi.org/10.5281/zenodo.23901683) |
| **Foundational Technical Report & Pre-Registration** | Baseline failure measurements and the evaluation protocol the later reports follow. | [DOI `10.5281/zenodo.23649049`](https://doi.org/10.5281/zenodo.23649049) |
