# VaultTrace IMEI

VaultTrace IMEI parses an IMEI, checks its structure and Luhn checksum, extracts the TAC, and looks up the TAC in the bundled dataset. The local decoder does not need an internet connection.

The result can include the manufacturer, model, device type, region, release year, match confidence, and anomaly flags when those fields are present in the data.

## What it does

- Parses and validates IMEI values.
- Extracts the TAC.
- Looks up TAC records in the bundled dataset.
- Returns device details when the dataset has a match.
- Runs the available anomaly checks.
- Exports structured JSON.
- Includes a separate lookup module for optional online TAC lookups and cache updates.

Carrier information is returned only when the available data supports it. A TAC match identifies a device model or family, not the person using the device.

## Install

```sh
git clone https://github.com/theosintvault/vaulttrace-imei.git
cd vaulttrace-imei
python -m pip install -e .
```

## Use

Run the CLI help command to see the installed commands and arguments:

```sh
vaulttrace-imei --help
```

The bundled TAC dataset is used by the local decoder. The separate online lookup module makes network requests when you use it. Check its options before running it.

## Data

The bundled TAC data is stored in the repository. Check the dataset source and update information before relying on a match in a case report.

## Tests

Run the test suite from the repository root:

```sh
pytest
```
