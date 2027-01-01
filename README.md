# RicciPeak

RicciPeak identifies broad histone domains from paired-end ChIP-seq and matched Input. It uses separate fragments for discovery and whole-interval enrichment testing. A small adjusted P value does not establish continuity through an internal valley or guarantee interval-level false discovery rate control.

## Analysis update · R10C

The caller remains **0.1.0rc2**. Its source and wheel are unchanged. The [R10C workflow](RicciPeak-0.1.0rc2-r10c-reproduction.zip) adds four checks for the weighting of simulation scenarios, the cost of withholding internal joins, gene-expression matching and GC sensitivity of chromatin-contact comparisons. It also includes revised graphics and a source-index check. Cite [the R10C analysis release](https://doi.org/10.5281/zenodo.25864014) for these scripts and the software version actually used for peak calling.

## Choose the implementation

| Version | Assignment and intended use | Permanent archive |
|---|---|---|
| 0.1.0rc2 | Current release candidate. The default is seeded Bernoulli assignment in completed-pair order. Includes split diagnostics and descriptive consensus across replicates. | [Zenodo](https://doi.org/10.5281/zenodo.25855172) |
| 0.1.0rc1 | Earlier candidate. The default is the legacy read-name assignment. | [Zenodo](https://doi.org/10.5281/zenodo.25744389) |
| 0.1.dev1 | Frozen original study implementation. | [Zenodo](https://doi.org/10.5281/zenodo.25713169) |

**Changing versions can change calls.** The rc2 engine payload matches rc1. The wrapper changes the default allocation. Use `--assignment legacy` for the earlier read-name rule or `--assignment stable` for the alternative deterministic rule. Keep the input order, alignment checksums, assignment and stream with each result. The software default does not recreate the simulator-order draws. See [version notes](IDENTITY.md).

## Install and test

Download the [source archive](RicciPeak-0.1.0rc2-source.zip) and extract it in a fresh directory. The commands below use the environment in the archive and run on macOS or Linux.

```bash
python3 -m zipfile -e RicciPeak-0.1.0rc2-source.zip .
cd RicciPeak
conda env create -f environment.yml
conda activate riccipeak-rc2
unset PERL5LIB PYTHONHOME PYTHONPATH
python -m pip install --no-deps .
python -m pip check
python -IB -m riccipeak verify
python -IB tests/test_installed.py
python -IB tests/test_diagnostics.py
python -IB tests/test_revision.py
python -IB tutorial/demo.py --out demo
```

Alternatively, install the [wheel](riccipeak-0.1.0rc2-py3-none-any.whl) into the same environment. The tests and example are in the source archive. The example creates synthetic paired-end alignments locally. The expected intervals are chrToy [18400, 33600) for the legacy example and [18000, 31600) for the seeded example using stream 7.

A real run requires a coordinate-sorted, indexed paired-end IP BAM, matched Input, chromosome lengths and a callable mask in the same assembly. Consult the [English guide](Tutorial_EN.md) or [中文教程](Tutorial_zh.md). Record stream identifiers explicitly for each IP. The consensus command summarizes coverage across replicate peak sets without computing a new P value.

## Reproduce the analyses

Extract the [R10C analysis archive](RicciPeak-0.1.0rc2-r10c-reproduction.zip) to a clean directory. It contains the numerical and plotting programs, a file inventory and a staging command. Use the three matching study data archives listed in the analysis README. The code archive contains no study data, manuscript, alignments, third-party executables or licensed fonts.

The workflow reads archived measurements. It does not recreate the underlying alignments or native caller runs. The checks cover simulation overlap, domains and endpoints, controls, replicate profiles, HiddenDomains, gene expression and chromatin contacts. After staging, the four R10C analyses can also run independently of plotting.

For an unpacked source checkout with the earlier versions, download the [Git bundle](RicciPeak-0.1.0rc2-r10c.bundle) and run:

```bash
git clone -b main RicciPeak-0.1.0rc2-r10c.bundle RicciPeak
```

The bundle contains the caller in the project root and the analysis programs under `reproduction/`. Its tags identify unpacked source commits. The public GitHub tags identify the packaged distributions. The [previous workflow](RicciPeak-0.1.0rc2-reproduction.zip) requires earlier input archives.

[Release assets](https://github.com/YuliangWang316/RicciPeak/releases/tag/v0.1.0rc2-r10c) · [Analysis DOI](https://doi.org/10.5281/zenodo.25864014) · [File checksums](SHA256SUMS) · [License](LICENSE) · [Rights](RIGHTS.md) · [Citation](CITATION.cff)
