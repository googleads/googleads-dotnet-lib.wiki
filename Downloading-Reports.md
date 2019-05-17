# AdWords API: Downloading reports

You can download AdWords API report using the [ReportUtilities](/googleads/googleads-dotnet-lib/blob/master/src/AdWords/Util/Reports/New/ReportUtilities.cs) class. The typical usage is shown below:

## Downloading report to memory

```C#
ReportUtilities utilities = new ReportUtilities(user,
    "v201809", definition);
using (ReportResponse reportResponse = utilities.GetResponse()) {
  byte[] reportBytes = reportResponse.Download();
  string reportText = Encoding.UTF8.GetString(reportBytes);
}
```

If you were downloading in gzip format, this would look like:

```C#
ReportUtilities utilities = new ReportUtilities(user,
    "v201809", definition);
using (ReportResponse reportResponse = utilities.GetResponse()) {
  byte[] reportBytes = reportResponse.Download();
  string deflatedReportText = Encoding.UTF8.GetString(
      MediaUtilities.DeflateGZipData(reportResponse.Contents));
}
```
## Downloading report to disk

```C#
ReportUtilities utilities = new ReportUtilities(user,
    "v201809", definition);
using (ReportResponse reportResponse = utilities.GetResponse()) {
  reportResponse.Save(filePath);
}
```

## Streaming a report

```C#
ReportUtilities utilities = new ReportUtilities(user,
    "v201809", definition);
using (ReportResponse response = utilities.GetResponse()) {
  using (StreamReader reader = new StreamReader(response.Stream)) {
    // Process your report here.
  }
}
```

## Downloading report asynchronously
```C#
ReportUtilities utilities = new ReportUtilities(user,
    "v201809", definition);
ReportResponse reportResponse = utilities.GetResponse();
reportResponse.OnSuccess += delegate() {
  // Process the file.
};
reportResponse.SaveAsync(filePath);
```

# Google Ad Manager API: Downloading reports

You can download Google Ad Manager API report using the [ReportUtilities](/googleads/googleads-dotnet-lib/blob/master/src/AdManager/Util/) class. The typical usage is shown below:

## Run the report and set the download options
```C#
reportJob = reportService.runReportJob(reportJob);

ReportUtilities reportUtilities = new ReportUtilities(reportService, reportJob.id);
// Set download options.
ReportDownloadOptions options = new ReportDownloadOptions();
options.exportFormat = ExportFormat.CSV_DUMP;
options.useGzipCompression = true;
reportUtilities.reportDownloadOptions = options;
```

## Downloading report to disk

```C#
using (ReportResponse reportResponse = reportUtilities.GetResponse()) {
  reportResponse.Save(filePath);
}
```

## Streaming a report

```C#
using (ReportResponse response = reportUtilities.GetResponse()) {
  using (StreamReader reader = new StreamReader(response.Stream)) {
    // Process your report here.
  }
}
```

## Downloading report asynchronously

```C#
ReportResponse reportResponse = reportUtilities.GetResponse();
reportResponse.OnSuccess += delegate() {
  // Process the file.
};
reportResponse.SaveAsync(filePath);
```

# Working With Reports as Strongly-Typed Objects

For each row of a report, you can obtain strongly-typed objects as an XML stream using the [AwReport](/googleads/googleads-dotnet-lib/blob/master/src/AdWords/Util/Reports/Parser/AwReport.cs) and [AwXmlTextReader](/googleads/googleads-dotnet-lib/blob/master/src/AdWords/Util/Reports/Parser/AwXmlTextReader.cs) classes. 

**Note**: You need to set the `UseRawEnumValues` header when using this option. See [an example](/googleads/googleads-dotnet-lib/blob/master/examples/AdWords/CSharp/v201809/Reporting/StreamReportToPredefinedReportRowType.cs#L73).

## Using Your Own Schema Classes

You can create classes to define custom report schemas. The properties in the class determine the columns selected from your report data

### Define Schema

Each row of the report’s data will be held in an instance of a class you define. For example, the following is a class that holds three columns from your report data:

```C#
using Google.Api.Ads.AdWords.Util.Reports;
 
public class CriteriaReportRow {
 
  [ReportColumn("keywordID")]
  public long KeywordID { get; set; }
 
  [ReportColumn("impressions")]
  public long Impressions { get; set; }
 
  [ReportColumn("network")]
  public string NetworkType { get; set; }
 
  override public string ToString() {
    return "Id: " + KeywordID + " Impressions: "
      + Impressions + " NetworkType: " + NetworkType;
  }
}
```

Properties with public get and set are required to be annotated with `ReportColumn`. The parser uses this to match properties in your class  with columns specified in the XML report data. The string provided to the `ReportColumn` constructor is the name of the column in the XML. If no name is provided, then the name of the property is used.


### Download Report Data
Report data must be downloaded as XML and available as a [Stream](https://msdn.microsoft.com/en-us/library/system.io.stream(v=vs.110).aspx). You can use [FileStreams](https://msdn.microsoft.com/en-us/library/system.io.filestream(v=vs.110).aspx) created from XML report data files on disk, or you can download report data directly as a stream.


### Create AwReport
With an XML stream of the report data and a report row type, you can [create an AwReport instance](/googleads/googleads-dotnet-lib/blob/master/examples/AdWords/CSharp/v201702/Reporting/StreamCriteriaReportToPoco.cs).
 
```C#
var report = new AwReport<CriteriaReportRow>(new AwXmlTextReader(myStream), "ExampleReport");
```

### Use the AwReport
The `AwReport` type implements the [IEnumerator](https://msdn.microsoft.com/en-us/library/78dfe2yb(v=vs.110).aspx) interface, but does not support the [Reset()](https://msdn.microsoft.com/en-us/library/system.collections.ienumerator.reset(v=vs.110).aspx) function. You can iterate through the report one row at a time, which allows you to consume report rows as they become available in a long stream using the `IEnumerator` functions. 
 
```C#
while (report.MoveNext()) {
  Console.WriteLine(report.Current);
}
```
 
You can also obtain an [IEnumerable](https://msdn.microsoft.com/en-us/library/9eekhta0(v=vs.110).aspx) of all rows using the `GetRows()` function or the `Rows` property. Note that the `AwReport` will be iterated to the end and cannot be reset if `GetRows()` or `Rows` is used, but `GetRows()` and `Rows` can be called repeatedly. 
 
```C#
foreach (var record in report.Rows) {
  Console.WriteLine(record);
}
```


## Using Predefined Report Row Classes 
 
You can also use [pre-defined report row types](/googleads/googleads-dotnet-lib/blob/master/src/AdWords/Util/Reports/v201809/PredefinedReportTypes.cs) available for all Google Ads reports. If there are columns in the report row type that do not appear in your actual report data, those properties of the report row objects will hold the default values of their types.
 
For example, you can use the provided `KeywordsPerformanceReportRow` class to hold report data from the [Keywords Performance Report](https://developers.google.com/adwords/api/docs/appendix/reports/keywords-performance-report):
 
```C#
var report = new AwReport<KeywordsPerformanceReportReportRow>(
    new AwXmlTextReader(myStream), "ExampleReport");
```

# Code examples

You can find more reporting code examples below:
*   [AdWords API](/googleads/googleads-dotnet-lib/tree/master/examples/AdWords/CSharp/v201809/Reporting)
*   [AdManager API](/googleads/googleads-dotnet-lib/tree/master/examples/AdManager/CSharp/v201905/ReportService)