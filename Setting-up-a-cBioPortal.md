* [Introduction](#introduction)
* [Steps](#steps)
    * [Database Setup](#database-setup)
    * [Apache Tomcat Setup](#apache-tomcat-setup)
    * [Build cBioPortal Software](#build-cbioportal-software)
    * [Configure cBioPortal Software](#configure-cbioportal-software)
    * [Import Cancer Study Data](#import-cancer-study-data)
    * [Deploy WAR](#deploy-war)
    * [Troubleshooting](#troubleshooting)

# [Introduction](introduction)

This page describes all the steps necessary for setting up and deploying a local instance of the cBioPortal.  It is written to support those users who wish to install a local instance of the cBioPortal using the precompiled binaries available on the [Downloads](https://github.com/cBioPortal/cbioportal/wiki/Downloads) page.  **At this time, we do not provide documentation or technical support for users trying to install a local instance of the cBioPortal from source.**  It assumes all the necessary system software has been properly installed.  Please see the [System Requirements](https://github.com/cBioPortal/cbioportal/wiki/System%20Requirements) wiki page for more information on required system software.

# [Steps](steps)

## [Database Setup](database-setup)

The cBioPortal requires a MySQL database in place.  We provided a cBioPortal database dump for seeding a local database.  More information can be found on the [Database Setup](https://github.com/cBioPortal/cbioportal/wiki/Database%20Setup) wiki page.

## [Setup Apache Tomcat](apache-tomcat-setup)

The cBioPortal requires a running Apache Tomcat.  More information can be found on the [System Requirements](https://github.com/cBioPortal/cbioportal/wiki/System%20Requirements) wiki page.

## [Build cBioPortal Software](build-cbioportal-software)

The cBioPortal Software consists of the cBioPortal website and cBioPortal command line [Importer Tool](https://github.com/cBioPortal/cbioportal/wiki/Importer-Tool).  To build these components you will need to download the source code and install Java and Maven.  See the [Building cBioPortal from Source](https://github.com/cBioPortal/cbioportal/wiki/Building-cBioPortal-from-Source) wiki page for more information.

## [Configure cBioPortal Software](configure-cbioportal-software)

The cBioPortal software requires some configuration prior to use.  This entails setting up the proper environment variables and making changes to various property files.  See the [Software Configuration](https://github.com/cBioPortal/cbioportal/wiki/Software%20Configuration) wiki page for more information on how to properly configure the software.

## [Import Cancer Study Data](import-cancer-study-data)

Private cancer study data can be installed into the cBioPortal database. Cancer study data needs to conform to specific formats describe on the [File Formats](https://github.com/cBioPortal/cbioportal/wiki/File%20Formats) wiki page.  After the cancer study data is properly formatted, it can be imported using the provided importer tool.  See the [Importer Tool](https://github.com/cBioPortal/cbioportal/wiki/Importer%20Tool) wiki page to learn how to use the importer tool.  Note - an example dataset is available on our [Downloads](https://github.com/cBioPortal/cbioportal/wiki/Downloads#cancer-study-example) page for use as reference when creating data files.

***Note: The cbioportal.war file needs to be (re)deployed each time a database update occurs.***

## [Deploy WAR](deploy-war)

A tomcat server is usually started by running the following command:

```
#!shell
$CATALINA_HOME/bin/catalina.sh start
```

After the tomcat server has been started, to deploy the WAR file, run the following command:

```
#!shell
cp cbioportal.war $CATALINA_HOME/webapps/
```

After doing this, you can look in the tomcat log file ($CATALINA_HOME/logs/catalina.out) to see if the portal has been proper deployed.

Note, if you are using precompiled binaries found on the [Downloads](https://github.com/cBioPortal/cbioportal/wiki/Downloads) page, and you intend to run an instance of the portal that supports password authentication, please download the cbioportal-password-protected.war file and rename that to cbioportal.war before deployment.  See the [Web application ARchive](https://github.com/cBioPortal/cbioportal/wiki/Downloads#markdown-header-web-application-archive) section on the Download page for more information.

## [Troubleshooting](troubleshooting)

After a successful installation if one browses the website they will get an error msg:
**Oops! An error occurred while trying to connect to the database.**
This actually means there is no data in your database. 
