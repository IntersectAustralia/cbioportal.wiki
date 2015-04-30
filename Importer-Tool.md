* [Introduction](#introduction)
* [Import Cancer Type](#import-cancer-type)

# [Introduction](introduction)

The page describes how to import data into the cBioPortal using Python scripts found in our [scripts](https://github.com/cBioPortal/cbioportal/tree/stable/core/src/main/scripts) directory.  The follow assumptions have been made:

1. The cBioPortal software has been correctly [built from source](https://github.com/cBioPortal/cbioportal/wiki/Building-cBioPortal-from-Source).
2. The MySQL [JDBC driver](https://github.com/cBioPortal/cbioportal/wiki/System%20Requirements#mysql) file is present on your filesystem.
3. The data to import is in the proper [File Format](https://github.com/cBioPortal/cbioportal/wiki/File-Formats).
4. The PORTAL_HOME environment variable has been properly defined as described on the [Software Configuration](https://github.com/cBioPortal/cbioportal/wiki/Software-Configuration#environment-variables) wiki page.

# [Import Cancer Type](import-cancer-type)

The following command is used to import cancer type data:

```
$PORTAL_HOME/core/src/main/scripts/cbioportalImporter.py --jvm-args "-cp /path-to-jdbc-driver/mysql-connector-java-5.1.16.jar:$PORTAL_HOME/core/target/core-1.0-SNAPSHOT.jar" --command import-cancer-type --meta-filename ~/path-to-cancer-type-file/cancer_type.txt
```

The cancer_type.txt file should conform to the file format describe on the [File Formats](https://github.com/cBioPortal/cbioportal/wiki/File%20Formats#cancer-study) wiki page.