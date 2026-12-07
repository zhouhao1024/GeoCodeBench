# GeoCodeBench: A Real-World Benchmark for Geospatial Code Generation

[![AAAI 2027](https://img.shields.io/badge/AAAI-2027-blue.svg)](#)
[![arXiv](https://img.shields.io/badge/arXiv-Coming%20Soon-b31b1b.svg)](#)
[![Code](https://img.shields.io/badge/Code-Coming%20Soon-orange.svg)](#release-plan)

Official repository for the **AAAI 2027** paper:  
**"GeoCodeBench: A Real-World Benchmark for Geospatial Code Generation"**

*Hao Zhou¹ · Quanjun Zhang¹\* · Jingzhou Chen¹ · Weifeng Sun² · Liang Xiao¹\**

¹ Nanjing University of Science and Technology &nbsp;&nbsp; ² Singapore Management University  
\* Corresponding authors

---

## 📢 News

- **[2026-12]** 🎉 Our paper has been accepted to **AAAI 2027**! We are currently cleaning up and packaging the codebase, benchmark tasks, Docker environments, and evaluation scripts. Stay tuned!

---

## 🚧 Release Plan

We are actively organizing the repository and will release all resources soon:

- [ ] Paper on arXiv (link to be updated)
- [ ] Benchmark task specifications (`prompt.md`) & metadata (178 tasks)
- [ ] Reproducible Docker environments & setup scripts
- [ ] Automated three-level evaluation framework (`Exec`, `Struct`, `Correct`)
- [ ] Evaluation scripts for direct LLM generation and agent frameworks

> ⭐ **Star** or **Watch** this repository to receive notifications once the code and dataset are released!

---

## 📖 Overview

**GeoCodeBench** is a real-world benchmark for evaluating LLMs and coding agents on end-to-end geospatial code generation.

- **Real-World Tasks**: 178 executable end-to-end tasks reconstructed from 162 open-source repositories, spanning **4 major categories** (*Spatial Analysis*, *Geospatial Data Engineering*, *Remote-Sensing Image Analysis*, and *Physical-Geography Analysis*) and **19 subcategories**.
- **Realistic Workspaces**: Each task provides a natural-language specification, real geospatial input data, and a reproducible Docker environment covering 25 specialized geospatial packages.
- **Output-Oriented Evaluation**: Dedicated task-specific evaluators automatically validate generated geospatial data products across three levels: **Execution**, **Structure**, and **Correctness**.

---

## 📝 Citation

If you find **GeoCodeBench** useful in your research, please consider citing our paper:

```bibtex
@inproceedings{zhou2027geocodebench,
  title     = {GeoCodeBench: A Real-World Benchmark for Geospatial Code Generation},
  author    = {Zhou, Hao and Zhang, Quanjun and Chen, Jingzhou and Sun, Weifeng and Xiao, Liang},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence (AAAI)},
  year      = {2027}
}
```
