# RicciPeak

RicciPeak calls broad histone domains from coordinate-sorted paired-end ChIP-seq and matched Input. It selects intervals with one subset of fragments and scores enrichment on another. A low adjusted score does not establish interval-level false discovery rate control or continuity of the signal within a peak.

## Choose a version

| Version | Intended use | Files |
|---|---|---|
| 0.1.0rc1 | Release candidate with fragment diagnostics, optional sensitivity analyses and extended benchmark and figure programs | [Source](RicciPeak-0.1.0rc1-source.zip) · [Wheel](riccipeak-0.1.0rc1-py3-none-any.whl) · [Zenodo](https://doi.org/10.5281/zenodo.25744389) |
| 0.1.dev1 | Frozen study implementation | [Original release](https://github.com/YuliangWang316/RicciPeak/releases/tag/v0.1.dev1) · [Zenodo](https://doi.org/10.5281/zenodo.25713169) |

The candidate retains the original engine and the default legacy assignment. Use the archived 0.1.dev1 distribution for exact software provenance. The optional stable and independent assignments and whole-query-name exclusions can change calls. Always record these settings. Cite the version that you used.

## Install the release candidate

Download and extract the source ZIP into an empty directory on Linux or macOS. From a copy of this distribution repository, run the following commands.

```bash
python3 -m zipfile -e RicciPeak-0.1.0rc1-source.zip .
cd RicciPeak
conda env create -f environment.yml
conda activate riccipeak-rc1
unset PERL5LIB PYTHONHOME PYTHONPATH
python -m pip install --no-deps .
python -m pip check
riccipeak verify
python -IB tests/test_installed.py
python -IB tests/test_diagnostics.py
```

For a full source checkout with both versions, download the [Git bundle](RicciPeak-0.1.0rc1.bundle) to a fresh directory and run `git clone -b main RicciPeak-0.1.0rc1.bundle RicciPeak`. The version tag inside the bundle identifies the unpacked source. GitHub tags identify the corresponding distributions. The candidate archive and source checkout contain the same 175 files.

## Test on a synthetic chromosome

```bash
work=$(mktemp -d)
python -IB -m riccipeak smoke --out "$work/toy"
python -IB -m riccipeak audit --sample-json "$work/toy/weak_long.json"
python -IB -m riccipeak call --sample-json "$work/toy/weak_long.json" --out "$work/example"
cat "$work/example/peaks.bed"
```

Expect the interval chrToy [18400, 33600). Use a new output directory for every call. The example checks installation. It does not measure biological performance.

## Reconstruct the analyses

Read `reproduction/README.md` and `reproduction/extended/README.md` in the extracted source. The first describes the original archived replay. The second covers additional tests of fragment assignment, signal strength, domain recovery, experimental support and the revised figures. They require the matching study supplements. Some steps also need public reference tables and separately licensed fonts. This distribution contains no alignments, third-party executables or manuscript files.

[English tutorial](Tutorial_EN.md) · [中文使用教程](Tutorial_zh.md) · [Identity](IDENTITY.md) · [Checksums](SHA256SUMS) · [MIT license](LICENSE) · [Rights](RIGHTS.md) · [Citation](CITATION.cff)
