* [Introduction](#introduction)
* [Hardware](#hardware)
* [MySQL](#mysql)
* [Apache Tomcat](#apache-tomcat)
* [Java](#java)
* [Apache Maven](#apache-maven)
* [UCSC liftover](#ucsc-liftover)

# [Introduction](introduction)

This page describes various system software required to run the cBioPortal.

# [Hardware](hardware)

Hardware requirements will vary depending on the volume of users you anticipate will access your cBioPortal instance.  As a guideline, we run [cbioportal.org](http://www.cbioportal.org) on an Intel Xeon 2.60GHz/8-core processor with 64GB of RAM.  The public database consumes ~11 GB of disk space.

# [MySQL](mysql)

As of this writing, the cBioPortal software runs properly on MySQL version 5.0.x.  The software can be found and downloaded from the [MySQL website](http://www.mysql.com/).  After MySQL has been downloaded and properly installed, follow the procedure on the [Database Setup](https://github.com/cBioPortal/cbioportal/wiki/Database%20Setup) page to import our [seed database](https://github.com/cBioPortal/cbioportal/wiki/Downloads#markdown-header-seed-database).  If using MySQL, the [Connector/J](http://dev.mysql.com/downloads/connector/j/) JDBC driver is also required.

# [Apache Tomcat](apache-tomcat)

As of this writing, the cBioPortal runs properly on Apache Tomcat version 6 and above.  The software can be found and downloaded from the [Apache Tomcat website](http://tomcat.apache.org).  After tomcat has been downloaded and properly installed, visit the [Software Configuration](https://github.com/cBioPortal/cbioportal/wiki/Software%20Configuration#markdown-header-environment-variables) page for information on setting up required environment variables.

# [Java](java)

As of this writing, the cBioPortal can be compiled and run from Java 7.0 and above.  The software can be found and download from the [Oracle] website(http://www.oracle.com/us/technologies/java/overview/index.html) website.

#[Apache Maven](apache-maven)

The cBioPortal source code is an [Apache Maven](https://maven.apache.org/) driven project.  The software needs to be downloaded and installed prior to building the application from source code.  It can be found on the [Apache Maven](https://maven.apache.org/download.cgi) website.

# [UCSC liftover](ucsc-liftover)

If you plan to use our [importer tool](https://github.com/cBioPortal/cbioportal/wiki/Importer%20Tool#markdown-header-importer-tool) to annotate your [mutation data](https://github.com/cBioPortal/cbioportal/wiki/File%20Formats#markdown-header-mutation-data) and your mutation data files are based on build 36 (hg18) human reference sequence, you will need to download the [UCSC liftover tool](http://genome.ucsc.edu/cgi-bin/hgLiftOver) and associated [chain file](http://hgdownload.cse.ucsc.edu/goldenPath/hg18/liftOver/hg18ToHg19.over.chain.gz).
