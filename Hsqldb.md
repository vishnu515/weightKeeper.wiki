# Using hsqldb

1. Include hsqldb in pom.

        <dependency>
            <groupId>org.hsqldb</groupId>
            <artifactId>hsqldb</artifactId>
            <version>2.4.0</version>
        </dependency>

2. User is
     * Connection c = DriverManager.getConnection("jdbc:hsqldb:file:testdb", "SA", "");
     * Use sql with the connection
     * close the connection
