# Issue
In order to configure log4j2 as underlaying logger just add the log4j2 dependencies

# Resolution
1. Add fluent-logger dependency
1. Add log4j2 dependencies (see: https://logging.apache.org/log4j/2.x/download.html)
   ```xml
   <dependency>
     <groupId>org.apache.logging.log4j</groupId>
     <artifactId>log4j-core</artifactId>
   </dependency>
   <dependency>
      <groupId>org.apache.logging.log4j</groupId>
      <artifactId>log4j-api</artifactId>
   </dependency>
   ```
1. Configure log4j2 accordingly with documentation https://logging.apache.org/log4j/2.x/manual/configuration.html