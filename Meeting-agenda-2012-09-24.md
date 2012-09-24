## **Agenda**

* State of performance improvements?
* New @Convert SPI
  * https://github.com/ocpsoft/rewrite/blob/master/config-annotations/src/main/java/org/ocpsoft/rewrite/annotation/spi/ConverterProvider.java
* Broken links on web page: 
  * http://ocpsoft.org/support/prettyfaces-users/can-not-download-prettyfaces-333-jar-file

## **Pending tasks for releasing 2.0**

* Agree on annotation names as we cannot change them easily afterwards
  * Rename @ParameterBinding -> @Binding -> @Parameter?
  * Rename @MappingId -> @RuleId
* Immutability of Rewrite?
* How to handle query parameters in annotation API?
* Transformer API module naming issue. Idea:
  * rewrite-transform-less -> rewrite-transform-js
  * rewrite-transform-markup -> rewrite-transform-ruby
  * rewrite-transform-minify -> keep OR: rewrite-transform-yui
