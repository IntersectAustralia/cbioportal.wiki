To connect to the cBioPortal database you will need to access the server that is hosting the application and then connect to MySQL as the cbioportal database user. Upon connecting to the database you will be able to execute SQL statements.

# Accessing the sever

To access the server you will need to ssh into it as the "devel" user, providing the appropriate password or SSH key if required.

For example, to access a cbioportal server as the devel user using a SSH key the following command would be run:
```
$ ssh devel@cbioportal.domain.com -i ~/.ssh/server-ssh-key
```
Or to access a cbioportal server as the devel user using a password the following command would be run and the password entered when prompted:
```
$ ssh devel@cbioportal.domain.com
```

# Executing SQL statements

Once logged into the server, you will need to connect to MySQL from the command line. To connect to MySQL as the cbioportal database user "cbio_user" run the following command: 
```
$ mysql -u cbio_user -p
```

When prompted for a password enter the password "cbio_user" for the cbioportal database user.

Once connected to MySQL you should see a different terminal prompt "MariaDB [(none)]> " from which you can execute SQL statements from. For simplicity this documentation will refer to the terminal prompt as "mysql>".

To select the cbioportal database for use, execute the following statement:
```
MariaDB [(none)]>use cbioportal;
```
Upon selecting the database you should see the terminal prompt change to:
```
MariaDB [(cbioportal)]>
```

To exit MySQL at any time and return to the command line, the following command can be run:
```
MariaDB [(cbioportal)]> quit
```