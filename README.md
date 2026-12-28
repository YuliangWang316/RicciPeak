# RicciPeak

RicciPeak calls broad histone domains from paired-end ChIP-seq and matched Input. It selects intervals on one subset of fragments and scores enrichment on another. The reported scores are exploratory. They do not establish interval-level false discovery rate control or prove that signal is continuous within a peak.

## Get the code

The MIT-licensed **[complete source tree](RicciPeak-0.1.dev1-source.zip)** includes the Python implementation, installation tests, bilingual examples, benchmark scripts and figure code. [Download the wheel](riccipeak-0.1.dev1-py3-none-any.whl) for a prebuilt installation. Check your downloads against [SHA256SUMS](SHA256SUMS).

The files here are a distribution of version **0.1.dev1**. Unpack the source before running the examples. From a local copy of this repository, use Linux or macOS and Conda.

```bash
python3 -m zipfile -e RicciPeak-0.1.dev1-source.zip .
cd RicciPeak
conda env create -n riccipeak-dev1 -f environment.yml
conda activate riccipeak-dev1
unset PERL5LIB PYTHONHOME PYTHONPATH
python -m pip install --no-deps .
riccipeak verify
python -IB tests/test_installed.py
```

To work from a full Git checkout instead, download the [Git bundle](RicciPeak-0.1.dev1.bundle) to a fresh directory and run `git clone -b main RicciPeak-0.1.dev1.bundle RicciPeak`. The bundle contains the same 157 source files, the main branch and the v0.1.dev1 source tag.

## Try a synthetic example

```bash
work=$(mktemp -d)
python -IB -m riccipeak smoke --out "$work/toy"
python -IB -m riccipeak call --sample-json "$work/toy/weak_long.json" --out "$work/example"
cat "$work/example/peaks.bed"
```

The expected interval is chrToy [18400, 33600). Each command needs a fresh output directory. These checks do not estimate biological performance.

[English tutorial](Tutorial_EN.md) · [中文教程](Tutorial_zh.md) · [Release identity](IDENTITY.md) · [License](LICENSE) · [Rights](RIGHTS.md) · [Citation](CITATION.cff)

See `reproduction/README.md` in the source archive for the numerical checks and print figures. These require the matching numbered study supplements and, for the figures, separately licensed fonts. This release contains no alignments, external programs or manuscript files.
