<div align="center">

<h1>GeoCodeBench: A Real-World Benchmark for Geospatial Code Generation</h1>

<p>
  Hao Zhou<sup>1</sup>,
  Quanjun Zhang<sup>1*</sup>,
  Jingzhou Chen<sup>1</sup>,
  Weifeng Sun<sup>2</sup>,
  Liang Xiao<sup>1*</sup>
</p>

<p>
  <sup>1</sup>Nanjing University of Science and Technology,
  <sup>2</sup>Singapore Management University
</p>

<p>
  <sub><sup>*</sup>Corresponding authors</sub>
</p>

<p>
  <img src="https://img.shields.io/badge/AAAI-2027-2b6cb0.svg" alt="AAAI 2027">
  <a href="https://arxiv.org/abs/2612.12374"><img src="https://img.shields.io/badge/arXiv-2612.12374-b31b1b.svg?logo=arxiv&logoColor=white" alt="arXiv"></a>
  <img src="https://img.shields.io/badge/Code%20%26%20Data-Coming%20Soon-d97706.svg?logo=github&logoColor=white" alt="Code & Data">
</p>

</div>

This repository contains the benchmark tasks, Docker environments, and evaluation framework for **GeoCodeBench: A Real-World Benchmark for Geospatial Code Generation**.

## 📰 News

- **[2026.12.09]**: 📄 Our paper is now available on [arXiv](https://arxiv.org/abs/2612.12374)!
- **[2026.12.02]**: 🎉 **GeoCodeBench** has been accepted at **AAAI 2027**! We are organizing the code and benchmark for public release. Stay tuned!

## ✨ Overview

**GeoCodeBench** is a real-world benchmark for evaluating LLMs and coding agents on end-to-end geospatial code generation.

<p align="center">
  <img src="assets/overview.png" width="95%" alt="Overview of a GeoCodeBench task instance and its evaluation workflow">
</p>

- **Real-World Coverage**: 178 executable end-to-end tasks reconstructed from 162 open-source repositories, spanning **4 major categories** (*Spatial Analysis*, *Geospatial Data Engineering*, *Remote-Sensing Image Analysis*, and *Physical-Geography Analysis*) and **19 subcategories**.
- **Reproducible Workspaces**: Each task provides a natural-language specification, real geospatial input data, and a reproducible Docker environment covering 25 specialized geospatial packages.
- **Output-Oriented Evaluation**: Dedicated task-specific evaluators automatically assess generated geospatial data products across three levels: **Execution (`Exec`)**, **Structure (`Struct`)**, and **Correctness (`Correct`)**.

## 📝 Citation

If you find **GeoCodeBench** useful in your research, please consider citing our paper:

```bibtex
@article{zhou2026geocodebench,
  title   = {GeoCodeBench: A Real-World Benchmark for Geospatial Code Generation},
  author  = {Zhou, Hao and Zhang, Quanjun and Chen, Jingzhou and Sun, Weifeng and Xiao, Liang},
  journal = {arXiv preprint arXiv:2612.12374},
  year    = {2026}
}
```
