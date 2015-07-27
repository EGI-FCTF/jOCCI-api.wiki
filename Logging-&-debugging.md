Both **jOCCI-api** and [jOCCI-core](https://github.com/EGI-FCTF/jOCCI-core) are using [SLF4J](http://www.slf4j.org/) as their logging facility.

To enable debugging (or any kind of logging for that matter) in a project that is using either **jOCCI-api** or **jOCCI-core**, few things has to be done:
* SLF4J API and logger implementation has to be added to project as dependency
* selected logger implementation has to be configured to start logging

## SLF4J API

SLF4J API dependency can be added to project's pom.xml in this form:
```xml
<dependency>
  <groupId>org.slf4j</groupId>
  <artifactId>slf4j-api</artifactId>
  <version>1.7.12</version>
</dependency>
```

## SLF4J logger implementation
One of the most popular logging implementation in Java is [Log4j](http://logging.apache.org/log4j/1.2/).
To use it with SLF4J dependency on _slf4j-log4j12_ library has to be added to the project:
```xml
<dependency>
  <groupId>org.slf4j</groupId>
  <artifactId>slf4j-log4j12</artifactId>
  <version>1.7.12</version>
</dependency>
```
Of course SLF4J can be used with any other supported logging implementation.

## Log4j configuration

To configure Log4j _log4j.properties_ file has to be added to the project's resource directory (usually _\<project\_root\_directory\>/src/main/resources/log4j.properties_). _log4j.properties_ file specifies what level, where and how should log messages appear.

Example of _log4j.properties_ file for debugging:
```
# Root logger option
log4j.rootLogger=DEBUG, stdout
 
# Redirect log messages to console
log4j.appender.stdout=org.apache.log4j.ConsoleAppender
log4j.appender.stdout.Target=System.out
log4j.appender.stdout.layout=org.apache.log4j.PatternLayout
log4j.appender.stdout.layout.ConversionPattern=%d{yyyy-MM-dd HH:mm:ss} %-5p %c{1}:%L - %m%n
```
For mor information on how to configure Log4j read following sources:  
[https://logging.apache.org/log4j/1.2/manual.html](https://logging.apache.org/log4j/1.2/manual.html)  
[http://www.mkyong.com/logging/log4j-log4j-properties-examples/](http://www.mkyong.com/logging/log4j-log4j-properties-examples/)  
[https://docs.oracle.com/cd/E29578_01/webhelp/cas_webcrawler/src/cwcg_config_log4j_file.html](https://docs.oracle.com/cd/E29578_01/webhelp/cas_webcrawler/src/cwcg_config_log4j_file.html)  
[http://www.tutorialspoint.com/log4j/log4j_configuration.htm](http://www.tutorialspoint.com/log4j/log4j_configuration.htm)