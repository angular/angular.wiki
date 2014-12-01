# Building a `HelloWorld` application in Angular2.

*Goal*: To understand the basic parts needed to bootstrap an Angular2 application.

## Overview

Angular2 basic philosophy is that applications are built up from [[Component|guide/Component]]s. Angular2 application is just a top level [[Component|guide/Component]] with the associated [[Template|guide/Template]].

## Component

A [[Component|guide/Component]] consists of:
- Class representing the [[Component|guide/Component]].
- An annotation which describes/configures the component.
- An associated [[Template|guide/Template]] for the component.

The component is instantiated by the [[Dependency Injection|guide/DI]] framework. The component instance is than used as the evaluation context for the template.

NOTE: The below syntax is in AtScript, but there are equivalent ES5, ES6, TypeScript, CoffeeScript and Dart syntaxes. Angular2 has no preference to which language should be used by the developer.

```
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