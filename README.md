# ARCfootball

A small Python utility for collecting football match, table, and transfer data.

> This is an early learning project kept for historical reference. External page structure may have changed since it was written in 2021.

## Features

- Match schedules and scores
- League table data
- Transfer information and related links

## Usage

The implementation is contained in `main.py`. Import the function that matches the required data:

```python
from main import (
    getting_info_matches,
    getting_info_results,
    getting_info_transfers,
)

matches = getting_info_matches("bundesliga")
table = getting_info_results("bundesliga")
transfers = getting_info_transfers("bundesliga")
```

Each function returns a list of dictionaries. Review `main.py` for the supported league identifiers and returned fields.

## Status

Legacy / educational project. It is not actively maintained and has no stability guarantee.
