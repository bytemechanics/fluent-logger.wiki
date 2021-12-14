# Issue
In order to configure log4j as underlying logger just add the log4j2 dependencies

# Resolution
1. Add fluent-logger dependency
1. Add log4j dependencies (see: https://logging.apache.org/log4j/1.2/download.html)
   ```xml
   <dependency>
     <groupId>log4j</groupId>
     <artifactId>log4j</artifactId>
     <version>{1.2.X}</version>
   </dependency>
   ```
1. Configure log4j accordingly with documentation https://logging.apache.org/log4j/1.2/manual.html