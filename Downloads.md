* [Introduction][1]
* [Seed Database][2]
* [Annotation Database][3]
* [Web application ARchive][4]
* [Importer Tool][5]
* [Portal Properties][6]
* [Log4j Properties][7]
* [MAF Example][8]
* [Annotated MAF Example][9]
* [Cancer Study Example][10]

# Introduction

This page describes the various files available for download.  All the files described here can be found under the [Downloads](https://bitbucket.org/cbio_mskcc/cbioportal.org/downloads) tab.

# Seed Database

This file is a MySQL database dump for seeding a new instance of the cBioPortal.  It contains all the necessary background data for a properly functioning cBioPortal website, including cancer types, gene, uniprot-mappings, drug and network data.  The file is available for download here:

[cbioportal-seed.sql.gz](http://cbio.mskcc.org/cancergenomics/public-portal/downloads/cbioportal-seed.sql.gz)

# Annotation Database

This file is a MySQL database dump used by our [Importer Tool](https://bitbucket.org/cbio_mskcc/cbioportal.org/wiki/Importer%20Tool) for annotating mutation data files.  The file is available for download here:

[annotation.sql.gz](http://cbio.mskcc.org/cancergenomics/public-portal/downloads/annotation.sql.gz)

# Web application ARchive

This is the cBio Portal web application in Web application ARchive (WAR) format.  This file is suitable for deployment in a Java EE container like Apache Tomcat.  For more information, see our [System Requirements](https://bitbucket.org/cbio_mskcc/cbioportal.org/wiki/System%20Requirements#markdown-header-apache-tomcat) wiki page.  The file is available for download here:

[cbioportal.war](https://bitbucket.org/cbio_mskcc/cbioportal.org/downloads/cbioportal.war)

Note, in previous versions of the cbioportal, password authentication was supported in a separate archive.  This is no longer the case.  cbioportal.war supports password authentication with minor changes to the portal.properties file.  See the  [Software Configuration](https://bitbucket.org/cbio_mskcc/cbioportal.org/wiki/Software%20Configuration) wiki page for more information.

# Importer Tool

The importer tool is a command line java application used to validate and import cancer study data into the cBioPortal database.  For more information, visit the [Importer Tool](https://bitbucket.org/cbio_mskcc/cbioportal.org/wiki/Importer%20Tool#markdown-header-portal-importer-tool) wiki page.  The file is available for download here:

[cbioportal-importer.jar](https://bitbucket.org/cbio_mskcc/cbioportal.org/downloads/cbioportal-importer.jar)

# Portal Properties

The portal.properties file contains settings required for a properly functioning cBioPortal.  Properties in this file, including database credentials, need to be set according to your local environment.  For more information about properly configuring this file, visit the
[Software Configuration](https://bitbucket.org/cbio_mskcc/cbioportal.org/wiki/Software%20Configuration) wiki page.  The file is available for download here:

[portal.properties](https://bitbucket.org/cbio_mskcc/cbioportal.org/downloads/portal.properties)

# Log4j Properties

The log4j.properties file contains settings required for properly logging of messages for both the cBioPortal website and importer tool. For more information about properly configuring this file, visit the [Software Configuration](https://bitbucket.org/cbio_mskcc/cbioportal.org/wiki/Software%20Configuration) wiki page.  The file is available for download here:

[log4j.properties](https://bitbucket.org/cbio_mskcc/cbioportal.org/downloads/log4j.properties)

# MAF Example

The is an example of the file format used to import mutation data into the cBioPortal.  It is derived from the [Mutation Annotation Format](https://wiki.nci.nih.gov/display/TCGA/Mutation+Annotation+Format+%28MAF%29+Specification) created as part of the [TCGA](https://wiki.nci.nih.gov/display/TCGA/TCGA+Home) project.  The example MAF file is available for download here:

[MAF_example.txt](https://bitbucket.org/cbio_mskcc/cbioportal.org/downloads/MAF_example.txt)

# Cancer Study Example

This is an example cancer study dataset for use as reference when creating private data files:

[brca-example-study.tar.gz](https://bitbucket.org/cbio_mskcc/cbioportal.org/downloads/brca-example-study.tar.gz)

[1]: Downloads#markdown-header-introduction
[2]: Downloads#markdown-header-seed-database
[3]: Downloads#markdown-header-annotation-database
[4]: Downloads#markdown-header-web-application-archive
[5]: Downloads#markdown-header-importer-tool
[6]: Downloads#markdown-header-portal-properties
[7]: Downloads#markdown-header-log4j-properties
[8]: Downloads#markdown-header-maf-example
[9]: Downloads#markdown-header-annotated-maf-example
[10]: Downloads#markdown-header-cancer-study-example