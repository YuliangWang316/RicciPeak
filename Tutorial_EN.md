# RicciPeak 0.1.0rc1 user guide

Call a domain on a 60,000 bp artificial chromosome, inspect the evidence for that call and prepare a paired-end ChIP-seq sample. The example runs locally without study files or cluster access. Creating a Conda environment requires access to the listed channels or a populated cache.

## 1. Install the release candidate

Run from the source root on Linux or macOS. Use a new Conda environment and stop if any command fails.

```bash
conda env create -f environment.yml
conda activate riccipeak-rc1
unset PERL5LIB PYTHONPATH PYTHONHOME
python -m pip install --no-deps .
python -m pip check
python -IB -m riccipeak verify
```

Expect `PACKAGE_MEMBERS_MATCH`. The reference environment uses Python 3.11.13, NumPy 2.3.3, SciPy 1.16.0 and pysam 0.23.3. If you already installed this build, activate its environment and run the final two checks. If another environment uses this name, append `-n riccipeak-review2` to the creation command and activate that name instead. Keep the original environment intact.

## 2. Run the example

The example needs a fresh directory named example.

```bash
cd tutorial
python -IB demo.py --out example
```

After printing `ALL_FOUR_H01_CASES_MATCH`, the script runs the weak-domain case separately and verifies its BED checksum. Look for `EXAMPLE_OK` and the output path.

| Case | Expected result |
|---|---|
| strong_short | chrToy [11400, 20600) |
| weak_long | chrToy [18400, 33600) |
| identical_null | valid_empty with zero peaks |
| strong_repeat | BED identical to strong_short, byte for byte |

## 3. Follow one weak domain through the output

```bash
cat example/weak/peaks.bed
head -n 2 example/weak/hybrid_candidates.tsv
head -n 2 example/weak/domains.tsv
python -m json.tool example/weak/run.json
```

The signal spans [18000, 34000), or 16,000 bp. The call spans [18400, 33600), or 15,200 bp. BED coordinates start at zero and exclude the right endpoint. The entire call lies within the true domain, giving a base-pair Jaccard index of 15,200 / 16,000 = 0.95. The call misses 400 bp at each end. Strong evidence for enrichment can coexist with imprecise boundaries.

Read all six rows of `scale_candidates.tsv`. Row six spans [24200, 27800), only 3,600 bp. A scale must cover at least half of the 15,200-bp candidate, or 7,600 bp. Rows one to five clear this threshold. Row one has time zero, so only the four positive scales in rows two to five count towards persistence. No 1-kb core clears the 1.5-fold requirement. Persistence alone retains the candidate. The score uses the 456 IP and 304 Input fragments in the scoring subset.

| File | What to check |
|---|---|
| run.json | First confirm a zero process exit code. Check sample_id, status, n_candidates and n_peaks. Here they read toy_weak, nonempty, 1 and 1. |
| hybrid_candidates.tsv | This file records selection before testing. Here branch is broad and retain is True. Four positive smoothing scales support the interval. Including scale 0 brings the total to five. The core branch requires a contiguous enriched core. The both label means that both rules passed. |
| domains.tsv | The heldout_chip and heldout_input counts are 456 and 304. The descriptive full-library counts are 912 and 608. The test uses the held-out counts. With only one candidate tested here, pvalue_model and qvalue_model both equal approximately 3.425 × 10⁻⁶. |
| peaks.bed | This file contains intervals that passed the model threshold. Read pvalue_model and qvalue_model in domains.tsv for the raw and adjusted model scores. |

**Interpreting q ≤ 0.05.** RicciPeak performs a one-sided enrichment test and applies the Benjamini–Yekutieli adjustment across retained candidates on all chromosomes in the sample. The 0.05 cutoff is a model-based decision rule. It does not establish an observed false discovery rate below 5%, a 95% probability that a particular peak is genuine or a 5% probability that a background library yields any peak. Both fragment sets come from the same library. Partitioning alone does not guarantee statistical independence. Use independent biological replicates to assess reproducibility.

## 4. Prepare an existing sample

From the tutorial directory, copy `sample.example.json` to a separate analysis directory. Keep the original template intact. Use this section only when you have chosen an existing sample.

```bash
mkdir ../my_analysis
cp sample.example.json ../my_analysis/sample.json
cd ../my_analysis
```

Edit `sample.json` before proceeding. Replace all example values. Use one manifest and a fresh output directory for each IP replicate.

- Set `chip_bam` to the absolute path of one IP BAM. Supply a list of absolute paths to one or more independent matched controls in `input_bams`. Each file must be distinct, including the IP.
- Set `layout` to `PE`. Supply coordinate-sorted paired-end BAMs with accessible indices. Single-end libraries and fragment BED files are unsupported.
- Check the assembly name, chromosome names and lengths against the two-column `chrom_sizes` file and the BAM headers. Set `analysis_bed` to the BED of intervals eligible for analysis. Keep this mask and preprocessing consistent across callers.
- Set `sample_id` to an informative label. Save the manifest, inspect its JSON syntax and run the caller.

**Check for chimeric alignments in every IP and Input.** By default, RicciPeak stops if it encounters even one supplementary alignment (flag `0x800`) or a primary alignment with an `SA` tag. If the error mentions `Stage1 validated template BED/BAM`, the BED alternative applies to an internal workflow only. The public command rejects `chip_templates_bed` and `input_templates_beds`. The `analysis_bed` file defines the genomic mask and cannot replace a BAM.

