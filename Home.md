Welcome to the appstatus wiki!


## Modules : 

|Modules | Description     |
|--------|------|
|appstatus-services-inprocess     | Response time, usage, error rate for code/method, inside a single JVM |
|appstatus-batch-inprocess        | Progress, result and error monitoring, inside a single JVM |
|[appstatus-batch-jdbc](/appstatus/appstatus/wiki/appstatus-batch-jdbc)| Progress, result and error monitoring. Stores data in a SQL database, best for standalone batch or for sharing data between JVM instances. |
|appstatus-log4j                  | View and update log levels (for each logger). Log4j implementation |
|appstatus-logback                | View and update log levels (for each logger). Logback implementation |


## Check

|Check | Description     | Configuration |
|------|-----------------|---------------|
|net.sf.appstatus.core.check.impl.JvmCheck| Check memory usage | |
|net.sf.appstatus.core.check.impl.ServicesFailureCheck| Check failure ratio in services | |
|net.sf.appstatus.core.check.impl.ServicesPerformanceCheck| Check average response time in services | |


## Properties 

|Property provider | Description     |
|--------|------|
|net.sf.appstatus.core.property.impl.HostPropertyProvider| Show Host IP and name |
|net.sf.appstatus.core.property.impl.JvmPropertyProvider| Show multiple informations on the JVM (startup time, memory usage, configuration) |
|net.sf.appstatus.core.property.impl.WarMavenVersionProvider| Show artefact id, group and version for WAR |
