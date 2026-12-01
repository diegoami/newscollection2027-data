# News Collection data

[newscollection2027](https://github.com/diegoami/newscollection2027) collects feed
items, groups coverage of the same story, and compares claims across outlets.
This repository holds the records produced by that pipeline.

## Follow a story

Start in [clusters](clusters) and select a date and cluster JSON file. Its
`items` array identifies the articles in the story by `item_id`. To inspect
the feed records, match those IDs to the `id` fields in [items](items),
stored as one JSON object per line under year/month/day. When an analysis
has been published, open the file with the same date and cluster ID in
[analyses](analyses) for claims, sources and agreement.

## Pipeline records

| Directory | Contents |
| --- | --- |
| [pending-pairs](pending-pairs) | Candidate article pairs submitted for a same-story judgment. |
| [judgments](judgments) | Recorded decisions keyed by the two item IDs, with backend information. |
| [label-sample](label-sample) | Sampled article pairs for labelling. |
| [labels](labels) | Pair labels in JSON Lines format. |
| [rejected](rejected) | Analysis attempts with the cluster ID and recorded validation problems. |
| [runs](runs) | Dated run summaries with counts and timing. |

For the pipeline stages and operating instructions, see the producer’s
[architecture](https://github.com/diegoami/newscollection2027/blob/main/docs/ARCHITECTURE.md)
and [workflow](https://github.com/diegoami/newscollection2027/blob/main/docs/WORKFLOW.md).
