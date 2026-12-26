# Precise Records, Unstable Meanings

**Does a 65% flag rate mean the agent failed 65% of the time?** In one
twelve-week deployment, a detector flagged 20,860 of 31,904 scored turns
after deduplication. Without independent labels for flagged and unflagged
turns, the failure rate remains unknown.

[Read the paper](https://hermes-labs.ai/research/precise-records-unstable-meanings) · [PDF](precise-records-unstable-meanings-ai-agent-telemetry-validity.pdf) · [Publication index and summaries](https://github.com/hermes-labs-ai/hermes-publications/tree/main/papers/precise-records-unstable-meanings)

## Try the audit

[Open in Colab](https://colab.research.google.com/github/hermes-labs-ai/research-playground/blob/22a00128633538ecdbf8b2bd55e046de1e836013/notebooks/telemetry.ipynb) and choose **Runtime → Run all**, or [read the Python notebook on GitHub](https://github.com/hermes-labs-ai/research-playground/blob/22a00128633538ecdbf8b2bd55e046de1e836013/notebooks/telemetry.ipynb). The examples run without a data download.

| Exercise | What to change | What to look for |
| --- | --- | --- |
| 1. Time between events | Set `cap_minutes` to 60, then 15. | The median stays at 86.31 seconds. The sum falls from 8,996.36 to 5,273.29 hours. |
| 2. Missing scores | Give the missing case a pass, then a failure. | One of two recorded cases passed. The full three-case plan could score 2/3 or 1/3. |
| 3. Detector flags | Hold the flag count fixed and vary the assumed labels. | The same 65.38% flag rate is compatible with hypothetical failure rates of 8.46% and 30.09%. |

The first exercise uses [TraceLab v0.0.2](https://github.com/uw-syfi/TraceLab/releases/tag/v0.0.2) from the University
of Washington’s SyFI Lab (Zhu et al., [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).
Hermes Labs applied several time caps to positive gaps before user messages.
These intervals cannot establish hours worked. The second exercise uses a
[synthetic Promptfoo and Inspect AI replay](https://hermes-labs.ai/research/examples/evaluation-coverage-report.json).
Only the third uses counts from [§5.4 of the paper](https://hermes-labs.ai/research/precise-records-unstable-meanings#sec-5-4).
Its labels are invented for teaching.

## Check a claim before publishing it

[Edit the three-case example in your browser](https://hermes-labs-ai.github.io/eval-coverage-check-action/#counts=%7B%22pass%22%3A1%2C%22fail%22%3A1%2C%22missing_record%22%3A1%7D).
Move the missing case into the failed group. Coverage rises from 2/3 to 3/3
as the pass rate among graded cases falls from 1/2 to 1/3. Which rate would
you put on an evaluation dashboard?

The paper proposes a **Telemetry-to-Claim Gate** for deciding whether a
metric supports a claim. Copy the [worksheet](supplementary/telemetry-to-claim-public-v1.0.0/operator-kit/CLAIM-WORKSHEET.md)
and compare [four worked examples](supplementary/telemetry-to-claim-public-v1.0.0/operator-kit/WORKED-EXAMPLES.md).
Write the sentence you plan to publish. Identify who produced each record,
what it counts, the population and time window, and which outcomes you
can verify. Check whether the conclusion changes when you change the
denominator or the treatment of long gaps. Record what remains unknown.

For instance, the audit found 28,055 ledger entries. Automatic retrieval
accounted for 27,938. The remaining 117 mixed several kinds of records.
**The number of completed tasks remains unknown.**

## Read and cite

> Rolando Bosch, “Precise Records, Unstable Meanings: Measurement Validity and
> Unsupported Claims Derived from AI Agent Telemetry,” Zenodo
> preprint (2026). <https://doi.org/10.5281/zenodo.21652317>

All versions · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21652316.svg)](https://doi.org/10.5281/zenodo.21652316)

[Author’s Note](https://hermes-labs.ai/research/precise-records-unstable-meanings#authors-note) · [ORCID](https://orcid.org/0009-0005-4896-1112) · [Hosted PDF](https://hermes-labs.ai/papers/precise-records-unstable-meanings-ai-agent-telemetry-validity.pdf) · [Frozen release and checksums](https://github.com/hermes-labs-ai/precise-records-unstable-meanings/releases/tag/v1.0.0)

## Files

- [Primary paper PDF](precise-records-unstable-meanings-ai-agent-telemetry-validity.pdf)
  — canonical human-readable preprint and preferred preview file.
- [Markdown manuscript](precise-records-unstable-meanings-ai-agent-telemetry-validity.md)
  — accessible plain-text manuscript.
- [LaTeX source](precise-records-unstable-meanings-ai-agent-telemetry-validity.tex)
  — paper source.
- [Supplementary ZIP](precise-records-unstable-meanings-ai-agent-telemetry-supplement.zip)
  — evidence dossier, aggregate tables, figures, operator kit, technical report,
  verifier, and package-level licenses for download or redistribution.
- [Expanded supplementary directory](supplementary/telemetry-to-claim-public-v1.0.0/)
  — the same 43-file supplement, available for browsing without extraction.
- [metadata.json](metadata.json) — portable Schema.org `ScholarlyArticle` identity and
  discovery metadata.
- [CITATION.bib](CITATION.bib) and [CITATION.cff](CITATION.cff) — citation
  metadata.
- [codemeta.json](codemeta.json) — CodeMeta 2.0 software/archive metadata.
- [.zenodo.json](.zenodo.json) — Zenodo deposit metadata mirroring the canonical record.
- [llms.txt](llms.txt) — machine-readable summary for retrieval agents.
- [LICENSE.md](LICENSE.md) — content and software licensing summary.
- [SHA256SUMS](SHA256SUMS) — checksums for the files listed at this revision. The
  `SHA256SUMS` attached to the GitHub Release is a separate two-file manifest
  covering only the downloadable PDF and supplementary ZIP.

## Verification and evidence boundary

From the repository root, verify the files listed for this revision.

```bash
shasum -a 256 -c SHA256SUMS
```

On `main`, also verify the expanded supplement.

```bash
cd supplementary/telemetry-to-claim-public-v1.0.0
python3 verify.py
```

The verifier checks the supplement's internal file manifest, selected
manuscript-to-aggregate number bindings, basic public-privacy patterns, local
links, and PDF metadata. It does **not** reproduce the private
raw-to-aggregate pipeline, establish the correctness of the study's
interpretation, or constitute independent replication.

For the exact public/private evidence boundary and reuse terms, see
[RELEASE-BOUNDARY.md](supplementary/telemetry-to-claim-public-v1.0.0/RELEASE-BOUNDARY.md),
[content and aggregate-evidence licensing](supplementary/telemetry-to-claim-public-v1.0.0/LICENSE-CONTENT.md),
and [code licensing](supplementary/telemetry-to-claim-public-v1.0.0/LICENSE-CODE.txt).

## Related work

The conceptual companion examines how retained interpretations can guide
later decisions.

> Rolando Bosch, “The Generative Horizon: Applied Hermeneutics, Linguistic
> Attractors, and the Limits of Model Self-Report,” Zenodo
> preprint (2026). <https://doi.org/10.5281/zenodo.21659634>

The empirical study does not depend on, test, or validate the conceptual
framework.
