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
