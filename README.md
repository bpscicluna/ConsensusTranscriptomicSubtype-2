# ctsSubtypeR

`ctsSubtypeR` classifies new samples into consensus transcriptomic subtypes (CTS)
using reference gene expression data, ComBat batch correction, and random forest
modelling.

The package supports four CTS classes:

- `CTS1`
- `CTS2`
- `CTS3`
- `CTS4` = health/null subtype

This allows the framework to be extended beyond established patient cohorts,
with potential applications in emergency and primary care settings.

## Installation

### From a local source archive

```r
install.packages("ctsSubtypeR_0.1.0.tar.gz", repos = NULL, type = "source")
```

### From GitHub

```r
# install.packages("remotes")
remotes::install_github("bpscicluna/ctsSubtypeR")
```

## Main function

```r
run_subtype_classifier(
  exp_core_g,
  core_samples,
  new_data,
  gene_list = NULL,
  make_heatmap = TRUE,
  ntrees = 500
)
```

## Required inputs

### `exp_core_g`
Numeric expression matrix of reference/core samples with:

- genes in rows
- samples in columns
- row names = gene IDs
- column names = sample IDs

### `core_samples`
Data frame containing annotations for the reference/core samples with:

- row names matching `colnames(exp_core_g)`
- a column named `CTS`
- valid CTS labels: `1`, `2`, `3`, `4`

### `new_data`
Numeric expression matrix or data frame of new samples with:

- genes in rows
- samples in columns
- row names = gene IDs
- column names = sample IDs

If `new_data` is a data frame, it may include a column named `gene` containing
gene IDs.

## Example

```r
library(ctsSubtypeR)

res <- run_subtype_classifier(
  exp_core_g = exp_core_g,
  core_samples = core_samples,
  new_data = new_data,
  make_heatmap = TRUE,
  ntrees = 500
)

res$predictions
res$gene_overlap
```

## Output

The function returns a list containing:

- `predictions`: predicted CTS class for each new sample
- `expression_corrected`: batch-corrected reference and new-data matrices
- `silhouette`: silhouette object for the predicted new-sample clustering
- `rf_model`: trained random forest model
- `genes_used`: genes retained for modelling
- `gene_overlap`: number of overlapping genes used

## Notes

- `CTS4` is implemented as a health/null subtype.
- At least 10 overlapping genes between reference and new data are required.
- Heatmap generation is optional and controlled via `make_heatmap`.
