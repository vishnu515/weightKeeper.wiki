# Using hsqldb

1. Include hsqldb in pom.

        <dependency>
            <groupId>org.hsqldb</groupId>
            <artifactId>hsqldb</artifactId>
            <version>2.4.0</version>
        </dependency>

2. Use [Hsqldb Database Manager](http://hsqldb.org/doc/2.0/util-guide/dbm-chapt.html) to create your database and tables. use a file url to create /tmp/testdb.

3. User is
     * Connection c = DriverManager.getConnection("jdbc:hsqldb:file:///tmp/testdb", "SA", "");
     * Use sql with the connection
     * close the connection
