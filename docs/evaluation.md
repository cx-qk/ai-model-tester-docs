# Detection accuracy on December 14, 2026

AI Model Tester ranked the recorded model version first in **152 of 166 completed tests**. The correct version ranked second in 11 more tests and below third in the remaining three. These are results from replaying a fixed regression dataset with the matching detector version. The labels come from the recorded API responses and collection records.

[Download or inspect the group results](benchmark-2026-12-14.csv) · [How scoring works](how-it-works.md)

## What was measured?

The reference library contained 83 model versions across 16 families and 3,565 reference replies. The detector used 996 three-reply groups across 12 prompt settings to fit confidence scores. **The accuracy counts below use separate evaluation replies.** The source report found no identical prompts or reply texts shared with the reference set.

The evaluation planned 168 groups of three prompts. Each group has a recorded target model. Where a prompt was retried, the replay uses the accepted attempt selected in the evaluation report. Two Kimi K2.8 Preview groups remained incomplete, leaving 166 complete groups covering 82 target versions.

| Counting rule | Correct first choices | Rate |
| --- | ---: | ---: |
| Completed groups after retries | 152 / 166 | 91.6% |
| All planned groups after retries, counting incomplete groups as misses | 152 / 168 | 90.5% |
| All planned groups, first recorded attempt per prompt, requiring three usable replies | 88 / 168 | 52.4% |

On first attempts, 101 groups supplied three usable replies. The last row measures the chance of obtaining a complete and correct result without retries in this collection.

## How much did the third reply help?

We scored each completed group three times in the recorded prompt order. The one-reply test uses the first **selected** reply, even if collecting it took a retry. All three runs use the same 83 candidates. A rejected sequence stays in the denominator.

| Replies | Top 1 | Top 3 | Rejected |
| --- | ---: | ---: | ---: |
| 1 | 132 / 166 | 153 / 166 | 4 |
| 2 | 146 / 166 | 159 / 166 | 3 |
| 3 | 152 / 166 | 163 / 166 | 0 |

Top 1 counts exact model versions ranked first. Top 3 includes ranks 1, 2 and 3. For example, if Gemini 3.7 Flash generated the reply and ranked second behind Gemini 3.8 Flash, the test counts toward Top 3 only.

## Verify the figures

The [CSV](benchmark-2026-12-14.csv) has one row per planned group. The three rank columns give the position of the recorded model. An empty rank marks an incomplete test. A value of `rejected` marks a sequence that failed the checks. The three choice columns list the final three-reply predictions in order.

In a spreadsheet, filter to `complete = 1` and count `rank_3_replies = 1` for Top 1. Count ranks 1 through 3 for Top 3. To verify all rows with Python 3, run this from the repository root.

```python
import csv

with open("docs/benchmark-2026-12-14.csv", encoding="utf-8", newline="") as f:
    rows = list(csv.DictReader(f))

complete = [r for r in rows if r["complete"] == "1"]
print("Completed / planned", len(complete), len(rows))
columns = ["rank_1_reply", "rank_2_replies", "rank_3_replies"]
for n, column in enumerate(columns, start=1):
    ranks = [r[column] for r in complete]
    first = ranks.count("1")
    top3 = sum(rank in {"1", "2", "3"} for rank in ranks)
    print(n, "reply" if n == 1 else "replies", first, f"{first / len(ranks):.1%}",
          top3, f"{top3 / len(ranks):.1%}", "rejected", ranks.count("rejected"))

print("All planned", first, len(rows), f"{first / len(rows):.1%}")
print("First attempts with three usable replies",
      sum(r["first_pass_usable"] == "3" for r in rows))
print("First attempts correct", sum(r["first_pass_rank"] == "1" for r in rows))
```

## Evaluation records

The [versioned evaluation report](https://github.com/Ikaleio/dubias/blob/63661b98e1581599a4b3483aa328bba97e4483e9/holdout/report/latest.json) records the selected attempts, the first-attempt results and the full three-reply rankings. Match each CSV `group` to the report’s `groups[].id`. The one- and two-reply columns come from replaying the corresponding prefixes with partial scoring enabled.

| Artifact | Identifier |
| --- | --- |
| Snapshot | `63661b98e1581599a4b3483aa328bba97e4483e9` |
| Evaluation set | `holdout-1eae36fa-5cae-46c5-ac47-877414c628f0` |
| Reference data SHA-256 | `f478a137ded80f78953c40757cb8c2400291800a847a963b4a86c6548c6f34c4` |
| Detector binary SHA-256 | `37c2117e6c96658a23affeb43fffe65504aef3ee50e29fc33c998e99c2e1fda7` |

The [hosted detector file](https://aimodeltester.com/model-tester/shared_detector.bin) matched the detector SHA-256 above on December 18, 2026. That URL follows the live deployment. To check which version you downloaded, save it as `shared_detector.bin` and run the following command.

```sh
python -c "import hashlib, pathlib; print(hashlib.sha256(pathlib.Path('shared_detector.bin').read_bytes()).hexdigest())"
```

For a full replay, use `holdout/samples.jsonl` and `data/shared_detector.bin` at the snapshot above. For each complete group, match each sample ID and selected attempt, preserve prompt order and score the first one, first two and all three with `analyzeSharedOutputs` in `shared/shared-detector.ts`. Compare each three-reply ranking with the report’s `result.truth_rank` and `result.top3`. The CSV contains model IDs and outcomes only.
