<p align="center">
  <img src="https://img.shields.io/badge/status-active-success.svg" />
  <img src="https://img.shields.io/badge/license-MIT-blue.svg" />
  <img src="https://img.shields.io/badge/python-3.10+-yellow.svg" />
  <img src="https://img.shields.io/badge/platform-linux%20%7C%20macos%20%7C%20windows-lightgrey.svg" />
  <img src="https://img.shields.io/badge/imei-analysis-critical.svg" />
</p>

# VaultTrace IMEI

VaultTrace IMEI is a focused utility for analyzing IMEI identifiers and correlating TAC values with device intelligence. The tool is built for OSINT practitioners, forensic analysts, telecom researchers, and fraud investigators who need reproducible IMEI interpretation. The command-line decoder uses the bundled TAC data and runs locally.

## Overview

An IMEI contains a TAC block that identifies the device family. VaultTrace IMEI extracts the TAC, validates the IMEI structure, and maps the TAC to manufacturer, model, region, device type, and release year using a local dataset. The tool also performs anomaly checks to highlight irregular or suspicious identifiers. The project is designed for environments where offline operation, reproducibility, and data integrity matter.

## Features

- Full IMEI parsing and Luhn checksum validation
- TAC extraction and correlation with a local dataset
- Manufacturer, model, region, device type, and release year identification
- Confidence scoring for TAC matches
- Optional carrier inference when available
- Structured JSON output for automation and ingestion
- Local command-line decoding using the bundled TAC dataset
- Separate TAC lookup module with optional online lookup and cache updates
- Basic anomaly detection with severity levels
- CLI interface for single or multiple identifiers

## Installation

Clone the repository and install in editable mode:

```bash
git clone https://github.com/theosintvault/vaulttrace-imei.git
cd vaulttrace-imei
pip install -e .
