---
title: Citation, license and data sources
description: How to cite QPUTwin (arXiv:2612.00700), its Apache-2.0 license terms, and the sources of its packaged calibration data.
---

# Citation, license & data sources

## Citing QPUTwin

If you use QPUTwin in your research, please cite the QPUTwin paper
([arXiv:2612.00700](https://arxiv.org/abs/2612.00700)):

```bibtex
@misc{mondal2026qputwin,
  title         = {QPUTwin: Calibration-Faithful, Service-Oriented Digital Twins of Trapped-Ion and Superconducting Quantum Processors},
  author        = {Mondal, Koustav Kumar and Buyya, Rajkumar},
  year          = {2026},
  eprint        = {2612.00700},
  archivePrefix = {arXiv},
  primaryClass  = {cs.ET},
  doi           = {10.48550/arXiv.2612.00700},
  url           = {https://arxiv.org/abs/2612.00700}
}
```

QPUTwin is also the digital-twin backend of [iQuantum2](https://koustavmondal.com/iquantum2-docs/), which simulates
quantum clouds, quantum networks and fault tolerance around the twins.

## License

QPUTwin is released under the **Apache License 2.0**. You may use, modify and redistribute it, including commercially, provided you keep the copyright and license notices (`NOTICE`) and state any changes you made. The license also grants a patent licence from contributors.

Copyright 2026 Koustav Kumar Mondal

## Data sources

The packaged calibration values cite their sources in `calibration.provenance`. They include:

* Quantinuum (Helios launch) and the Sandia/Quantinuum Helios benchmark;
* IonQ (Forte system page);
* Microsoft Azure Quantum (IonQ provider, Aria timings);
* Rigetti (Ankaa-3 launch);
* IQM and Amazon Braket (Emerald launch);
* arXiv:2608.30176 (Emerald calibration snapshot).

When you report results, also state the calibration snapshot and the `assumed_parameters` your results depend on; see [Reproducibility](research/reproducibility.md).
