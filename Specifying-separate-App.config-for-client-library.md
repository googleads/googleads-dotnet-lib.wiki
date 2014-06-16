# Introduction

By default, the Ads API .NET library gets its configuration from the application's `App.config / Web.config`. However, if you don't want to get your `App.config` cluttered, you could move the library-specific configuration into its own configuration file using the [configSource](http://msdn.microsoft.com/en-us/library/system.configuration.sectioninformation.configsource.aspx) property. 

# Step 1: Specify a configSource in your App.config

Modify your `App.config` to look like this:

<pre>
&lt;?xml version="1.0" encoding="utf-8" ?&gt;
&lt;configuration&gt;
  &lt;configSections&gt;
    &lt;section name="DfpApi" 
         type="System.Configuration.DictionarySectionHandler"/&gt;
  &lt;/configSections&gt;
  <b>&lt;AdWordsApi configSource="AdWordsApi.config"/&gt;</b>
…
&lt;/configuration&gt;
</pre>

The node name depends on the API for which you are specifying `configSource`.
- For AdWords and AdxBuyer APIs, the node name is `AdWordsApi`
- For DFP API, the node name is `DfpApi`
- For DFA API, the node name is `DfaApi`

# Step 2: Specify the contents of your config file

Now create another file named `AdWordsApi.config` and move the configuration node from your `App.config` into this file, as follows:

```XML
<?xml version="1.0" encoding="utf-8" ?>
<AdWordsApi>
  … More settings 
</AdWordsApi>
```

As mentioned earlier, the node you move depends on the API for which you are specifying `configSource`.

# Step 3: Fix the build rules in your csproj

Finally, include new configuration file in your project. Change the properties of this file to **Always copy to output folder**.

Now build and run your project. Your application will start picking up values from the new configuration file.
