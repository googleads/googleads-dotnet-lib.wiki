# AdWords API: Downloading reports

You can download AdWords API report using the [ReportUtilities](//github.com/googleads/googleads-dotnet-lib/blob/master/src/AdWords/Util/Reports/New/ReportUtilities.cs) class. The typical usage is shown below:

## Downloading report to memory

```C#
ReportUtilities utilities = new ReportUtilities(user,
    "v201506", definition);
using (ReportResponse reportResponse = utilities.GetResponse()) {
  byte[] reportBytes = reportResponse.Download();
  string reportText = Encoding.UTF8.GetString(reportBytes);
}
```

If you were downloading in gzip format, this would look like:

```C#
ReportUtilities utilities = new ReportUtilities(user,
    "v201506", definition);
using (ReportResponse reportResponse = utilities.GetResponse()) {
  byte[] reportBytes = reportResponse.Download();
  string deflatedReportText = Encoding.UTF8.GetString(
      MediaUtilities.DeflateGZipData(reportResponse.Contents));
}
```
## Downloading report to disk

```C#
ReportUtilities utilities = new ReportUtilities(user,
    "v201506", definition);
using (ReportResponse reportResponse = utilities.GetResponse()) {
  reportResponse.Save(filePath);
}
```

## Streaming a report

```C#
ReportUtilities utilities = new ReportUtilities(user,
    "v201506", definition);
using (ReportResponse response = utilities.GetResponse()) {
  using (StreamReader reader = new StreamReader(response.Stream)) {
    // Process your report here.
  }
}
```

## Downloading report asynchronously
```C#
ReportUtilities utilities = new ReportUtilities(user,
    "v201506", definition);
ReportResponse reportResponse = utilities.GetResponse();
reportResponse.OnSuccess += delegate() {
  // Process the file.
};
reportResponse.SaveAsync(filePath);
```