# CardShift-CN · Evaluation data v1.0.0

Can a model accept the yellow chicks and reject the white ones when both requests refer to the same photograph? Open [the product photo](images/c2/c29ec366509af68cdf5dd68a8c5f67791a31d7f312ec27aadf718dd6912761cb.jpg) and compare `CS0779` with `CS0344`. Only one character changes.

[Code and predictions](https://github.com/AresML-arch/CardShift-CN) · [Download v1.0.0](https://github.com/AresML-arch/CardShift-CN-data/archive/refs/tags/v1.0.0.zip) · [Manifest](manifest.json) · [License](LICENSE)

The data cover Chinese shopping requests, listing text and photographs. The benchmark asks whether the **selected variant** satisfies explicit requirements. A different variant shown in the listing may have different attributes. Price and budget are outside the task. We use a binary reference and threshold the model's integer relevance score at 3 on a 0–4 scale.

| Evaluation set | Units | Positive | Negative |
|---|---:|---:|---:|
| Single cards, 721 products | 1,829 | 904 | 925 |
| Retrieved candidates, 469 queries | 1,451 | 734 | 717 |
| Total original records | 3,280 | 1,638 | 1,642 |

The 193 alternate openings increase the input count to 3,473. They do not increase the number of independently labeled items. The photographs occupy 949,768,714 bytes across 2,168 files. All are ordinary files in Git.

## Files

* [inputs.jsonl](inputs.jsonl) contains only `id`, `query`, `product_text` and the relative `image` path. Send these inputs to the model without any reference fields, pair membership or rank. An ID ending in `-r` marks a rewrite.
* [references.jsonl](references.jsonl) gives the binary label (1 = relevant), task (`single` or `recall`), provenance and review history of every original item. Each rewrite inherits the label of its original. For cards, `product` is a pseudonymous cluster, `category` identifies the deciding condition, `pilot` marks the wording and order study and `pilot_product` marks all items sharing a product with that study.
* [pairs.jsonl](pairs.jsonl) lists 726 same-card request contrasts, including 21 single-character changes, six photo contrasts and 193 wording controls. For request and photo contrasts, A is positive and B negative. For wording controls, A starts with 查找 and B with 我想找. Score a pair as correct only if both decisions match their references. Some cards appear in multiple pairs.
* [lists.jsonl](lists.jsonl) retains four positions in source order for each query. A null position stays empty. There are 196 incomplete lists and 62 complete lists with zero ideal gain. Of 211 lists eligible for nDCG@4 with complete scores, 150 have both labels and 61 contain only positives. Ties preserve source order.
* [media.json](media.json) lists SHA-256, byte count and dimensions. [manifest.json](manifest.json) pins the text files and counts. IDs retain gaps to support the historical score audit.

## How the references were made

A shopping service supplied the source collection. The two sets reflect different request versions. Most single-card records began as requests constructed from product evidence. After rewriting, the surviving card origins are 1,738 generated requests (`mock`), 40 original queries (`raw`), 24 intent summaries (`rewrite`) and 27 image contrasts (`contrast`). The deciding condition can be identity, appearance, structure, functional or spatial fit, or visual style. Retrieved candidates come from an earlier search snapshot with missing positions. These sets cannot estimate the frequency of errors in live traffic.

The labels are **historical, model-assisted references**. On cards, two earlier model judges agreed with the original label on 1,032 records, disagreed with one another on 540 and jointly disagreed with the label on 257. Further review retained the original labels. The candidate set contains 544 consensus references and 907 with a review record. Some historical reviews were triggered by model disagreement. The data provide no estimate of independent human agreement. An unobserved feature can leave relevance unresolved. The evaluated records have determinate references.

## Release boundary

Before distribution we replaced identifiers, checked text, reviewed photo metadata and screened image content for identifying or rights-sensitive material, including contact information. Excluding 66 source image files removed 65 cards and 38 candidates from the historical 3,383 records. We stripped embedded metadata without changing decoded pixels. Two retained source files collapsed to one byte-identical copy. The screened subset can differ in difficulty. Labels, product text and photographs can still contain omissions, visible marks and commercial imagery.

The data are an evaluation set. To make comparisons interpretable, report the version and any use of these items for training, prompt development or model selection. Keep this disclosure separate from the license terms. No training corpus, private weights, user identifiers, source URLs or independent confirmation set is included.

## Use and attribution

The provider authorized release of the de-identified records and product photographs. See the [Apache License 2.0](LICENSE) and [NOTICE](NOTICE) for attribution, changes and third-party rights. Brands, likenesses and other third-party rights may need separate clearance for particular uses. Report concerns through GitHub's content reporting mechanism with the affected ID or image digest.

Suggested reference during anonymous review: *CardShift-CN, evaluation data and protocol, release 1.0.0 (2026)*, with a link to this version.
