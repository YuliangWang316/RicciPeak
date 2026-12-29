# Study and release identity

RicciPeak 0.1.dev1 uses the study implementation core_or_persistent_weak_20261207_dev1. The stable identifier in the engine output is classical_ricci_v12_hybrid_dev1. The package contains one integrated caller.

| Object | SHA-256 |
|---|---|
| Original study manifest | db7145da93ac14e395fdebcf69b602d2b30db02a57018266d9701744a5d42562 |
| Public package manifest | 2e3ebdabfb20b8fea50b26b00fb56411ba0f17dea88657e1dde40b53ff56ddd9 |
| Shared launcher, cli.py | 35cce1bb31044fb8331039440806360e06aeb314056b29e6630c4d458a8b358b |
| Expected smoke output | f2788b14e7264a7230d58e6fba680b240da09d9cb23c5b112d2e24295ee11aa6 |

All 16 computational and supporting files other than the payload README, provenance and manifest are byte-identical to the study source. This includes all engine Python files, model configuration, test references and the command launcher. The public package replaces the historical handoff note, omits site job identifiers and receipt metadata, and refreshes the manifest. The outer wrapper verifies that manifest and warns about exploratory scoring. Packaging metadata, documentation and licensing also differ. These changes leave the algorithm, tested parameters and expected peaks unchanged.

For the original study source, consult Additional file 1 of the study. The release does not include BAM data, the manuscript or comparator binaries.

## Release candidate 0.1.0rc1

The pinned study payload remains byte-for-byte unchanged. The outer CLI records diagnostics and offers two optional assignment alternatives and explicit whole-query-name exclusion. Only the default legacy assignment with strict processing is intended to replay the study implementation. Additional diagnostics and CLI metadata change run.json. The software DOI 10.5281/zenodo.25713169 identifies the earlier release. The benchmark and plot extension reads archived values. It does not alter the caller or run the final test.
