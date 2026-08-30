# STRESS — Spatio-Temporal Retinex-inspired Envelope with Stochastic Sampling

Project — ENSEEIHT 2EN, IATI S8

Implementation of the **STRESS** algorithm (Spatio-Temporal Retinex-inspired Envelope with Stochastic Sampling) based on the original research paper, with comparison against the implementation built into **GIMP** (*Colors → Tone Mapping → Stress*).

## Algorithm principle

The human visual system does not perceive the color of a pixel in isolation, but in relation to its spatial neighborhood. STRESS models this behavior by recomputing each pixel according to two local envelopes (min/max), estimated through stochastic sampling.

For each pixel p₀, repeat **N** iterations:

1. **Random spray**: draw **M** pixels within a disk of radius **R** around p₀, with selection probability ∝ 1/d (polar coordinates, p₀ always included).
2. **Spray max/min**: `s_max = max(spray)`, `s_min = min(spray)`.
3. **Range and relative value**: `r = s_max - s_min`, `v = 1/2` if `r = 0`, otherwise `v = (p₀ - s_min) / r`.
4. **Average over N iterations** of `r` and `v` → `r̄`, `v̄`.
5. **Envelopes**: `E_min = p₀ - v̄·r̄`, `E_max = p₀ + (1 - v̄)·r̄`.
6. **Stretching**: `p_stress = (p₀ - E_min) / (E_max - E_min)`.

Averaging `v` and `r` (rather than `s_max`/`s_min` directly) implicitly gives a higher `1/r` weight to homogeneous sprays located on the same side of an edge, which makes the algorithm *edge-preserving* (no halo effect).

| Parameter | Role | Typical value |
|-----------|------|----------------|
| `R` | Spray radius (locality) | image diagonal |
| `M` | Number of points per spray (globality) | 3–10 |
| `N` | Number of iterations (noise reduction) | 100 |

## Repository contents

- `STRESS_Projet8.ipynb` — main notebook:
  - reference implementation (pixel by pixel) and vectorized (fast) version of STRESS;
  - display and comparison functions (SSIM, PSNR, histograms);
  - **Application 1**: low-light contrast enhancement (comparison with CLAHE);
  - **Application 2**: HDR rendering (tone mapping);
  - **Application 3**: color-to-grayscale conversion preserving isoluminant edges;
  - analysis of the impact of parameters `R`, `M`, `N`;
  - summary tables of quantitative metrics.
- `stress_article.pdf`, `Kolaas_11_jist.pdf` — reference research papers on STRESS.
- `projet_stress_sujet.pdf` — project assignment statement.
- `STRESS_Presentation_ilyas_abdellah.pptx` / `.pdf` — project presentation slides.
- Images used/produced for tests and demonstrations: `loww.png`, `image.png`, `image_high.png`, `image_HDR.jpg`, `image_HDR_GIMP_Reinhard.jpg`, `image_HDR_GIMP_Stress.jpg`, `image_GIMP.png`, `img_bords.png`, `img_bords_GIMP.png`, `high.jpg`.

## Dependencies

```
numpy
opencv-python
matplotlib
scikit-image
```

## Usage

```bash
pip install numpy opencv-python matplotlib scikit-image
jupyter notebook STRESS_Projet8.ipynb
```

Open the notebook and run the cells in order. Adjust the hard-coded image paths (`LOW_IMAGE_PATH`, `HIGH_IMAGE_PATH`, `HDR_PATH`, etc.) as needed; by default they point to the images in the repository.

## Authors

Ilyas & Abdellah — ENSEEIHT 2EN, IATI S8
