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

# Deploy the cBioPortal WAR

A tomcat server is usually started by running the following command:

    $CATALINA_HOME/bin/catalina.sh start

After the tomcat server has been started, to deploy the WAR file, run the following command:

    cp cbioportal.war $CATALINA_HOME/webapps/

After doing this, you can look in the tomcat log file (`$CATALINA_HOME/logs/catalina.out`) to see if the portal has been proper deployed.
