* [Introduction][1]
* [Hardware][2]
* [MySQL][3]
* [Apache Tomcat][4]
* [Java][5]
* [UCSC liftover][6]

# Introduction

This page describes various system software required to run the cBioPortal.

# Hardware

Hardware requirements will vary depending on the volume of users you anticipate will access your cBioPortal instance.  As a guideline, we run [cbioportal.org](http://www.cbioportal.org) on an Intel Xeon 2.60HGz/8-core processor with 64GB of RAM.  The public database consumes ~11 GB of disk space.

# MySQL

As of this writing, the cBioPortal software runs properly on MySQL version 5.0.x.  The software can be found and downloaded from the [MySQL website](http://www.mysql.com/).  After MySQL has been downloaded and properly installed, follow the procedure on the [Database Setup](https://bitbucket.org/cbio_mskcc/cbioportal.org/wiki/Database%20Setup) page to import our [seed database](https://bitbucket.org/cbio_mskcc/cbioportal.org/wiki/Downloads#markdown-header-seed-database).  If using MySQL, the [Connector/J](http://dev.mysql.com/downloads/connector/j/) JDBC driver is also required.

# Apache Tomcat

As of this writing, the cBioPortal runs properly on Apache Tomcat version 6 and above.  The software can be found and downloaded from the [Apache Tomcat website](http://tomcat.apache.org).  After tomcat has been downloaded and properly installed, visit the [Software Configuration](https://bitbucket.org/cbio_mskcc/cbioportal.org/wiki/Software%20Configuration#markdown-header-environment-variables) page for information on setting up required environment variables.

# Java

As of this writing, the cBioPortal runs properly within Java 7.0 JVM's and above.  The software can be found and download from the [Oracle website](http://www.oracle.com/us/technologies/java/overview/index.html).

# UCSC liftover

If you plan to use our [importer tool](https://bitbucket.org/cbio_mskcc/cbioportal.org/wiki/Importer%20Tool#markdown-header-importer-tool) to annotate your [mutation data](https://bitbucket.org/cbio_mskcc/cbioportal.org/wiki/File%20Formats#markdown-header-mutation-data) and your mutation data files are based on build 36 (hg18) human reference sequence, you will need to download the [UCSC liftover tool](http://genome.ucsc.edu/cgi-bin/hgLiftOver) and associated [chain file](http://hgdownload.cse.ucsc.edu/goldenPath/hg18/liftOver/hg18ToHg19.over.chain.gz).

[1]: System%20Requirements#markdown-header-introduction
[2]: System%20Requirements#markdown-header-hardware
[3]: System%20Requirements#markdown-header-mysql
[4]: System%20Requirements#markdown-header-apache-tomcat
[5]: System%20Requirements#markdown-header-java
[6]: System%20Requirements#markdown-header-ucsc-liftover