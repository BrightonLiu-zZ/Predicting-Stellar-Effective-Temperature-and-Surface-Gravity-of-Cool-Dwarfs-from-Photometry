# Predicting Stellar Teff and logg of Cool Dwarfs from Photometry

ASTR154 research project. Predicts effective temperature (Teff) and surface gravity (logg) of F/G/K/M cool dwarf stars using 171 photometric color indices derived from multi-survey cross-matching (LAMOST × Gaia DR3 × LAMOST VAC).

## Notebooks

| Notebook | Role |
|---|---|
| `LAMOST_cross_Gaia.ipynb` | Cross match LAMOST photometry with Gaia DR3 and the LAMOST VAC; outputs one crossmatched CSV per spectral type group |
| `outlier_filtering_K.ipynb` | Sigma-clip outlier removal per spectral type group (per-color, per Teff bin), only K's shows up for cleanliness |
| `consolidated_color_teff_analysis.ipynb` | Compute 171 pairwise color indices across all groups, with color–Teff visualizations for sanity check |
| `stellar_teff_ann_cpu_171_features.ipynb` | ANN trained on 171 color indices, which is the best-performing model (variants: `_pca`, `_narrow`, `_with_aug`) |
