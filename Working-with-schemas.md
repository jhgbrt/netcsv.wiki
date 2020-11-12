NetCsv has a facility to define a schema for your csv file in code: the `CsvSchema`, which contains a collection of `CsvColumn` instances.

The most flexible way to build such a schema is using the `CsvSchemaBuilder` class. Suppose again we have a csv file with data that looks like this:

```
FirstName,LastName,BirthDate
John,Peterson,1980-05-13
```

The schema for this data file can be built as follows:

```csharp
var schema = new CsvSchemaBuilder(CultureInfo.InvariantCulture)
    .AddString(nameof(Person.FirstName))
    .AddString(nameof(Person.LastName), allowNull: true)
    .AddDateTime(nameof(Person.BirthDate), "yyyy-MM-dd")
    .Schema;
```

For each `AddX` method, you can specify whether the column should allow null values. As you can see, the `AddDateTime` method also has a parameter to specify the format in which the column is serialized. 

However, a far easier way to build a schema is to use the `CsvSchemaBuilder.From<T>` method, which will automatically generate the schema via reflection.