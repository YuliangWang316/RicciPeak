# RicciPeak

RicciPeak identifies broad histone domains from paired-end ChIP-seq and matched Input. It uses separate fragments for discovery and whole-interval enrichment testing. A small adjusted P value does not establish continuity through an internal valley or guarantee interval-level false discovery rate control.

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

The [analysis archive](RicciPeak-0.1.0rc2-reproduction.zip) contains the numerical and figure programs, with checks for the exact input archive versions. See its README for the separate data requirements and commands. The scope includes domain and endpoint metrics, recall settings, split sensitivity, HiddenDomains diagnostics and comparisons with RNA and Hi-C measurements. The workflow starts at archived measurements. It cannot reconstruct unprovided study data or stand in for native peak calling. The public code contains no study data, fonts or third-party executables.

For a source checkout with earlier releases, use the [Git bundle](RicciPeak-0.1.0rc2.bundle) and run `git clone -b main RicciPeak-0.1.0rc2.bundle RicciPeak` in an empty directory. The bundled tag identifies the unpacked source and analysis programs. GitHub tags identify the corresponding distributions.

[Release files](https://github.com/YuliangWang316/RicciPeak/releases/tag/v0.1.0rc2) · [Repository checksums](SHA256SUMS) · [License](LICENSE) · [Rights](RIGHTS.md) · [Citation](CITATION.cff)

