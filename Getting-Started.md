# Installation

The nuget package is called [Net.Code.Csv](https://www.nuget.org/packages/Net.Code.Csv). After installing this package, you can start reading and writing Csv data.

The two entry points to this library are the `ReadCsv` and `WriteCsv` static classes. 

For the examples, we're assuming a file called "sample.csv" that contains this data

```
FirstName,LastName,BirthDate
John,Peterson,1980-05-14
```

# Reading a CSV file

## Using a DataReader approach

To read this CSV file, `IDataReader`-style, use the `ReadCsv.FromFile` method as follows:

```csharp
using System;
using Net.Code.Csv;
var reader = ReadCsv.FromFile("sample.csv", hasHeaders: true);
while (reader.Read())
{
    string firstName = reader.GetString("FirstName");
    string lastName = reader.GetString("LastName");
    DateTime birthDate = reader.GetDateTime("BirthDate");
}   
``` 
This approach will read the data as string fields, and convert them on demand to the requested data types. 

## Schema and Strong typing

NetCsv also has a facility to define a schema, and read data in a strongly typed way. For this, you pass the schema to the `ReadCsv.FromFile` method, and use the `AsEnumerable<T>()` extension method on `IDataReader` to convert csv records to actual classes or records:

```csharp
using System;
using Net.Code.Csv;

record Person(string FirstName, string LastName, [CsvFormat("yyyy-MM-dd")]DateTime BirthDate);

var schema = new SchemaBuilder().From<Person>().Schema;
var people = ReadCsv.FromFile("sample.csv", hasHeaders: true, schema: schema).AsEnumerable<Person>();
foreach (var person in people)
{
    string firstName = person.FirstName;
    string lastName = person.LastName;
    DateTime birthDate = person.BirthDate;
}   
``` 

Here, the schema is defined by a `record Person` with 3 properties (regular `classes` are also supported). Note that the `CsvFormat` attribute can be used to describe the serialization format of DateTime attributes. The schema is passed to the `ReadCsv.FromFile` method, and the `AsEnumerable` extension method will map the CSV records to actual `Person` records.

# Writing a CSV file

Writing data as CSV is very similar. For example, to write the data above back to a CSV file:

```csharp
using System;
using Net.Code.Csv;

record Person(string FirstName, string LastName, [CsvFormat("yyyy-MM-dd")]DateTime BirthDate);

var people = new [] { new Person("John", "Peterson", new DateTime(1980, 5, 14)) };

WriteCsv.ToFile("out.csv", people);

```