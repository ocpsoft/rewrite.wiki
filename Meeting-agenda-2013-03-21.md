Agenda for the API review meeting.

# API Review

* Transform API
  * Remove `Transform.with(Class<? extends Transformer>)`?
    * Transformers currently don't have static factory methods. But they should, right?
    * Transformers should be configurable in a fluent way just like conditions and operations.
  * Is the chaining OK this way: `Transform.with( Sass.transformer() ).and( ... )`

# Other stuff

* Publishing of Javadocs
  * Changes in pom already done. Is it OK this way? 
    * See: https://github.com/ocpsoft/rewrite/commit/79c796829780aef7aa7da7c424e4932c61f9726c
* Documentation? :)