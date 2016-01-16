Some ideas and planning for further releases:

## Rewrite 4.0.0

* Drop Java 6 support
* Remove old integration test profiles (tomcat, jetty)
* ...

## Rewrite 4.1

* Remove custom annotation scanning code and use a shaded version of [reflections](https://github.com/ronmamo/reflections). This should work better in certain class loading scenarios (Spring Boot, jetty-maven-plugin, etc)  
* ...