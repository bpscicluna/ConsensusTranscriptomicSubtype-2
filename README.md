# ConsensusTranscriptomicSubtype-2
Description: Classifies new samples into consensus transcriptomic subtypes (CTS) of sepsis using reference gene expression data, batch correction, and random forest modelling. Supports a fourth non-CTS class representing a health or "null" subtype for broader triage-oriented applications.

# ctsSubtypeR

`ctsSubtypeR` provides tools to classify new patients into cononsensus molecular subtypes
using reference blood transcriptomic data, batch correction, and random forest
modelling.

The package supports four CTS classes:

- `CTS1`
- `CTS2`
- `CTS3`
- `CTS4` = health/null subtype

This allows the framework to be extended beyond established patient cohorts,
with potential applications in emergency and primary care settings. 

NB: Include healthy control samples along with sepsis patient samples

## Installation

```r
# install.packages("remotes")
remotes::install_github("bpscicluna/ctsSubtypeR")
