
## [Compiling the Code](software-configuration)

You can compile the cBioPortal source code with the following maven command:

```
mvn -DskipTests clean install
```

After this command completes, you will find a cbioportal.war file suitable for Apache Tomcat deployment in `$PORTAL_HOME/portal/target/`.  In addition, you will find `core-1.0-SNAPSHOT.java` in `$PORTAL_HOME/core/target/`, which is required when using our [Importer Tool](https://github.com/cBioPortal/cbioportal/wiki/Importer-Tool) to import study data. 