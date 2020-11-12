Date and time values are often formatted in localized ways. Also boolean values are sometimes formatted with other strings that 'true' and 'false' (e.g. 'Y' and 'N').

In NetCsv, the `CsvFormat` is available to specify either DateTime/DateTimeOffset or Boolean columns. 

For DateTime and DateTimeOffset properties, any .Net format string for date/times can be used. For boolean values, a custom format string in the form of `"true|false"` can be used. 