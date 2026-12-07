# Research corrections and clarification — December 7, 2026

This document corrects the README's figures and their interpretation for the historical Paper IV repository. The manuscript, images, per-image compression profiles and published JSON measurement values are unchanged. The archived May 2026 version remains available in Git history and through its original archival record.

All figures below were recomputed from the published JSONs at commit `054dc3f`, using `file_size_bytes × 8 / pixels`. They agree with the rounded `bpp` field to the precision shown.

## 1. Key Results figures

The original README reported a mean BPP reduction of 54.5%, a range of 29.1–86.6%, a perturbed mean of 1.366 BPP and a perturbed quality spread of 0.002 BPP. The published records give the following:

- **Best of three directions per photograph.** The mean paired reduction is 54.13%, with a range of 28.69–86.34%. This figure selects the lowest-BPP direction for each image.
- **All 72 directional Q90 observations.** The mean paired reduction is 45.95%.
- **Perturbed mean BPP.** The mean is 1.375 across all 72 observations and 1.155 for the best of three. The value 1.366 could not be reproduced from any data folder.
- **Quality sensitivity.** The original single figure is replaced by two defined statistics. The signed mean of (Q90 − Q60) is 0.003064 BPP; positive and negative differences can cancel within it. The mean full range (maximum − minimum across Q60, Q75 and Q90) is 0.016678 BPP. For the originals, both statistics are 1.586 BPP.

Reductions compare each output with the original PNG uploaded through the same pipeline (`OG_PNG_FB2`), per photograph. Perturbed outputs were returned at 2048 × 1366 and originals at 768 × 512. The comparison is therefore per pixel across different resolutions. The original statement that the reduction was "independent of input resolution differences" has been removed.

## 2. ABC comparison condition

The original README stated that a control condition without covariance perturbation "did not produce comparable BPP reduction," and that resolution change and format conversion alone did not reproduce the response. The records do not support either statement. The ABC outputs (24 images, 2048 × 1366) have a mean BPP of 1.287095. Their mean paired reduction against the same original uploads is 48.93%, with a range of 41.68–61.86%. Only 26 of the 72 directional Q90 outputs had lower BPP than their ABC counterpart.

ABC's exact preparation and provenance remain unresolved. Its mean geometric displacement (0.13°) is small compared with the directional set, but it should not be equated with a fully matched untreated control. In current text it is called the "ABC comparison condition." Section 10 of `docs/methodology.md` still calls ABC a "control condition" and states that it isolates the perturbation's effect. That section is retained as historical and should be read alongside this correction.

## 3. Equal nominal export quality

Each perturbed version was compared with the original exported at the same nominal JPEG quality and then passed through the same pipeline:

| Export quality | Perturbed lower than original | Mean paired BPP change | Ratio of population means |
|---|---|---|---|
| Q60 | 13 of 72 | +14.74% | +12.21% |
| Q75 | 59 of 72 | −12.87% | −14.89% |
| Q90 | 72 of 72 | −50.19% | −51.04% |

The mean paired change averages the 72 per-observation ratios. The ratio of population means compares the means of the two conditions. At Q60, the perturbed outputs averaged 14.74% higher BPP per pair, or 12.21% by ratio of means. The original README's statement that Q60 perturbed outputs were lower than Q90 originals is correct, in all 72 versions. However, it compares different nominal quality settings. Equal nominal quality does not imply equal perceptual fidelity, and no fidelity measurement was made.

## 4. Seven-round recompression

The README reported that the geometric displacement retained 84–97% of its initial value after seven rounds of JPEG recompression. This experiment is preserved as a historical result. The generation-by-generation records are not included in this repository and are not available for independent verification. The experiment is distinct from the FB2 measurements here, which are single outputs downloaded from Facebook's pipeline, not repeated recompression.

## 5. File name

`data/Q75_OG_PNG_FB2/KODIM021_OG_PNG_Q75_FB2.json` was renamed `KODIM21_OG_PNG_Q75_FB2.json` to match the other 23 files in that folder. The file's contents are byte-identical, including its historical `source_file` value of `KODIM021_OG_PNG_Q75_FB2.jpg`.

## 6. Scope

These corrections do not establish incremental encoding efficiency attributable to the perturbation, comparable visual quality, or a causal mechanism. Settling those questions would need matched-dimension untreated controls, documented preparation for each comparison condition, and matched-fidelity or matched-bitrate measurements. Unfavorable and null results should be reported alongside favorable ones.
