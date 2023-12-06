

# Facade
An `ErgoFacade` is an immutable object that defines an Ergo environment. The standard Ergo environment is provided by `ErgoFacade.Standard`.

The Facade exposes builders and utility methods to:
- Configure the [Parser](#Parser)
  - By adding Abstract Parsers (`AddAbstractParser`, `AddParsersByReflection`)
- Configure the [Interpreter](#Interpreter)
  - By adding libraries (`AddLibrary`, `AddLibrariesByReflection`) 
- Configure the [Shell](#Shell)
  - By adding Shell Commands (`AddCommand`, `AddCommandsByReflection`)
  - By routing its I/O streams (`SetInput`, `SetOutput`, `SetError`)
- Configure the [Virtual Machine](#Virtual-Machine)
  - By routing its I/O streams (`SetInput`, `SetOutput`, `SetError`)

# Parser

Parsing is implemented by the class `ErgoParser`, a monadic top-down parser which handles all of the primitive types and exposes helpers to handle [Abstract Terms](#Abstract-Terms). The parser is built on top of the `ErgoLexer` and supports unicode streams.

The parser is most commonly accessed through the [InterpreterScope](#Interpreter-Scope), which exposes a `Parse<T>` method. This is because the parser needs to be aware of any user-defined operators that were declared in the current module and in its import tree.

The parser is also managed internally by the [Interpreter](#Interpreter) as it loads modules from disk.

## Abstract Terms

_(See also: [Abstract Terms](https://github.com/G3Kappa/Ergo/wiki/Abstract-Terms))_

Abstract Terms are custom Ergo objects specified and implemented in C# and bundled with their own `AbstractTermParser`s. 

Abstract Terms implement the `ITerm` interface through the `AbstractTerm` base class, overriding standard behavior like unification and substitution and enabling the efficient representation of types such as `List`s, `Tuple`s, `Set`s and `Dict`s. 

# Interpreter

The `ErgoInterpreter` is primarily responsible for loading modules from disk and creating an `InterpreterScope`, an important structure that represents the current module tree and encapsulates [error-handling](#Exceptions) and [event-forwarding](#Events) logic.

Loading a module is divided in two steps: first, the [Directives](Interpreter-Directives) are parsed and executed. This includes operator declarations and module imports. Then, the module is parsed and its knowledge base is populated. At this point, a `ModuleLoadedEvent` is raised, notifying all the libraries that are visible from the current scope. 

For example, the `Tabling` library defines a `tabled/1` directive and responds to the `ModuleLoadedEvent` (among others). By using the directive to mark specific predicates, it is then possible to transform those predicates at a later point (in this case, as soon as they are loaded).

## Exceptions

Exceptions are handled by the `ExceptionHandler` which is configured at the `InterpreterScope` level. In a standard shell environment, the exception handler will print all exceptions to the console. It is also possible to configure an exception handler that filters and logs or rethrows any caught exception, depending on the circumstances.

The ExceptionHandler needs to be explicitly referenced when performing an action that might throw. It exposes methods like `Try` and `TryGet<T>` that can be used to encapsulate the relevant snippets.

## Libraries

### Interpreter Directives

### Built-Ins

### Events

# Virtual Machine

Ergo runs on a high-level virtual machine that executes `Op`s -- C# delegates.

## Compilation

# Shell
