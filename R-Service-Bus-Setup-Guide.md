!! Work in Progress - not complete or functional !!

- Install R


### Required R Packages
RSB requires additional the following R Packages be loaded into your R environment

```js
install.packages("XML")
install.packages("RJSONIO")
install.packages(c("properties", "RSBXml", "RSBJson"), repos = "http://repos.openanalytics.eu", type = "source")
install.packages(c("rj", "rj.gd"), repos="http://download.walware.de/rj-2.0")
```

- Deploy R Service Bus WAR

Test RSB deployment status:
    http://webserver/rsb/api/rest/system/health/check

- Deploy RPooli WAR 
 - requires R_HOME environment variable

### Sample poolconfig.properties 
```js
max_wait.millis=3000
min_idle.millis=600000
max_total.count=20
eviction_timeout.millis=1800000
max_idle.count=10
min_idle.count=5
max_usage.count=100
```

### Sample rconfig.properties
```js
r_home.path=C\:\\Program Files\\R\\R-3.2.2
r_startup.snippet=library(RSBXml)\r\nlibrary(RSBJson)
debug_verbose.enabled=true
debug_console.enabled=false
node_cmd.args=
startstop_timeout.millis=30000
```
### Enabling CORS access to RPooli
To enable CORS on Tomcat add the following section to the RPooli web.xml

```xml
<filter>
    <filter-name>CorsFilter</filter-name>
    <filter-class>org.apache.catalina.filters.CorsFilter</filter-class>
</filter>
<filter-mapping>
    <filter-name>CorsFilter</filter-name>
    <url-pattern>/*</url-pattern>
</filter-mapping>
```

### Sending a Job to your R Pool
Sending a job to the RSB Rest Job endpoint is a POST to the following endpoint: 

    http://webserver/rsb/api/rest/jobs

The Job message format is as follows:

```json
{
    "RFunction":"paste",
    "a": 1, 
    "b" : 2
}
```

wherein the RFunction attribute contains the function that will be the target of an R call do do.call and the remaining named attributes will be passed as a named list of parameters to the RFunction.