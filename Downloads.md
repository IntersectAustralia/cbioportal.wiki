* [Introduction](#introduction)
* [Seed Database](#seed-database)
* [Annotation Database](#annotation-database)
* [Web application ARchive](#web-application-archive)
* [Importer Tool](#importer-tool)
* [Portal Properties](#portal-properties)
* [Log4j Properties](#log4j-properties)
* [MAF Example](#maf-example)
* [Annotated MAF Example](#annotated-maf-example)
* [Cancer Study Example](#cancer-study-example)

# [Introduction](introduction)

This page describes the various files available for download.

# Seed Database

This file is a MySQL database dump for seeding a new instance of the cBioPortal.  It contains all the necessary background data for a properly functioning cBioPortal website, including cancer types, gene, uniprot-mappings, drug and network data.  The file is available for download here:

[cbioportal-seed.sql.gz](http://cbio.mskcc.org/cancergenomics/public-portal/Downloads/cbioportal-seed.sql.gz)

# [Annotation Database](annotation-database)

This file is a MySQL database dump used by our [Importer Tool](https://github.com/cBioPortal/cbioportal/wiki/Importer%20Tool) for annotating mutation data files.  The file is available for download here:

[annotation.sql.gz](http://cbio.mskcc.org/cancergenomics/public-portal/downloads/annotation.sql.gz)

# [Web application ARchive](web-application-archive)

This is the cBio Portal web application in Web application ARchive (WAR) format.  This file is suitable for deployment in a Java EE container like Apache Tomcat.  For more information, see our [System Requirements](https://github.com/cBioPortal/cbioportal/wiki/System%20Requirements#markdown-header-apache-tomcat) wiki page.  The file is available for download here:

[cbioportal.zip](http://cbio.mskcc.org/cancergenomics/public-portal/downloads/cbioportal.zip)

Note, in previous versions of the cbioportal, password authentication was supported in a separate archive.  This is no longer the case.  cbioportal.war supports password authentication with minor changes to the portal.properties file.  See the  [Software Configuration](https://github.com/cBioPortal/cbioportal/wiki/Software%20Configuration) wiki page for more information.

# [Importer Tool](importer-tool)

The importer tool is a command line java application used to validate and import cancer study data into the cBioPortal database.  For more information, visit the [Importer Tool](https://github.com/cBioPortal/cbioportal/wiki/Importer%20Tool#markdown-header-portal-importer-tool) wiki page.  The file is available for download here:

[cbioportal-importer.zip](http://cbio.mskcc.org/cancergenomics/public-portal/downloads/cbioportal-importer.zip)

# [Portal Properties](portal-properties)

The portal.properties file contains settings required for a properly functioning cBioPortal.  Properties in this file, including database credentials, need to be set according to your local environment.  For more information about properly configuring this file, visit the
[Software Configuration](https://github.com/cBioPortal/cbioportal/wiki/Software%20Configuration) wiki page.  The file is available for download here:

[portal.properties](http://cbio.mskcc.org/cancergenomics/public-portal/downloads/portal.properties)

# [Log4j Properties](log4j-properties)

The log4j.properties file contains settings required for properly logging of messages for both the cBioPortal website and importer tool. For more information about properly configuring this file, visit the [Software Configuration](https://github.com/cBioPortal/cbioportal/wiki/Software%20Configuration) wiki page.  The file is available for download here:

[log4j.properties](http://cbio.mskcc.org/cancergenomics/public-portal/downloads/log4j.properties)

# [MAF Example](maf-example)

The is an example of the file format used to import mutation data into the cBioPortal.  It is derived from the [Mutation Annotation Format](https://wiki.nci.nih.gov/display/TCGA/Mutation+Annotation+Format+%28MAF%29+Specification) created as part of the [TCGA](https://wiki.nci.nih.gov/display/TCGA/TCGA+Home) project.  The example MAF file is available for download here:

[MAF_example.txt](http://cbio.mskcc.org/cancergenomics/public-portal/downloads/MAF_example.txt)

# [Cancer Study Example](cancer-study-example)

This is an example cancer study dataset for use as reference when creating private data files:

[brca-example-study.tar.gz](http://cbio.mskcc.org/cancergenomics/public-portal/downloads/brca-example-study.tar.gz)
