# Environment Variables

The following environment variable is referenced in this document and is required for successful portal setup:

* `CATALINA_HOME`: points to the home directory of your Apache Tomcat installation.

To make it available to your bash shell, add the following to your `.bash_profile`:

    export CATALINA_HOME=/path/to/tomcat

# Adding PORTAL_HOME to Tomcat

The `PORTAL_HOME` environment variable needs to be available to the `cbioportal.war` file which runs within the Tomcat server. To make it available to Tomcat, edit your Tomcat startup file (typically `$CATALINA_HOME/bin/catalina.sh`) and add the following line anywhere within this file (we typically add it near the `JAVA_OPTS` statements):

    export PORTAL_HOME="/path/to/properties"

#### Frequent Pitfall

If you have placed your properties in the default location, e.g. `src/main/resources`, your `PORTAL_HOME` must point to this exact directory.  For example:

    export PORTAL_HOME="/Users/ecerami/dev/cbioportal/src/main/resources"

# Set up the Database Connection Pool

Apache Tomcat provides the database database connection pool to the cBioPortal.  To setup a database connection pool managed by Tomcat, add the following line to `$CATALINA_HOME/conf/context.xml`, making sure that the properties match your system (note if using the MySQL Connector/J driver described below, the DRIVER_NAME would be com.mysql.jdbc.Driver) :

     <Context>
         ...
         <Resource name="jdbc/cbioportal" auth="Container" type="javax.sql.DataSource"
            maxActive="100" maxIdle="30" maxWait="10000"
            username="cbio_user" password="somepassword" driverClassName="com.mysql.jdbc.Driver"
            connectionProperties="zeroDateTimeBehavior=convertToNull;"
            url="jdbc:mysql://localhost:3306/cbioportal"/>
    ...
    </Context>

# Deploy the cBioPortal WAR

A tomcat server is usually started by running the following command:

    $CATALINA_HOME/bin/catalina.sh start

After the tomcat server has been started, to deploy the WAR file, run the following command:

    cp portal/target/cbioportal.war $CATALINA_HOME/webapps/

After doing this, you can look in the tomcat log file (`$CATALINA_HOME/logs/catalina.out`) to see if the portal has been proper deployed.  You should see something like:

    INFO: Deployment of web application archive /Users/ecerami/libraries/apache-tomcat-7.0.59/webapps/cbioportal.war has finished in 13,009 ms

# Verify the Web Application

Lastly, open a browser and go to:  

[http://localhost:8080/cbioportal/](http://localhost:8080/cbioportal/)

# Important

Each time you add new data or modify any code, you must redeploy the WAR file.

# Developer Tip

If you are actively developing for cBioPortal, you may notice OutOfMemory issues after you re-deploy your WAR file a few times.  Best option for dealing with this is increase your PermGen space settings.

To do so, create a file:  `$CATALINA_HOME/setenv.sh`, and add the following line:

    export CATALINA_OPTS="$CATALINA_OPTS -XX:MaxPermSize=256m"
