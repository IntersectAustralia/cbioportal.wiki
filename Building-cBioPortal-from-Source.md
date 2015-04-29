* [Introduction](#introduction)
* [Steps](#steps)
    * [System Software Installation](#systems-software-installation)
    * [Software Configuration](#software-configuration)
    * [Compiling the Code](#software-configuration)

# [Introduction](introduction)

This page describes how to build the cBioPortal website.

# [Steps](steps)

## [System Software Installation](system-software-installation)

The cBioPortal website is a Apache Maven driven Java based software application.  Both of these packages need to be installed prior to building from source code.  See the [Systems Requirements](https://github.com/cBioPortal/cbioportal/wiki/System-Requirements#java) wiki page for more information and where these packages can be downloaded.

## [Software Configuration](software-configuration)

Prior to building from source, a PORTAL_HOME environment variable needs to be defined and a portal.properties file needs to be create.  You may also want to configure logging.  See the [Software Configuration](https://github.com/cBioPortal/cbioportal/wiki/Software-Configuration) wiki page for more information.

## [Compiling the Code](software-configuration)

After properly setting PORTAL_HOME and configuring your portal.properties file, you can compile the code with the following maven command:

```
mvn -DskipTests clean install
```

After this command completes, you will find a cbioportal.war file suitable for Apache Tomcat deployment in $PORTAL_HOME/portal/target/.  In addition, you will find core-1.0-SNAPSHOT.java in $PORTAL_HOME/core/target/ which is required when using our [Importer Tool](https://github.com/cBioPortal/cbioportal/wiki/Importer-Tool) to import study data. 