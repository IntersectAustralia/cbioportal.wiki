# Environment Variables

The following environment variable is referenced in this document and is required for successful portal setup:

* `CATALINA_HOME`: points to the home directory of your Apache Tomcat installation.

To make it available to your bash shell, add the following to your `.bash_profile`:

    export CATALINA_HOME=/path/to/tomcat

# Set up the Database Connection Pool

Apache Tomcat provides the database database connection pool to the cBioPortal.  To setup a database connection pool managed by Tomcat, add the following line to `$CATALINA_HOME/conf/context.xml`, where USER, PASSWORD, DRIVER_NAME, LOCALHOST, and DATABASE_NAME are properties that should match your system (note if using the MySQL Connector/J driver described below, the DRIVER_NAME would be com.mysql.jdbc.Driver) :

    <Context>
    <Resource name="jdbc/cbioportal" auth="Container" type="javax.sql.DataSource"
            maxActive="100" maxIdle="30" maxWait="10000"
            username="USER" password="PASSWORD" driverClassName="DRIVER_NAME"
            connectionProperties="zeroDateTimeBehavior=convertToNull;"
            url="jdbc:mysql://LOCALHOST:3306/DATABASE_NAME"/>
    </Context>

# Add the MySQL JDBC Driver to Apache Tomcat

A proper JDBC driver will also need to be accessible by Apache Tomcat.  If using MySQL, the [Connector/J](http://dev.mysql.com/downloads/connector/j/) driver jar file should be placed in `$CATALINA_HOME/lib`.

More information on configuring Apache Tomcat connection pooling can be found [here](http://tomcat.apache.org/tomcat-7.0-doc/jndi-datasource-examples-howto.html).

***We have reports that the Tomcat package that comes with (at least) Ubuntu 14.04 cannot handle the connection pool from resources.  If you are encountering this is, we suggest you download the Tomcat archive from Apache and install from there.***

# Deploy the cBioPortal WAR

A tomcat server is usually started by running the following command:

    $CATALINA_HOME/bin/catalina.sh start

After the tomcat server has been started, to deploy the WAR file, run the following command:

    cp cbioportal.war $CATALINA_HOME/webapps/

After doing this, you can look in the tomcat log file (`$CATALINA_HOME/logs/catalina.out`) to see if the portal has been proper deployed.
