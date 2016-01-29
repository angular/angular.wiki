Performance for the hot code path is important in Angular v2.

* We have to be fast
* We have to use little memory (extra important on mobile)

For this reason we are collecting common constructs which we know do not perform well.
[Perf constructs spreadsheet](http://goo.gl/LyIvQu)

# What is performance sensitive

* HTML Compiler
* Dependency Injection
* Change Detection: `WatchGroup`, `Record`
* View creation: `View`, `ViewFactory`, `DirectiveInjector`

**NOTE**: If your code is not perf sensitive, then by all means go and use these constructs. Readability and maintainability is an important criteria for most of the code. But when every microsecond counts, stick to these techniques. 


# `.forEach()`

Using `.forEach()` is fine most of the time. But in performance sensitive code it creates issues. It is about 10 times slower than a normal `for`-loop and therefore it should not be used in performance sensitive places.

In addition the `.forEach()` takes a closure which requires allocating of memory which creates GC pressure. The closure may also create polymorphic call site (see below).


# Closures

Try to keep them to a minimum in hot code paths.
* They create GC pressure.
* They may result in polymorphic call site (see below).


# Polymorphic vs Monomorphic Call sites

Calling `fn()` may be fast or slow depending whether the `fn` variable is polymorphic (changes over time) or monomorphic (always the same). The difference can be 4x in speed. Monomorphic sites can be inlined, where as polymorphic sites prevent inline and may even cause de-optimization of your code. In general stick to classes with instance method, and avoid polymorphism for code sensitive paths such as change-detection and dependency injection.


# Named argument

Named arguments are slower than positional arguments because they require creation of intermediary object. In addition this object creates GC pressure. For internal hot code paths we should stay away from named arguments. We should reserved named arguments for external user facing API (or non hot code path code only).

# Default arguments

```
instantiateDirectives(lightDomAppInjector:Injector = null)
``` 

gets transpiled into:

```
instantiateDirectives: function() {
  var lightDomAppInjector = arguments[0] !== (void 0) ? arguments[0] : null;
  ...
}
```

This prevents Chrome from optimizing the method and shows up in the CPU profile as non optimized method with the mark "Not optimized: Optimized too many times".

# DOM.childNodes

Use `node.firstChild` and `node.nextSibling` over `node.childNodes` to iterate over children of the DOM. http://jsperf.com/nextsibling-vs-childnodes