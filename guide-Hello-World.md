# Building a `HelloWorld` application in Angular2.

*Goal*: To understand the basic parts needed to bootstrap an Angular2 application.

## Overview

Angular2 basic philosophy is that applications are built up from [[Component|guide/Component]]s. Angular2 application is just a top level [[Component|guide/Directive#Component]] with the associated [[Template|guide/Template]].

## Component

A [[Component|guide/Directive#Component]] consists of:
- Class representing the [[Component|guide/Directive#Component]].
- An annotation which describes/configures the component.
- An associated [[Template|guide/Template]] for the component.

The component is instantiated by the [[Dependency Injection|guide/DI]] framework. The component instance is than used as the evaluation context for the template.

**NOTE:** The below syntax is in AtScript, but there are equivalent ES5, ES6, TypeScript, CoffeeScript and Dart syntaxes. Angular2 has no preference to which language should be used by the developer.

```js
// ES6 imports 
import {bootstrap, Component, Decorator, TemplateConfig} from 'angular';

// Angular2 component definition in form of an annotation.
@Component({
  selector: 'greeter',
  template: { url: 'greeter.html' }, 
})
class Greeter {
  name:string;

  constructor() {
    this.name = "World";
  }
}
```

Here is an associated `greeter.html` template:
```
Hello {{greeter}}!
```

Here is an associated `index.html` used to bootstrap the application.
```html
<!doctype html>
<html>
  <title>Hello World</title>
<body>
  <greeter>
    Loading...
  </greeter>

  <script src="angular.js"></script>
  <script src="greeter.js"></script>
  <script>
    bootstrap(Greeter);
  </script>
</body>
</html>
```

**NOTE:** The above is a bit of oversimplification since we don't yet have the bootstrapping streamlined. 

## Bootstrapping Process

1. `bootstrap(Greeter)` kicks things off.
1. `Greeter` annotation has selector `greeter` which is used to match the `<greeter>` element.
1. `Greeter` refers to the `greeter.html` template which is feed into the compiler.
1. After compilation the `<greeter>` element gets a Shadow DOM with the `greeter.html` as the View.