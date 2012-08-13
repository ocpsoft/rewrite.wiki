* chkal - Stuff fixed last week:
  * Handlers now specify weights. PrettyFaces defines common weights in [HandlerConstants](https://github.com/ocpsoft/prettyfaces/blob/master/annotations/src/main/java/org/ocpsoft/prettyfaces/annotation/handlers/HandlerConstants.java). Therefore multiple bindings per class should work now. See [MultipleParametersBean](https://github.com/ocpsoft/prettyfaces/blob/master/annotations/src/test/java/org/ocpsoft/prettyfaces/annotation/basic/convert/MultipleParametersBean.java#L11).
  * `Join.where()` now throws a runtime exception if the parameter is unknown.
  * `@ValidateRegExp` implemented. See [ValidateRegExpBean](https://github.com/ocpsoft/prettyfaces/blob/master/annotations/src/test/java/org/ocpsoft/prettyfaces/annotation/basic/regex/ValidateRegExpBean.java#L11).
* Discuss: Use `Context.put()` to store stuff in the `ClassContext/FieldContext/MethodContext`. Good or bad?
  * Usage example: [ParameterBindingHandler](https://github.com/ocpsoft/prettyfaces/blob/master/annotations/src/main/java/org/ocpsoft/prettyfaces/annotation/handlers/ParameterBindingHandler.java#L112).
  * Alternative: getters/setters in the context objects: [FieldContext](https://github.com/ocpsoft/rewrite/blob/master/config-annotations-api/src/main/java/org/ocpsoft/rewrite/annotation/api/FieldContext.java#L26), [MethodContext](https://github.com/ocpsoft/rewrite/blob/master/config-annotations-api/src/main/java/org/ocpsoft/rewrite/annotation/api/MethodContext.java#L26).
* Things to discuss from last week:
  * API naming of OutputBuffer API
  * Where to put the code for PrettyFaces 4.x???


Notes & Actions:
================
Things we agreed or partially agreed on:

  * Rename @URLAction to @Invoke or @RequestAction?
  * Consider AnnotationHandler design patterns filter chain?
  * OutputBuffer will become a Filter-style pattern (with chain.continue() or similar)
  * Rename @URLPattern to @PathPattern?
  * Rename @ValidateRegExp to @Matches
  * Remove set/getBindingBuilder() and use get/put from XxContext arguments

* For next time:
  * Need to discuss Action / PhaseAction handler chaining / delegating / overriding / extending.