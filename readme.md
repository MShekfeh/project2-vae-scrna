\# Project 2: Gene Expression Dimensionality — VAE vs PCA vs scVI



\## Biological Question

What low-dimensional structure exists in single-cell gene expression, 

and can a Variational Autoencoder recover biologically meaningful 

cell type organization without supervision?



\## Dataset

PBMC 3k (10x Genomics) — 2,638 peripheral blood mononuclear cells, 

2,000 highly variable genes selected after standard Scanpy preprocessing.



\## What I Built

\- Variational Autoencoder (PyTorch, from scratch) with 20-dimensional latent space

\- Comparison to PCA (20 components) and scVI embeddings

\- UMAP visualization of all three latent spaces colored by cell type



\## Key Result

The VAE latent space captures known PBMC cell type structure without supervision.

Latent dimension 1 separates NK cells from CD14 monocytes (NKG7: r=0.41, 

LYZ: r=-0.44), reflecting the cytotoxic vs innate immune axis. B cell identity 

is distributed across dimensions 0 and 15 (CD79A, MS4A1, CD79B), and CD8 T cell 

cytotoxicity loads onto dimension 3 (GZMB: r=0.31). 7/10 canonical PBMC markers 

show |Spearman r| > 0.25 with at least one latent dimension.



\## UMAP Comparison

!\[UMAP comparison](figures/umap\_comparison.png)



\## Loss Curves

!\[VAE loss curves](figures/vae\_loss\_curves.png)



\## Methods

\- Normalization: total count normalization + log1p (Scanpy)

\- VAE: encoder (512→256→20), decoder (20→256→512→genes), ELBO loss

\- KL divergence plateaued at \~40 nats across 20 latent dimensions

\- scVI: negative binomial likelihood, library size normalization built-in



\## How to Run

```bash

conda activate genomics-ml

pip install -r requirements.txt

jupyter notebook vae.ipynb

```



\## Files

\- `vae.py` — VAE model class (Encoder, Decoder, reparameterization, ELBO loss)

\- `vae.ipynb` — full analysis notebook

\- `figures/` — saved plots

\- `requirements.txt` — dependencies

