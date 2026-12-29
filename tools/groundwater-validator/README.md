# Groundwater Chemistry Dataset Validator

This utility validates a groundwater chemistry CSV against a documented set of expected fields and value constraints. It is being added as a separate utility within the existing Water repository; it is not a replacement for the repository's existing dataset or research materials.

## Files

- `validate_groundwater.py` — validation script.
- `groundwater_dataset_template.csv` — starter CSV template.

## Usage

```bash
python validate_groundwater.py --help
```

Check the script's command-line help for supported input/output options before running it. Keep an untouched copy of the source dataset and validate a working copy.

## Data quality

Review missing values, units, allowable ranges, duplicate records and parameter naming before analysis. Chemical concentrations must be interpreted with their measurement units and sampling context. A successful schema/range check does not establish laboratory accuracy or regulatory compliance.

## Provenance

This tool is supplied as a groundwater-data validation utility. It does not include or claim to reproduce the full Water research dataset.
