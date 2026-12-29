# Groundwater Chemistry Dataset Validator

A groundwater chemistry CSV template and documentation for a validator utility from the uploaded groundwater-validator archive. This is an add-on to the existing Water repository, not a replacement for its existing dataset or research materials.

## Current files in this repository

- `groundwater_dataset_template.csv` — field and laboratory chemistry data template, with units row.

## Source archive status

The uploaded ZIP also contains `validate_groundwater.py`, a standard-library-only validator. That Python source has not yet been committed in this repository, so the utility cannot currently be run from this checkout. The validator's intended checks cover required fields, ionic relationships, charge-balance error, derived hydrochemical indices, regional value ranges and dataset-level relationships. Consult the source script for exact implemented rules once it is transferred.

## Data quality

Review missing values, units, allowable ranges, duplicate records and parameter naming before analysis. Chemical concentrations must be interpreted with measurement units and sampling context. A successful schema/range check does not establish laboratory accuracy or regulatory compliance.

## Provenance

This utility archive does not include or claim to reproduce the full Water research dataset.
