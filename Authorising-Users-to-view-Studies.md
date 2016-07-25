**Note:** To execute any of the commands listed below you will need to access the server and connect to the database as the cBioPortal user. For instructions on how to perform this see the page [[Connecting to the Database]].

## Authorities Table

The authorities table contains the list of cancer studies that each user is authorized to view. The table requires a user email address and an authority (e.g. cancer study) granted to the user. The following snippet shows how the authorities table has been defined.
```
mysql> DESCRIBE cbioportal.authorities;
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
mysql> SELECT * FROM cbioportal.authorities WHERE email = 'john.smith@gmail.com';
+--------------------------+---------------------------+
| EMAIL                    | AUTHORITY                 |
+--------------------------+---------------------------+
| john.smith@gmail.com     | cbioportal:CANCER_STUDY_1 | 
| john.smith@gmail.com     | cbioportal:CANCER_STUDY_2 | 
| john.smith@gmail.com     | cbioportal:CANCER_STUDY_3 | 
+--------------------------+---------------------------+
5 rows in set (0.00 sec)
```

### Inserting an authorisation

To insert a new authorisation into the cbioportal database you will need to provide the email address of the user to authorise and the cancer study identifier of the cancer study the user will have rights to access. 

The value specified in the EMAIL attribute must be the same email address contained in the USER table.
The value specified in the AUTHORITY column is made of two parts:
  - The first part is the name of the portal instance, which is "cbioportal".
  - Following a colon delimiter, the second part is the cancer_study_identifier of the cancer study this user has rights to access. If the user has rights to all available cancer studies, a single entry with the keyword "ALL" is sufficient.

Important Note: The cancer study identifier must be specified in UPPER CASE, regardless of how it is stored in the cancer_study table.

For example, the following statement authorises the user with the specified email to view the study 'cancer_study_1'.
```
mysql> INSERT INTO cbioportal.authorities (EMAIL, AUTHORITY) VALUES ('john.smith@gmail.com', 'cbioportal:CANCER_STUDY_1');
```

A user can also be authorised to view multiple studies in a single statement.
```
mysql>  INSERT INTO cbioportal.authorities (EMAIL, AUTHORITY) 
        VALUES  ('john.smith@gmail.com', 'cbioportal:CANCER_STUDY_1'),
                ('john.smith@gmail.com', 'cbioportal:CANCER_STUDY_2'),
                ('john.smith@gmail.com', 'cbioportal:CANCER_STUDY_3');
```

Similarly multiple users can be authorised to view the same study in a single statement.
```
mysql>  INSERT INTO cbioportal.authorities (EMAIL, AUTHORITY) 
        VALUES  ('fred.smith@gmail.com', 'cbioportal:CANCER_STUDY_1'),
                ('jane.smith@gmail.com', 'cbioportal:CANCER_STUDY_1');
```

The identifier of the cancer study should be known before-hand as it would need to be specified when importing a cancer study into cBioPortal. If it is not known, you can view the cancer study details (including the cancer study identifier) of all the cancer studies within the system with the following statement.
```
mysql> SELECT * FROM cbioportal.cancer_study;
+-----------------+-------------------------+-------------------+-----------------+-------------+-----------------+--------+----------+----------+-----------------------+--------+
| CANCER_STUDY_ID | CANCER_STUDY_IDENTIFIER | TYPE_OF_CANCER_ID | NAME            | SHORT_NAME  | DESCRIPTION     | PUBLIC | PMID     | CITATION | GROUPS                | STATUS |
+-----------------+-------------------------+-------------------+-----------------+-------------+-----------------+--------+----------+----------+-----------------------+--------+
|               1 | cancer_study_1          | brca              | Cancer study 1  | BRCA (TCGA) | Cancer study 1  |      1 | 23000897 | The Hyve | SU2C-PI3K;PUBLIC;GDAC |      1 |
|               2 | cancer_study_2          | brca              | Cancer study 2  | BRCA (TCGA) | Cancer study 2  |      1 | 23000897 | The Hyve | SU2C-PI3K;PUBLIC;GDAC |      1 |
|               3 | cancer_study_3          | brca              | Cancer study 3  | BRCA (TCGA) | Cancer study 3  |      1 | 23000897 | The Hyve | SU2C-PI3K;PUBLIC;GDAC |      1 |
+-----------------+-------------------------+-------------------+-----------------+-------------+-----------------+--------+----------+----------+-----------------------+--------+
3 rows in set (0.00 sec)
```

You can also constrain the cancer studies selected based on some condition. For example, the following statement only selects cancer studies whose name is "Cancer study 1".
```
mysql> SELECT * FROM cbioportal.cancer_study WHERE name = 'Cancer study 1';
+-----------------+-------------------------+-------------------+-----------------+-------------+-----------------+--------+----------+----------+-----------------------+--------+
| CANCER_STUDY_ID | CANCER_STUDY_IDENTIFIER | TYPE_OF_CANCER_ID | NAME            | SHORT_NAME  | DESCRIPTION     | PUBLIC | PMID     | CITATION | GROUPS                | STATUS |
+-----------------+-------------------------+-------------------+-----------------+-------------+-----------------+--------+----------+----------+-----------------------+--------+
|               1 | cancer_study_1          | brca              | Cancer study 1  | BRCA (TCGA) | Cancer study 1  |      1 | 23000897 | The Hyve | SU2C-PI3K;PUBLIC;GDAC |      1 |
+-----------------+-------------------------+-------------------+-----------------+-------------+-----------------+--------+----------+----------+-----------------------+--------+
1 rows in set (0.00 sec)
```

### Removing an authorisation

An existing authorisation can be removed from the authorities table in the scenario where a user is no longer authorised to view a cancer study.

When removing an authorisation you should specifiy both the user email and the authority. For example, the following statement removes an authorisation such that the user with the specified email is no longer authorised to view the study 'Cancer study 1'.
```
mysql> DELETE FROM cbioportal.authorities WHERE email = 'john.smith@gmail.com' AND authority = 'cbioportal:CANCER_STUDY_1';
```
Note, removing an authorisation permanently removes it from the database. 

If the email is not specified then the statement will remove all authorisations for the specified study. For example,
```
mysql> DELETE FROM cbioportal.authorities WHERE authority = 'cbioportal:CANCER_STUDY_1';
```

If the authority is not specified then the statement will remove all authorisations for the specified user. For example,
```
mysql> DELETE FROM cbioportal.authorities WHERE email = 'john.smith@gmail.com';
```

If both the email and the authority are not specified then the statement will remove all authorisations. For example,
```
mysql> DELETE FROM cbioportal.authorities;
```