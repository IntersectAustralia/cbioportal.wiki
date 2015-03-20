* [Introduction][1]
* [Download and Install MySQL][2]
* [Create a Database and User][3]
* [Download the cBioPortal Database][4]
* [Import the cBioPortal Database][5]
* [Password Authentication][6]
* [Download the Annotation Database][7]
* [Import the Annotation Database][8]
* [Drug-target and Clinical Trial Data Sets][9]

# Introduction

This page describes the steps necessary to setup the cBioPortal database.

# Download and Install MySQL

Download and install MySQL (and respective JDBC driver) for your platform.  See the [System Requirements](https://bitbucket.org/cbio_mskcc/cbioportal.org/wiki/System%20Requirements#markdown-header-mysql) wiki page for more information.

# Create a Database and User

Connect to mysql as root (or any other user with admin privleges and create the database and user that will access the database:

```
#!shell

mysql -u cbio -p
Enter password: 
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 12869
Server version: 5.0.95 Source distribution

Copyright (c) 2000, 2011, Oracle and/or its affiliates. All rights reserved.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> create database cbioportal;
Query OK, 1 row affected (0.00 sec)

mysql> GRANT ALL ON cbioportal.* TO 'cbioportal_user'@'localhost' IDENTIFIED BY 'somepassword';
Query OK, 0 rows affected (0.00 sec)

mysql> flush privileges; Query OK, 0 rows affected (0.06 sec)
```

# Download the cBioPortal Database

A cBioPortal seed database can be found here:

[cbioportal-seed.sql.gz](http://cbio.mskcc.org/cancergenomics/public-portal/downloads/cbioportal-seed.sql.gz)

After download, this file can be unzipped by entering the following command:

```
#!shell
gunzip cbioportal-seed.sql.gz
```

# Import the cBioPortal Database

```
#!shell

user@host$ mysql --user=cbioportal_user --password=somepassword cbioportal  < cbioportal-seed.sql
```

# Password Authentication

This step is only required if you intend on running an instance of the portal that supports password authentication.

Two tables need to be populate in order to support password authentication.

USERS:

This table contains all the users that have access to the instance of the portal.  The table requires a user email address, name, and integer flag indicating if the account is enabled.

```
mysql> describe users;
+---------+--------------+------+-----+---------+-------+
| Field   | Type         | Null | Key | Default | Extra |
+---------+--------------+------+-----+---------+-------+
| EMAIL   | varchar(128) | NO   | PRI | NULL    |       |
| NAME    | varchar(255) | NO   |     | NULL    |       |
| ENABLED | tinyint(1)   | NO   |     | NULL    |       |
+---------+--------------+------+-----+---------+-------+
3 rows in set (0.00 sec)
```

An example entry would be:

```
mysql> select * from users where email = "john.smith@gmail.com";
+--------------------------+----------------+---------+
| EMAIL                    | NAME           | ENABLED |
+--------------------------+----------------+---------+
| john.smith@gmail.com     | John Smith     |       1 | 
+--------------------------+----------------+---------+
1 row in set (0.00 sec)
```

The cbioPortal password authentication system utilizes the OpenID authentication standard.  We currently support OpenID and Gmail email addresses only.  Note, if the ENABLED value is set to 0, the user will not be able to login to the portal.

AUTHORITIES:

This table contains the access rights that each user known to the portal owns.  The table requires a user email address and an authority granted to the user.

```
mysql> describe authorities;
+-----------+--------------+------+-----+---------+-------+
| Field     | Type         | Null | Key | Default | Extra |
+-----------+--------------+------+-----+---------+-------+
| EMAIL     | varchar(128) | NO   |     | NULL    |       | 
| AUTHORITY | varchar(50)  | NO   |     | NULL    |       | 
+-----------+--------------+------+-----+---------+-------+
2 rows in set (0.00 sec)
```

Some example entries would be:

```
mysql> select * from authorities where email = "john.smith@gmail.com";
+--------------------------+---------------------------+
| EMAIL                    | AUTHORITY                 |
+--------------------------+---------------------------+
| john.smith@gmail.com     | cbioportal:CANCER_STUDY_1 | 
| john.smith@gmail.com     | cbioportal:CANCER_STUDY_2 | 
| john.smith@gmail.com     | cbioportal:CANCER_STUDY_3 | 
+--------------------------+---------------------------+
5 rows in set (0.00 sec)
```
The value in the EMAIL column should be the same email address contained in the USER table.  The value in the AUTHORITY column is made of two parts.  The first part is the name of the portal instance that the right applies.  This name should also match the app.name property found in the [portal.properties](https://bitbucket.org/cbio_mskcc/cbioportal.org/wiki/Software%20Configuration#markdown-header-portal-properties) file.  Following a colon delimiter, the second part is the [cancer_study_identifier](https://bitbucket.org/cbio_mskcc/cbioportal.org/wiki/File%20Formats#markdown-header-cancer-study) of the cancer study this user has rights to access.  **The cancer_study_identifier entered in this column should be entered in capital letters**.  If the user has rights to all available cancer studies, a single entry with the keyword "ALL" is sufficient:
```
mysql> select * from authorities where email = "john.smith@gmail.com";
+--------------------------+---------------------------+
| EMAIL                    | AUTHORITY                 |
+--------------------------+---------------------------+
| john.smith@gmail.com     | cbioportal:ALL            |  
+--------------------------+---------------------------+
1 rows in set (0.00 sec)
```


# Download the Annotation Database

This is an optional step.

If you would like to provide additional annotations to your [mutation data](https://bitbucket.org/cbio_mskcc/cbioportal.org/wiki/File%20Formats#markdown-header-mutation-data) using our [Importer Tool](https://bitbucket.org/cbio_mskcc/cbioportal.org/wiki/Importer%20Tool), a snapshot of our annotation database needs to be downloaded and installed. The latest version of our annotation database can be found here: 

[annotation.sql.gz](http://cbio.mskcc.org/cancergenomics/public-portal/downloads/annotation.sql.gz)

After download, this file can be unzipped by entering the following command:

```
#!shell
gunzip annotation.sql.gz
```

As with the cBioPortal seed database, a database needs to be created using the MySQL console into which the annotation data will be imported:

```
#!shell

mysql -u cbio -p
Enter password: 
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 12869
Server version: 5.0.95 Source distribution

Copyright (c) 2000, 2011, Oracle and/or its affiliates. All rights reserved.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> create database annotation;
Query OK, 1 row affected (0.00 sec)

mysql> GRANT ALL ON annotation.* TO 'cbioportal_user'@'localhost' IDENTIFIED BY 'somepassword';
Query OK, 0 rows affected (0.00 sec)

mysql> flush privileges; Query OK, 0 rows affected (0.06 sec)
```

# Import the Annotation Database

This is an optional step.

```
#!shell

user@host$ mysql --user=cbioportal_user --password=somepassword annotation < annotation.sql
```

# Drug-target and Clinical Trial Data
Due to data provider specific restrictions on data re-distribution, the database setup, as outlined above, will lack some of the drug-gene relationships from specific data-resources and also the whole clinical trial information. If you would like to obtain the complete the data sets from these resources, we encourage you to take advantage of [PiHelper](http://bitbucket.org/armish/pihelper) for aggregating drug-target associations and [NCI's Data Dissemination Program](http://www.cancer.gov/cancertopics/pdq/cancerdatabase), PDQ, for clinical trials data; and use the corresponding data importers, `importPiHelperData.sh` and `importClinicalTrialData.pl`, that are distributed as part of cBioPortal.


[1]: Database%20Setup#markdown-header-introduction
[2]: Database%20Setup#markdown-header-download-and-install-mysql
[3]: Database%20Setup#markdown-header-create-a-database-and-user
[4]: Database%20Setup#markdown-header-download-the-cbioportal-database
[5]: Database%20Setup#markdown-header-import-the-cbioportal-database
[6]: Database%20Setup#markdown-header-password-authentication
[7]: Database%20Setup#markdown-header-download-the-annotation-database
[8]: Database%20Setup#markdown-header-import-the-annotation-database
[9]: Database%20Setup#markdown-header-drug-target-and-clinical-trial-data