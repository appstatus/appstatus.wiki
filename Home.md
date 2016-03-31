# Welcome to the appstatus wiki!

* Don't forget to also look at the maven-generated site at [http://appstatus.sourceforge.net/index.html](http://appstatus.sourceforge.net/index.html). 
* Please contribute to this wiki ! You just need a github account.


## Modules : 

|Modules | Description     |
|--------|------|
|[appstatus-services-inprocess](/appstatus/appstatus/wiki/Services-:-monitoring)     | Response time, usage, error rate for code/method, inside a single JVM |
|appstatus-batch-inprocess        | Progress, result and error monitoring, inside a single JVM |
|[appstatus-batch-jdbc](/appstatus/appstatus/wiki/Batch-:-jdbc-implementation)| Progress, result and error monitoring. Stores data in a SQL database, best for standalone batch or for sharing data between JVM instances. |
|appstatus-log4j                  | View and update log levels (for each logger). Log4j implementation |
|appstatus-logback                | View and update log levels (for each logger). Logback implementation |


## Check

Appstatus provides built-in checks, usable in most applications : 


|Check | Description     | Configuration |
|------|-----------------|---------------|
|net.sf.appstatus.core.check.impl.JvmCheck| Check memory usage | jvmCheck.limitError=95(%) jvmCheck.limitWarn=80(%)|
|net.sf.appstatus.core.check.impl.ServicesFailureCheck| Check failure ratio in services |serviceFailureCheck.limitError=10(%) serviceFailureCheck.limitWarn=5(%) |
|net.sf.appstatus.core.check.impl.ServicesPerformanceCheck| Check average response time in services | servicePerformanceCheck.limitError=3000(ms) servicePerformanceCheck.limitWarn=1000(ms) servicePerformanceCheck.delay=10(hits)|


## Properties 

Appstatus provides built-in properties providers, usable in most applications : 

|Property provider | Description     |
|--------|------|
|net.sf.appstatus.core.property.impl.HostPropertyProvider| Show Host IP and name |
|net.sf.appstatus.core.property.impl.JvmPropertyProvider| Show multiple informations on the JVM (startup time, memory usage, configuration) |
|net.sf.appstatus.core.property.impl.WarMavenVersionProvider| Show artefact id, group and version for WAR |