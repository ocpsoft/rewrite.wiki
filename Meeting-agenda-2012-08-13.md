* chkal - Stuff fixed last week:
  * Handlers now specify weights. PrettyFaces defines common weights in [HandlerConstants](https://github.com/ocpsoft/prettyfaces/blob/master/annotations/src/main/java/org/ocpsoft/prettyfaces/annotation/handlers/HandlerConstants.java). Therefore multiple bindings per class should work now. See [MultipleParametersBean](https://github.com/ocpsoft/prettyfaces/blob/master/annotations/src/test/java/org/ocpsoft/prettyfaces/annotation/basic/convert/MultipleParametersBean.java#L11).
  * `Join.where()` now throws a runtime exception if the parameter is unknown.
  * `@ValidateRegExp` implemented. See [ValidateRegExpBean](https://github.com/ocpsoft/prettyfaces/blob/master/annotations/src/test/java/org/ocpsoft/prettyfaces/annotation/basic/regex/ValidateRegExpBean.java#L11).
* Things to discuss from last week:
  * API naming of OutputBuffer API
  * Where to put the code for PrettyFaces 4.x???