[**Microsoft Security DevOps (MSDO)**](https://aka.ms/msdo-nuget) sends telemetry information to [**Application Insights**](https://azure.microsoft.com/services/app_insights
) and/or [**Azure Data Explorer**](https://azure.microsoft.com/en-us/services/data-explorer/) for service health monitoring.

* Events are correlated together with a **session id**
* Start/Stop events per action (e.g. install, analyze, convert, import, break)
   * Configuration options
      * Paths may be included
      * Files and/or content _are not included_
   * Time metrics
* Exception data
   * Exception type
   * Exception message