Keep the original files. In a separate copy, exclude each affected template in full, including both mates and associated alignments. Deleting only the tag or the supplementary record can leave a chimeric fragment in the analysis. Use the same exclusion policy for IP and Input, record the number of excluded templates, sort the resulting BAMs by coordinate and rebuild their indices. Update the manifest to point to the new files.

```bash
python -m json.tool sample.json
python -IB -m riccipeak call --sample-json sample.json --out result_01
```

On success, inspect `result_01/run.json` before reading the candidate table, test table and BED. If the call fails, retain standard error and `failure.json` if present. Record a valid zero only when the command succeeds and the report states `valid_empty` with zero peaks. An empty or missing BED alone cannot establish this. Retry in a fresh directory such as `result_02` after addressing the cause.

## 5. Preserve the run

Keep the environment, input hashes, commands and outputs. The run identifier is explained in ../IDENTITY.md. Check local paths and sample identifiers before sharing any result.

## What can be reproduced locally

The example checks the installed caller on artificial reads. To audit study results from archived measurements or rebuild figures, see ../reproduction/README.md. These steps use separately distributed study materials.

## Check the split before interpreting an enrichment score

The optional audit_assignment.py script uses the installed 0.1.0rc1 counting code and leaves the sample and peak files untouched. It accepts the same paired-end manifest with absolute paths. After running the example in section 2, run this command from tutorial.

    python -IB audit_assignment.py --sample-json example/toy/weak_long.json

The artificial weak example has a discovery fraction of 0.5 in each library. It gives 30 complete 2-kb windows, six complete 10-kb windows and a ratio of zero at both scales. Here the IP minus Input profiles in the two halves are identical. This deliberately structured example illustrates why a global 50:50 split is insufficient evidence of independence. It is outside the evaluation sets.

The script compares the variance of the difference between the two profiles with its expectation under independent fair assignment of fragments. It reports the ratio alongside Pearson correlation. The counts are raw and the windows are nonoverlapping, fixed to the chromosome origin, complete and unmasked. An undefined number is printed as null. For a new paired-end analysis, replace the example path with the sample JSON and run on a machine with sufficient memory for whole-library counting. Check read naming and ordering when the ratio is far below one. Values around one do not establish independence or guarantee control of false discoveries. This script never changes an assignment, fits a cutoff or selects a peak.

Treat qvalue_model as an exploratory score. Changing the split may affect weak signal recovery. Inspect local coverage and seek independent evidence before interpreting continuity.
## 7. Inspect the split before interpreting the peaks

Run the built-in audit on the same manifest. It reports diagnostics without producing peaks.

```bash
python -IB -m riccipeak audit --sample-json example/toy/weak_long.json
python -IB -m riccipeak call --sample-json example/toy/weak_long.json --assignment stable --out example/stable
python -IB -m riccipeak call --sample-json example/toy/weak_long.json --assignment iid --stream 1 --out example/iid1
```

The default `legacy` assignment uses the original CRC32 rule. The optional `stable` mode uses the first byte of an 8-byte BLAKE2b digest of the same seed, query name and read group. The optional `iid` mode uses one PCG64 stream per library, initialized by [17, library index, stream]. Index 0 is the IP and the Inputs follow their order in the manifest. Stream 0 is the default. Changing library order or template order can change the assignment. These are sensitivity checks. The validation simulation uses separate indexed streams. A matching stream number does not reproduce those simulated draws. Record the mode before looking at results.

Read `assignment_diagnostics` in `run.json`. Each full block contains ten accepted templates in counting order. The histogram runs from zero to ten discovery assignments. Under a fair independent split, four or six assignments have combined probability 420/1024. For each complete unmasked window the report uses raw counts. It compares the variance of the discovery minus scoring profile with (1 − 1/N) times the mean total count across N windows. In the IP-minus-pooled-Input contrast, the reference counts both libraries with positive signs. A single window, no fragments or a constant profile can make individual statistics undefined. Such fields read null.

Alerts flag at least 90% of 100 or more blocks at four or six, or a per-library variance ratio outside 0.5–1.5 when at least 100 windows and 1,000 fragments are available. The report also flags an empty subset. These engineering checks are descriptive. They cannot certify error rates. Neither a quiet audit nor a ratio near one is a reason to assume that discovery and scoring are independent.

## 8. Handle split alignments explicitly

Strict mode stops on supplementary or primary SA-tagged alignments. After reviewing the cause, you can request `--skip-chimeric` with either audit or call. This scans each BAM for SA tags and supplementary alignments. For each file the program omits every record sharing a flagged query name, including untagged mates across all read groups, and indexes a temporary BAM when needed. It reports excluded names and records. Duplicate query names across read groups can lead to additional exclusions. More than two million flagged names stops the run. Allow temporary space for a filtered BAM plus its index. Keep the original BAMs. Apply the same policy to both IPs and Inputs, record it and reassess library depth.

## 9. Review a gap in a second IP

1. Before opening the second track, save the coordinates of two neighboring calls from the first IP, their gap, and equal-width segments just inside the two calls. Keep the assembly, callable mask and midpoint rule fixed. Mark a gap unassessable if either flank is shorter than the required width.
2. Use the other IP and its matched Input. On one linear scale, display both depth-normalized tracks. Record raw counts, usable library totals and the three interval lengths. Flag masked intervals and zero denominators. A common Input limits independence.
3. Compare gap enrichment with both flanks. For the archived 1.5-fold screen, record threshold support separately from the flank comparison. A supported gap can still be a local trough. Save the result even when counts are insufficient.
4. Reverse IP roles and report both directions separately. A direction swap is a sensitivity check on the same pair. It cannot supply biological boundary truth.
