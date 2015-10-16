!! Work in Progress - not complete or functional !!

- Install R

RSB requires additional the following R Packages be loaded into your R environment

`install.packages("XML")`

`install.packages("RJSONIO")  `

`install.packages(c("properties", "RSBXml", "RSBJson"), repos = "http://repos.openanalytics.eu", type = "source")`

- Deploy R Service Bus WAR

Test RSB deployment status:
`http://${RSB host}/rsb/api/rest/system/health/check`

- Deploy RPooli WAR 
 - requires R_HOME environment variable

This package required for RPooli

`install.packages(c("rj", "rj.gd"), repos="http://download.walware.de/rj-2.0")`

To enable CORS on Tomcat add the following section to the RPooli web.xml

`<filter>
  <filter-name>CorsFilter</filter-name>
  <filter-class>org.apache.catalina.filters.CorsFilter</filter-class>
</filter>
<filter-mapping>
  <filter-name>CorsFilter</filter-name>
  <url-pattern>/*</url-pattern>
</filter-mapping>`
