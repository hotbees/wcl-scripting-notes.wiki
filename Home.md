⚠️ **This is NOT official documentation, it is my own personal notes. Please do not contact WarcraftLogs staff about inaccuracies, instead open an issue or DM me on Discord @ bees#0451** ⚠️

Welcome! In this wiki I will be noting down useful info (to me) in particular for the [report components feature on warcraftlogs](https://articles.warcraftlogs.com/help/what-are-report-components) but most information should also apply to the Script Pins feature or log viewing and manipulation in general.

# Common problems

**Problem**: My report components are all displaying a vague error AND/OR the dev console is displaying a bunch of 404 errors.

![A Report Components dashboard where every component is an error that reads: "An error has occurred. This is likely temporary. Try again later."](https://i.imgur.com/ObOzt6N.png)

**Solution**: Check your address bar and make sure you **don't** have a `/` between the report code and the `#` hash parameters. The WCL team is aware of this issue and will fix it eventually but for now this is an easy workaround.

![A demonstration of removing the slash between the report code and the hash parameters](https://i.imgur.com/qcLSN3A.png)

# Resources

* [RPGLogs Scripting API Reference Docs](https://www.warcraftlogs.com/scripting-api-docs/warcraft/modules/RpgLogs.html)
* Official Articles:
  * [What Are Report Components?](https://articles.warcraftlogs.com/help/what-are-report-components)
  * [Report Components: The Dashboard](https://articles.warcraftlogs.com/help/report-components-the-dashboard)
  * [Report Components: The Sandbox](https://articles.warcraftlogs.com/help/report-components-the-sandbox)
  * [Report Components: Sharing Dashboards & Components](https://articles.warcraftlogs.com/help/report-components-sharing-dashboards-and-components)
  * [Report Components: Json Tree](https://articles.warcraftlogs.com/help/report-components-json-tree)
  * [Report Components: Enhanced Markdown](https://articles.warcraftlogs.com/help/report-components-enhanced-markdown)
  * [Report Components: Table](https://articles.warcraftlogs.com/help/report-components-table)
  * [Report Components: Chart](https://articles.warcraftlogs.com/help/report-components-chart)
  * [Report Components: Best Practices](https://articles.warcraftlogs.com/help/report-components-best-practices)
* [High Charts](https://www.highcharts.com/):
  * High charts is the graphing library used by WCL components. There is a lot of information on the web about using highcharts and a google search will often point you in the direction you need. 
  * [Docs](https://www.highcharts.com/docs/index)
  * [Demos](https://www.highcharts.com/demo)
  * [API Reference](https://api.highcharts.com/highcharts/)