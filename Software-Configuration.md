### [Database Settings (credentials and location to your local database):](database-settings)

```
db.user=
db.password=
db.host=localhost
db.portal_db_name=
db.driver=[this is the name of your JDBC driver, e.g., com.mysql.jdbc.Driver]
db.connection_string=jdbc:mysql://localhost/
db.tomcat_resource_name=jdbc/cbioportal
```
db.tomcat_resource_name is required in order to work with the tomcat database connection pool (see below) and should have the default value jdbc/cbioportal in order to work correctly with the your WAR file.

### [Segment File URL:](segment-file-url)

This is a root URL to where segment files can be found.  This is used when you want to provide segment file viewing via external tools such as [IGV](http://www.broadinstitute.org/igv/).

```
segfile.url=
```

### [Bitly API Username and Key](bitly)

The following properties are used to provide shortened bookmarks to the cBioPortal:

```
bitly.user=
bitly.api_key=
```

### [Google Analytics](google-analytics)

If you so desire, the following property is used to track your site's usage via google analytics.
```
google_analytics_profile_id
```

### [Password Authentication](password-authentication)

The portal supports password authentication via Google+.  To active password authentication, then the following properties are required:
```
app.name=
authenticate=googleplus
authorization=true
```
app.name should be set to the name of the portal instance referenced in the "AUTHORITY" column of the "AUTHORITIES" table.  See the [Password Authentication](https://github.com/cBioPortal/cbioportal/wiki/Database%20Setup#markdown-header-password-authentication) section of the cBioPortal database setup for more information.

