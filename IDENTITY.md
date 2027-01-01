# RicciPeak release history

Use the identifier of the implementation actually run. The development build, the later CLI defaults and the simulation procedures are distinct.

| Build | Default | Identifier |
|---|---|---|
| 0.1.dev1 | Archived read-name split | [10.5281/zenodo.25713169](https://doi.org/10.5281/zenodo.25713169) |
| 0.1.0rc1 | Legacy read-name split with diagnostics | [10.5281/zenodo.25744389](https://doi.org/10.5281/zenodo.25744389) |
| 0.1.0rc2 | Seeded random allocation in the order in which paired fragments are completed | [10.5281/zenodo.25855172](https://doi.org/10.5281/zenodo.25855172) |

## What changed in 0.1.0rc2

The packaged study engine has the same file bytes as the rc1 payload. For the current default, the wrapper supplies a separate PCG64 random stream for each library using the fixed seed 17, library index and stream offset. Stream 0 is the default. Pair order and the stream are part of the method specification. A nonzero stream is accepted only in iid mode.

The CLI annotates the results with the version and assignment, records diagnostics, and supports a separate descriptive replicate consensus command. Consensus reports overlap without pooling fragment counts. Treat adjusted enrichment statistics as exploratory.

The matching study analyses include simulator-order draws and completed-pair-order runs. Replaying a simulator-order mean requires the original input and draw provenance. It is not produced by a default invocation or a single stream offset. The analytical software archive contains code for the reported study summaries starting at the supplied measurements. The exact input ZIPs are separate. The source ZIP and wheel retain the candidate build metadata for provenance.

## R10C analysis release

The [R10C archive](https://doi.org/10.5281/zenodo.25864014) versions analysis and figure code separately from the method. R10C packages the unmodified 0.1.0rc2 caller and a new workflow that requires the matching data supplements. Use the version string `0.1.0rc2` for the Python package. The distribution tag `v0.1.0rc2-r10c` identifies this combination. The earlier [rc2 distribution](https://doi.org/10.5281/zenodo.25855172) retains the previous analysis snapshot.

## Integrity

For a GitHub repository checkout use its root SHA256SUMS. For the three release downloads use the SHA256SUMS attached to the release. The caller source archive and analysis archive each include an internal manifest. The Git bundle contains an unpacked history with the caller in the root and the analysis in reproduction/. Older files and citations remain accessible at their own version tags.
