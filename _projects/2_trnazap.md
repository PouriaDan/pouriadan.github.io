---
layout: page
title: tRNAZAP
description: Deep learning toolkit for nanopore tRNA signal analysis
importance: 1
category: software
github: https://github.com/genometechlab/tRNAZAP
---

[**tRNAZAP**](https://github.com/genometechlab/tRNAZAP) is an open-source deep learning toolkit for nanopore tRNA signal analysis. At its core is a multitask transformer that jointly classifies and segments raw, noisy nanopore signals, separating tRNA isodecoders that differ by only a few nucleotides, followed by a model-guided alignment stage.

- Joint classification and segmentation of raw ionic current signals
- Trained at scale with multi-GPU, mixed-precision training in PyTorch
- About 98% classification accuracy and 0.98 segmentation IoU on _E. coli_ and _S. cerevisiae_ models
- Model-guided alignment that recovers more reads than BWA-MEM at higher identity

Code: [github.com/genometechlab/tRNAZAP](https://github.com/genometechlab/tRNAZAP)

Paper: P. Daneshvar Kakhaki, S. Akeson, N. Ghohabi Esfahani, R. L. Abu-Shumays, M. Jain. _tRNAZAP: Deep learning toolkit for nanopore tRNA signal analysis._ bioRxiv, 2026.
