# Chlorella center detector · 0.4.0

The five reserved photos contained **21 reference centers**. The detector proposed **23**. All 21 references had a one-to-one match within eight pixels. The model added two extra marks. It counted three of five images exactly. This is a small same-source check. No images from Brian's microscope or marine food samples were available for this training run.

## Results inside the counting frame

| Reserved image | Reference | Predicted | Matched | Count error |
| --- | ---: | ---: | ---: | ---: |
| 216.png | 6 | 7 | 6 | +1 |
| 354.png | 3 | 3 | 3 | 0 |
| 76.png | 3 | 3 | 3 | 0 |
| 352.png | 2 | 2 | 2 | 0 |
| 257.png | 7 | 8 | 7 | +1 |
| **Total** | **21** | **23** | **21** | **+2** |

| Measure | Validation · 5 images | Reserved test · 5 images |
| --- | ---: | ---: |
| Labeled centers | 46 | 21 |
| Predicted centers | 40 | 23 |
| One-to-one matches | 36 | 21 |
| Precision | 90.0% | 91.3% |
| Recall | 78.3% | 100.0% |
| F1 | 83.7% | 95.5% |
| Exact image totals | 1 of 5 | 3 of 5 |
| Mean absolute error, particles/image | 1.6 | 0.4 |
| Mean signed error, particles/image | −1.2 | +0.4 |

The crowded validation field 279.png had 30 labeled centers. The detector proposed 26 and matched 23. Seven missed centers and three extra marks partially canceled in the final count. Check where the marks fall, especially in clusters. The reserved images had only 2–7 reference centers each and came from the same source as the training set. The measured recall does not guarantee complete detection on new data.

## How the starter was built

- The packaged 30-image CIDACC library uses 640 × 640 images and a 10% inset on each edge. The annotated field is [64, 576) on each axis. Published boxes were converted to centers and filtered by that frame. No boundaries or biological classifications were inferred.
- The 20 training photos supplied 61 reference centers. Training used center neighborhoods, nearby distractors and background pixels. One additional candidate used difficult background examples. The five validation photos guided model and setting choices. Historical test photographs were excluded from fitting and selection. Whole images were kept separate. Acquisition-session independence is unknown.
- A 56-feature descriptor captures multiscale color, texture and local contrast. A compact network has 32 tanh hidden units and one logistic output. Adam minimizes binary cross-entropy with weight regularization. Training uses seed 424236. Local maxima of the smoothed score map are filtered by score and distance. Scores are ranking signals, not calibrated probabilities.
- The retained model uses the balanced fit, an 8 px nominal radius, a 0.40 score threshold and 10.8 px minimum spacing. Other radii of 5, 6 and 10 px were explored on validation images. The 8 px run had the lowest validation count error among those runs. No changes to the weights or settings followed the reserved check.
- A match requires a distinct predicted and reference center within 8 px in the original image. Maximum-cardinality matching prevents double credit. Precision uses all predictions as the denominator. Recall uses all labeled centers. Mean absolute error averages the absolute difference in count over images.

## Audit files

**weights.npz** stores the learned arrays. **model.json** records their SHA-256 digest and operating point. **annotations.json** captures the training and validation inputs. **selection.json** contains the threshold, spacing and fit comparison at the retained radius. **validation.json** and **test.json** hold per-image results keyed by pixel identity.

Use the supplied weights to reproduce the frozen result. A fresh fit on a different processor or NumPy build may produce slightly different numerical results. The separate v0.2 random forest used a different task and evaluation rule. Its report belongs to that detector only.

## Source and scope

Pistolas, Evangelos, Eleni Kyratzopoulou, Lamprini Malletzidou, Evangelos Nerantzis, Chairi Kiourt, and Nikolaos Kazakis. *CIDACC: Chlorella vulgaris Image Dataset for Automated Cell Counting*. Version 1, 2024. [Zenodo](https://zenodo.org/records/13219972). [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See the original source metadata in ../SOURCE_AND_LICENSE.json and each example's provenance for author records and label derivation.
