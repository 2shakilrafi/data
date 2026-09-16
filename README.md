# Airbnb Listings Dataset

This repository contains one tabular snapshot, [`airbnb-listings.csv`](airbnb-listings.csv), with 37,434 listing records and 18 columns.

## Contents

The columns cover listing and host identifiers, neighborhood, coordinates, room type, price, minimum stay, review activity, host listing counts, annual availability, and license information.

```python
import pandas as pd

listings = pd.read_csv("airbnb-listings.csv")
print(listings.shape)
print(listings.head())
```

## Provenance and reuse

The original source, snapshot date, geography, and data license are not recorded in this repository. Treat the file as an archived working dataset: verify those details and the applicable platform terms before publishing results or redistributing the data. Missing values are present, so validate fields before analysis.
