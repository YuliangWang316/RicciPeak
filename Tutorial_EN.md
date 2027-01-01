# RicciPeak 0.1.0rc2 | Paired-end tutorial

This local candidate calls broad histone domains with matched Input. Keep a separate installation for each software version. The two published archives cover earlier versions.

## 1. Check a clean installation

Run from the extracted source directory. A clean Linux or macOS Python 3.11 environment and indexed paired-end BAMs are recommended. Installation may need access to package repositories. The small example needs no public data download.

```bash
python3.11 -m venv .venv
. .venv/bin/activate
python -m pip install .
python -IB -m riccipeak --version
python -IB -m riccipeak verify
python -IB tutorial/demo.py --out demo
```

For the separate wheel, replace the installation line with `python -m pip install /path/to/riccipeak-0.1.0rc2-py3-none-any.whl`. The tutorial scripts live in the source and tutorial archives. Choose a fresh directory for each run. The demo ends with `EXAMPLE_OK`. It creates a synthetic reference, IP, Input and JSON files. The archived assignment yields chrToy [18400,33600) in demo/weak/peaks.bed. The random example with stream 7 yields [18000,31600) in demo/randomized/peaks.bed. These are examples of seed sensitivity.

## 2. Examine assignment before scoring

```bash
python -IB -m riccipeak audit --sample-json demo/toy/weak_long.json --stream 7
python -IB -m riccipeak call --sample-json demo/toy/weak_long.json --stream 7 --out trial
head -n 3 trial/annotated_domains.tsv
```

The default is seeded Bernoulli assignment in completed-pair order. The seed is 17 and the default stream offset is 0. A nonzero stream applies only to iid mode. The assignment diagnostics report runs of same-group fragments, ten-fragment blocks and dispersion. An unusual assignment requires review. Reordering equal-coordinate records or changing the stream can change calls. Keep the original file hashes and stream. The validation analysis used simulation order and its own recorded streams. The example cannot regenerate those draws by changing a single integer.

To check legacy results choose `--assignment legacy` with no stream offset. For deterministic assignment by query name and read group choose `--assignment stable`. Always record the mode.

## 3. Use an IP and its matched control

Make a copy of sample.example.json. Replace each path with an absolute path on your system. Use the same assembly, sequence names and lengths in the BAM headers, chromosome size file and callable BED. Use a unique sample_id. The chip_bam is a coordinate-sorted indexed IP file. The input_bams list contains the matched processed Input. The example expects paired-end layout PE. Do not supply single-end data, unaligned reads or a coverage track. The mask describes included sequence and must follow zero-based half-open BED coordinates.

```bash
python -IB -m riccipeak audit --sample-json ip1.json
python -IB -m riccipeak call --sample-json ip1.json --stream 1 --out ip1
python -IB -m riccipeak call --sample-json ip2.json --stream 2 --out ip2
```

The caller rejects supplementary or SA-tagged records by default. Inspect such data. If whole-name removal is appropriate, pass `--skip-chimeric` consistently. This removes all records for every flagged query name across read groups, including mates without a tag. It requires a second pass and temporary disk space. Retain the exclusion counts. Preprocess separately if names are reused or memory is limiting.

## 4. Read the evidence

- run.json records the version, configuration, status and diagnostics. A completed empty result and a failure have different meanings.
- peaks.bed uses zero-based, half-open genomic coordinates. hybrid_candidates.tsv and scale_candidates.tsv contain the discovery evidence.
- annotated_domains.tsv begins with a JSON comment and then a tab-separated header. Skip the comment when importing a table. BY_adjusted_P measures model-based evidence for total enrichment in an interval. The compatibility output domains.tsv retains qvalue_model. The cutoff does not establish domain continuity or general FDR control.
- Inspect both flanks and the middle of a proposed join in a separate IP. Flag weak or unassessable troughs for review. Biological replication and within-library assignment address different questions.

## 5. Summarize independent replicate sets

```bash
python -IB -m riccipeak consensus --bed ip1/peaks.bed ip2/peaks.bed --minimum 2 --chrom-sizes chrom.sizes --out shared
```

Use separate biological replicates for the same mark, assembly, mask and cell context. Each input file contributes at most one vote per base. depth.bedGraph reports the number of supporting files. consensus.bed contains regions meeting the requested count. consensus.json records checksums and settings. The coverage rule supplies no pooled P value. Do not count repeat splits or copies of one IP as independent replicates.
