# LCMS analysis

Here we will provide a guide for the processing of raw LCMS output files from metabolomics and lipidomics runs, how to undertake curation and annotation, and approaches for their analysis downstream.

- [LCMS analysis](#lcms-analysis)
  - [Overview](#overview)
    - [Analysis workflow](#analysis-workflow)

## Overview

The MS-DIAL software we recommend provides a pipeline for untargeted metabolomics. Its outputs then require thorough quality control measures and additional annotation steps. Additional annotation with HMDB and/or LipidMaps supplements the annotations provided through standards and MS-DIAL to ensure we can retain and utilise the maximum number of features.

### Analysis workflow

1. [Process raw LCMS data with MS-DIAL](./raw-data-processing)
2. [Perform automated quality control with `pmp`](./pmp-preprocessing)
3. Secondary feature annotation with HMDB/LipidMaps
4. Manual curation of annotated spectra
5. Downstream analysis