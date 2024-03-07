# Overview
This guide details additional options that can be passed to Patcher. These additional options enable users to customize the generation of patch reports according to their specific requirements. 

## Sorting
The `--sort` option allows users to sort patch reports based upon a specified column. This feature is designed to help users organize their reports more efficiently and improve readability. 

### Usage
To use the `--sort` option, add `-s` or `--sort` followed by the column name you want to sort the report by. Patcher will automatically handle column name conversion to match column titles in the data frame. 

```bash
python3 patcher.py --path /path/to/save --sort "Column Name"
```

Ensure that the column name provided is valid and exists in the report. Invalid column names will result in an error and the script will abort. 

## Omit
The `--omit` option enables users to omit software titles from the report that have had patches released in the last 48 hours. This can be particularly useful for focusing on older, potentially unaddressed vulnerabilities. Additionally, this will allow for a more accurate total patch percentage if submitting reports to security or compliance departments. 

### Usage
To use the `--omit` option, simply add `-o` or `--omit` to your command line. No additional arguments are required for this option. 

```bash
python3 patcher.py --path /path/to/save --omit
```


