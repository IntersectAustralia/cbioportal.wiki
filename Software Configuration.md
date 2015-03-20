* [Introduction][1]
* [Environment Variables][2]
    * [CATALINA_HOME][3]
    * [PORTAL_HOME][4]
* [Portal Properties][5]
    * [Database Settings][6]
    * [Segment File URL][7]
    * [UCSC liftover][8]
    * [Bitly API Username and Key][9]
    * [Google Analytics][10]
    * [Password Authentication][11]
* [Logging Properties][12]
* [Apache Tomcat][13]

# Introduction

This page describes environment variables and property files that need to be present in order for the cBioPortal software to function properly.

# Environment Variables

The following environment variable is referenced in this document and is required for successful portal setup:

* CATALINA_HOME: points to the home directory of your Apache Tomcat installation.

To make it available to your bash shell, run the export command from a bash shell. For example: 
```
#!shell
    export CATALINA_HOME=/path/to/tomcat
```

* PORTAL_HOME: points to a directory which contains the following portal configuration files:
    * portal.properties (here is an example [portal.properties](https://bitbucket.org/cbio_mskcc/cbioportal.org/wiki/Downloads#markdown-header-portal-properties) file)
    * log4j.properties (here is an example [log4j.properties](https://bitbucket.org/cbio_mskcc/cbioportal.org/wiki/Downloads#markdown-header-log4j-properties) file) 

To make it available to your bash shell, run the export command from a bash shell. For example: 
```
#!shell
    export PORTAL_HOME=/path/to/properties
```

# Portal Properties

$PORTAL_HOME/portal.properties needs to be updated:

### Database Settings (credentials and location to your local database):

```
db.user=
db.password=
db.host=localhost
db.portal_db_name=
db.driver=[this is the name of your JDBC driver, e.g., com.mysql.jdbc.Driver]
db.connection_string=jdbc:mysql://localhost/
db.tomcat_resource_name=jdbc/cbioportal
```
db.tomcat_resource_name is required in order to work with the tomcat database connection pool (see below) and should have the default value jdbc/cbioportal in order to work correctly with the provide WAR file(s).

If you choose to annotate your [mutation data](https://bitbucket.org/cbio_mskcc/cbioportal.org/wiki/File%20Formats#markdown-header-mutation-data) with our [importer tool](https://bitbucket.org/cbio_mskcc/cbioportal.org/wiki/Importer%20Tool#markdown-header-importer-tool), the following properties need to be updated:

```
annotate.db.user=
annotate.db.password=
annotate.db.host=
annotate.db.name=
```

### Segment File URL:

This is a root URL to where segment files can be found.  This is used when you want to provide segment file viewing via external tools such as [IGV](http://www.broadinstitute.org/igv/).

```
segfile.url=
```

### UCSC liftover

If you plan to use our [importer tool](https://bitbucket.org/cbio_mskcc/cbioportal.org/wiki/Importer%20Tool#markdown-header-importer-tool) to annotate your [mutation data](https://bitbucket.org/cbio_mskcc/cbioportal.org/wiki/File%20Formats#markdown-header-mutation-data) and your data files are based on build 36 (hg18) human reference sequence, you will need to download the [UCSC liftover tool](http://genome.ucsc.edu/cgi-bin/hgLiftOver) and associated [chain file](http://hgdownload.cse.ucsc.edu/goldenPath/hg18/liftOver/hg18ToHg19.over.chain.gz) and set the proper path to these resources:

```
liftover_binary=
liftover_chain_file=
```

### Bitly API Username and Key

The following properties are used to provide shortened bookmarks to the cBioPortal:

```
bitly.user=
bitly.api_key=
```

### Google Analytics

If you so desire, the following property is used to track your site's usage via google analytics.
```
google_analytics_profile_id
```

### Password Authentication

The portal supports password authentication via Google+.  To active password authentication, then the following properties are required:
```
app.name=
authenticate=googleplus
authorization=true
```
app.name should be set to the name of the portal instance referenced in the "AUTHORITY" column of the "AUTHORITIES" table.  See the [Password Authentication](https://bitbucket.org/cbio_mskcc/cbioportal.org/wiki/Database%20Setup#markdown-header-password-authentication) section of the cBioPortal database setup for more information.

To enable password authentication in the downloaded cbioportal.war from the central repo you will also need to update web.xml inside the war (the default version is hardcoded to no-authentication).

To update the web.xml, 

1. unzip the cbioportal.war 
(some smarter archive-managers also support transparent editing, be sure to choose "update file inside archive" when asked)
2. open <cbioportal-war>/WEB-INF/web.xml
3. find the section 
```
#!xml
<context-param>
  <param-name>spring.profiles.active</param-name>
  <param-value>jndi,false</param-value>
</context-param>
<context-param>
  <param-name>spring.liveBeansView.mbeanDomain</param-name>
  <param-value>jndi,false</param-value>
</context-param>
```
And in both parameters, change "jndi,false" into "jndi,googleplus".
This instructs the Spring Security framework to also initialize the authentication infrastructure at deploy-time.

4. finally, re-zip the war-file. (or instruct your archive-manager to "update" the original archive with your changes)


# Logging Properties

If logging is desired, $PORTAL_HOME/log4j.properties needs to be updated with the proper log file location:

```
log4j.appender.a.rollingPolicy.FileNamePattern=/path/to/log/file.log.%d.gz
log4j.appender.a.File=/path/to/log/file.log
```

# Apache Tomcat

* The PORTAL_HOME environment variable described above needs to be available to the cbioportal.war file which runs within the Tomcat server.  To make it available to Tomcat, edit your Tomcat startup file (typically $CATALINA_HOME/bin/catalina.sh) and add the following line anywhere within this file (we typically add it near the JAVA_OPTS statements):

```
#!shell
    export PORTAL_HOME="/path/to/properties"
```

* Apache Tomcat provides the database database connection pool to the CbioPortal.  To setup a database connection pool managed by Tomcat, add the following line to $CATALINA_HOME/conf/context.xml, where USER, PASSWORD, DRIVER_NAME, LOCALHOST, and DATABASE_NAME are properties described above (note if using the MySQL Connector/J driver described below, the DRIVER_NAME would be com.mysql.jdbc.Driver) :

```
#!shell
<Context>

 <Resource name="jdbc/cbioportal" auth="Container" type="javax.sql.DataSource"
            maxActive="100" maxIdle="30" maxWait="10000"
            username="USER" password="PASSWORD" driverClassName="DRIVER_NAME"
            connectionProperties="zeroDateTimeBehavior=convertToNull;"
            url="jdbc:mysql://LOCALHOST:3306/DATABASE_NAME"/>
...
...
</Context>
```

* A proper JDBC driver will also need to be accessible by Apache Tomcat.  If using MySQL, the [Connector/J](http://dev.mysql.com/downloads/connector/j/) driver jar file should be placed in $CATALINA_HOME/lib.  See the [System Requirements](https://bitbucket.org/cbio_mskcc/cbioportal.org/wiki/System%20Requirements#markdown-header-mysql) wiki page for more information.

More information on configuring Apache Tomcat connection pooling can be found [here](http://tomcat.apache.org/tomcat-7.0-doc/jndi-datasource-examples-howto.html).

****We have reports that the Tomcat package that comes with (at least) Ubuntu 14.04 cannot handle the connection pool from resources.  If you are encountering this is, we suggest you download the Tomcat archive from Apache and install from there.****

[1]: Software%20Configuration#markdown-header-introduction
[2]: Software%20Configuration#markdown-header-environment-variables
[3]: Software%20Configuration#markdown-header-environment-variables
[4]: Software%20Configuration#markdown-header-environment-variables
[5]: Software%20Configuration#markdown-header-portal-properties
[6]: Software%20Configuration#markdown-header-portal-properties
[7]: Software%20Configuration#markdown-header-portal-properties
[8]: Software%20Configuration#markdown-header-portal-properties
[9]: Software%20Configuration#markdown-header-portal-properties
[10]: Software%20Configuration#markdown-header-portal-properties
[11]: Software%20Configuration#markdown-header-portal-properties
[12]: Software%20Configuration#markdown-header-logging-properties
[13]: Software%20Configuration#markdown-header-apache-tomcat