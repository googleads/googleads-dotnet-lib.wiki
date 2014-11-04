# AdWords API : Migrating from the legacy ReportUtilities

We have rewritten the [ReportUtilities](googleads/googleads-dotnet-lib/blob/master/src/AdWords/Util/Reports/ReportUtilities.cs) class in v18.4.0 of the client library. The existing `ReportUtilities` class is still available under `Google.Api.Ads.AdWords.Util.Reports.Legacy` namespace. To migrate to the new `ReportUtilities` class, you need to make the following changes:

## Downloading report to memory

### Old code
```C#
ReportUtilities utilities = new ReportUtilities(user);
utilities.ReportVersion = "v201406";
ClientReport report = utilities.GetClientReport(definition);
string reportText = report.Text;
```
If you were downloading in gzip format, this would look like:

```C#
byte[] reportBytes = report.Contents;
string deflatedReportText = Encoding.UTF8.GetString(
    MediaUtilities.DeflateGZipData(report.Contents));
```

### New code

```C#
ReportUtilities utilities = new ReportUtilities(user,
  "v201409", definition);
byte[] reportBytes = utilities.GetResponse().Download();
string reportText = Encoding.UTF8.GetString(reportBytes);
```

If you were downloading in gzip format, this would look like:

```C#
byte[] reportBytes = utilities.GetResponse().Download();
string deflatedReportText = Encoding.UTF8.GetString(
    MediaUtilities.DeflateGZipData(reportBytes));
```

## Downloading report to disk

### Old code

```C#
ReportUtilities utilities = new ReportUtilities(user);
utilities.ReportVersion = "v201406";
utilities.DownloadClientReport(definition, filePath);
```

### New code
```C#
ReportUtilities utilities = new ReportUtilities(user,
  "v201409", definition);
utilities.GetResponse().Save(filePath);
```

## Handling exceptions

### Old code

```C#
try {
  // Download the report.
} catch(Exception e) {
  var adWordsException = e as ReportsException;
  // Handle errors here.
}
```

### New code

```C#
try {
  // Download the report.
} catch(Exception e) {
  var adWordsException = e as AdWordsReportsException;
  // Handle errors here.
}
```
