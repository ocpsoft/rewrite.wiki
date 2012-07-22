* Discuss: Why does `Join` implement `ConditionBuilder`? Doesn't make sense to me! (chkal)
* Discuss: Details on how to implement [#60](https://github.com/ocpsoft/rewrite/issues/60) (new `@Join` annotation to replace `@Forward` and `@URLPattern`)
 * `ClassContext` has to be refactored.
 * We need a general API for adding conditions and operations to rules
* Issue [#59](https://github.com/ocpsoft/rewrite/issues/59) has been fixed. Is the API usage correct?
* Discuss: Possible cause for [#67](https://github.com/ocpsoft/rewrite/issues/67).