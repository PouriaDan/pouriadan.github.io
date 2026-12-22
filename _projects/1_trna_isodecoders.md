---
layout: page
title: tRNA isodecoder analysis
description: Telling apart near-identical tRNAs from raw nanopore signals with deep learning
importance: 1
category: research
related_publications: true
---

**Ph.D. research · GenomeTechLab, Northeastern University · Advisor: Prof. Miten Jain**

Transfer RNAs come in families of _isodecoders_: molecules that carry the same anticodon but differ by only a few nucleotides. Nanopore sequencing reads tRNAs directly as ionic current, but the signals are long, noisy, and hard to tell apart with conventional basecalling and alignment.

This project treats the problem as multitask learning on raw sensor time series:

- A transformer model jointly **classifies** each read and **segments** it into its structural regions, trained on millions of signals across multiple GPUs. It reaches about **98% accuracy** and **0.98 segmentation IoU** on models for _E. coli_ and _S. cerevisiae_.
- A **model-guided alignment** stage built on those predictions (an augmented Needleman–Wunsch with a Smith–Waterman fallback) recovers **2.6% (_E. coli_) and 13.1% (_S. cerevisiae_) more aligned reads than BWA-MEM**, at higher alignment identity.

The methods are released as [tRNAZAP](/projects/2_trnazap/) {% cite akeson2026isodecoder daneshvarkakhaki2026trnazap %}.
