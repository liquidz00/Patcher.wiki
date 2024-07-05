# Overview
This guide details additional options that can be passed to Patcher. These additional options enable users to customize the generation of patch reports according to their specific requirements. 

## Sorting
The `--sort` option allows users to sort patch reports based upon a specified column. This feature is designed to help users organize their reports more efficiently and improve readability. 

### Usage
To use the `--sort` option, add `-s` or `--sort` followed by the column name you want to sort the report by. Patcher will automatically handle column name conversion to match column titles in the data frame. 

```bash
patcherctl --path '/path/to/save' --sort "Column Name"
```

Ensure that the column name provided is valid and exists in the report. Invalid column names will result in an error and the script will abort. 

## Omit
The `--omit` option enables users to omit software titles from the report that have had patches released in the last 48 hours. This can be particularly useful for focusing on older, potentially unaddressed vulnerabilities. Additionally, this will allow for a more accurate total patch percentage if submitting reports to security or compliance departments. 

### Usage
To use the `--omit` option, simply add `-o` or `--omit` to your command line. No additional arguments are required for this option. 

```bash
patcherctl --path '/path/to/save' --omit
```

## Date Format
The `--date-format` option allows users to specify the format of the date used in the header of the PDF report. This feature enables users to tailor the date presentation to their preferences or requirements, enhancing the report's readability and context understanding. 

### Usage
To use the `--date-format` option, add `-d` or `--date-format` followed by one of the predefined format names. Patcher provides several date format options to accommodate various user needs. 

```bash
patcherctl --path '/path/to/save' --date-format "Month-Year"
```

Available format options include: 
- **Month-Year**: Displays the date as the full month name followed by the year (e.g., January 2024)
- **Month-Day-Year** (default): Displays the date with the full month name, day and year (e.g., January 31 2024)
- **Year-Month-Day**: Displays the date with the year followed by the full month name and day (e.g., 2024 April 21)
- **Day-Month-Year**: Displays the date with the day followed by the full month name and year (16 April 2024)
- **Full**: Displays the full weekday name, followed by the full month name, day and year (Thursday September 26 2013)

Ensure to select a format name exactly as listed to avoid errors. Invalid format names will result in an error, and the script will abort. These options allow for a flexible and clear presentation of dates across the generated reports, accommodating different international formats and user preferences.

## iOS
The `--ios` or `-m` flags will append the amount of enrolled mobile devices on the latest version of iOS to the end of the data set. This option utilizes [SOFA](https://sofa.macadmins.io), which reports on iOS versions 16 & 17. This means mobile devices on versions lower than iOS 16 will not be included in the report. 

### Usage
Similar to the `--omit` option, the `--ios` option is a flag. To include iOS data information in your report, simply pass the `--ios` or `-m` arguments to Patcher. 

```bash
patcherctl --path '/path/to/save' --ios
```

## Debug
Passing `--debug` or `-x` to Patcher will output debug logs to `stdout` instead of showing the default animation message. This is meant to assist in troubleshooting issues by providing insight into what is going on 'behind the scenes'. 

### Usage & Sample output
```
user@computer$: patcherctl --path '/path/to/save' --debug
DEBUG: Checking bearer token validity
DEBUG: Bearer token passed validity checks.
DEBUG: Verifying token lifetime is greater than 5 minutes
DEBUG: Token lifetime verified successfully.
DEBUG: Beginning Patcher process...
DEBUG: Validating path provided is not a file...
DEBUG: Output path '/path/to/save' is valid.
DEBUG: Attempting to create directories if they do not already exist...
DEBUG: Reports directory created at '/path/to/save'.
DEBUG: Attempting to retrieve policy IDs.
DEBUG: Retrieved policy IDs for X policies.
DEBUG: Attempting to retrieve patch summaries.
DEBUG: Received policy summaries for X policies.
DEBUG: Generating excel file...
DEBUG: Excel file generated successfully at '/path/to/save/Patch-Reports/patch-report-07-05-24.xlsx'.
DEBUG: Patcher finished as expected. Additional logs can be found at '~/Library/Application Support/Patcher/logs'.
DEBUG: 41 patch reports saved successfully to /path/to/save/Patch-Reports.
```

## Concurrency
> [!WARNING]
> Use caution when using this option. Higher concurrency settings can cause your Jamf server to become overloaded and fail to perform other basic functions. For more information reference [Jamf Developer documentation](https://developer.jamf.com/developer-guide/docs/jamf-pro-api-scalability-best-practices#rate-limiting) on rate limiting.

The `--concurrency` option sets the _maximum_ number of concurrent API requests. By default, this is set to 5. Passing in a different integer to this option will modify this setting. 

### Usage
```bash
patcherctl --path '/path/to/save' --concurrency 10
```
