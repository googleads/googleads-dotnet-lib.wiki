# AdWords API: Downloading reports

> **Note**: If you were using an earlier version of ReportUtilities, see [this guide](/googleads/googleads-dotnet-lib/wiki/Migrating-to-the-new-version-of-ReportUtilities) for migration details.

You can download AdWords API report using the [ReportUtilities](googleads/googleads-dotnet-lib/blob/master/src/AdWords/Util/Reports/ReportUtilities.cs) class. The typical usage is shown below:

## Downloading report to memory

```C#
ReportUtilities utilities = new ReportUtilities(user,
    "v201502", definition);
using (ReportResponse reportResponse = utilities.GetResponse()) {
  reportResponse.Download();
  string reportText = reportResponse.Text;
}
```

If you were downloading in gzip format, this would look like:

```C#
byte[] reportBytes = reportResponse.Contents;
string deflatedReportText = Encoding.UTF8.GetString(
    MediaUtilities.DeflateGZipData(reportResponse.Contents));
```
## Downloading report to disk

```C#
ReportUtilities utilities = new ReportUtilities(user,
    "v201502", definition);
using (ReportResponse reportResponse = utilities.GetResponse()) {
  reportResponse.Save(filePath);
}
```

## Streaming a report

```C#
ReportUtilities utilities = new ReportUtilities(user,
    "v201502", definition);
using (ReportResponse response = utilities.GetResponse()) {
  using (StreamReader reader = new StreamReader(response.Stream)) {
    // Process your report here.
  }
}
```

## Downloading report asynchronously
```C#
ReportUtilities utilities = new ReportUtilities(user,
    "v201502", definition);
ReportResponse reportResponse = utilities.GetResponse();
reportResponse.OnSuccess += delegate() {
  // Process the file.
};
reportResponse.SaveAsync(filePath);
```