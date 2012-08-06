* [#62](https://github.com/ocpsoft/rewrite/issues/62) is implemented (@BeforePhase and @AfterPhase)
* New `@Join` annotation has been added [#60](https://github.com/ocpsoft/rewrite/issues/60).
* New `@Hostname` annotation for creating `Domain.matches(..)` rules. See [MultipleParametersTest](https://github.com/ocpsoft/prettyfaces/blob/master/annotations/src/test/java/org/ocpsoft/prettyfaces/annotation/basic/convert/MultipleParametersBean.java).
* Seems like `Join.where("something")` doesn't fail with an exception like expected. We need this for [AddBindingVisitor](https://github.com/ocpsoft/prettyfaces/blob/master/annotations/src/main/java/org/ocpsoft/prettyfaces/annotation/handlers/ParameterBindingHandler.java#L97). [MultipleParametersTest](https://github.com/ocpsoft/prettyfaces/blob/master/annotations/src/test/java/org/ocpsoft/prettyfaces/annotation/basic/convert/MultipleParametersBean.java) fails.
* Discuss: Buffering API naming.
* 