* [Introduction][1]
* [Steps][2]
    * [1. Database Setup][3]
    * [2. Apache Tomcat Setup][4]
    * [3. Configure cBioPortal Software][5]
    * [4. Import Cancer Study Data][6]
    * [5. Deploy WAR][7]

# Introduction

This page describes all the steps necessary for setting up and deploying a local instance of the cBioPortal.  It is written to support those users who wish to install a local instance of the cBioPortal using the precompiled binaries available on the [Downloads](https://bitbucket.org/cbio_mskcc/cbioportal.org/downloads) page.  **At this time, we do not provide documentation or technical support for users trying to install a local instance of the cBioPortal from source.**  It assumes all the necessary system software has been properly installed.  Please see the [System Requirements](https://bitbucket.org/cbio_mskcc/cbioportal.org/wiki/System%20Requirements) wiki page for more information on required system software.

# Steps

## 1. Database Setup

The cBioPortal requires a MySQL database in place.  We provided a cBioPortal database dump for seeding a local database.  More information can be found on the [Database Setup](https://bitbucket.org/cbio_mskcc/cbioportal.org/wiki/Database%20Setup) wiki page.

## 2. Setup Apache Tomcat

The cBioPortal requires a running Apache Tomcat.  More information can be found on the [System Requirements](https://bitbucket.org/cbio_mskcc/cbioportal.org/wiki/System%20Requirements) wiki page.

## 3. Configure cBioPortal Software

The cBioPortal software requires some configuration prior to use.  This entails setting up the proper environment variables and making changes to various property files.  See the [Software Configuration](https://bitbucket.org/cbio_mskcc/cbioportal.org/wiki/Software%20Configuration) wiki page for more information on how to properly configure the software.

## 4. Import Cancer Study Data

Private cancer study data can be installed into the cBioPortal database. Cancer study data needs to conform to specific formats describe on the [File Formats](https://bitbucket.org/cbio_mskcc/cbioportal.org/wiki/File%20Formats) wiki page.  After the cancer study data is properly formatted, it can be imported using the provided importer tool.  See the [Importer Tool](https://bitbucket.org/cbio_mskcc/cbioportal.org/wiki/Importer%20Tool) wiki page to learn how to use the importer tool.  Note - we have provided an [example dataset](https://bitbucket.org/cbio_mskcc/cbioportal.org/downloads/brca-example-study.tar.gz) for use as reference when creating data files.

***Note: The cbioportal.war file needs to be (re)deployed each time a database update occurs.***

## 5. Deploy WAR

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

Note, if you are using precompiled binaries found on the [Downloads](https://bitbucket.org/cbio_mskcc/cbioportal.org/wiki/Downloads) page, and you intend to run an instance of the portal that supports password authentication, please download the cbioportal-password-protected.war file and rename that to cbioportal.war before deployment.  See the [Web application ARchive](https://bitbucket.org/cbio_mskcc/cbioportal.org/wiki/Downloads#markdown-header-web-application-archive) section on the Download page for more information.

## 6. Trouble Shooting

After a successful installation if one browses the website they will get an error msg:
**Oops! An error occurred while trying to connect to the database.**
This actually means there is no data in your database. 



[1]: Setting%20up%20a%20cBioPortal#markdown-header-introduction
[2]: Setting%20up%20a%20cBioPortal#markdown-header-steps
[3]: Setting%20up%20a%20cBioPortal#markdown-header-steps
[4]: Setting%20up%20a%20cBioPortal#markdown-header-steps
[5]: Setting%20up%20a%20cBioPortal#markdown-header-steps
[6]: Setting%20up%20a%20cBioPortal#markdown-header-steps
[7]: Setting%20up%20a%20cBioPortal#markdown-header-steps