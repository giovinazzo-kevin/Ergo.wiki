# Ease of Extensibility

Ergo should be easy to extend, modify, tweak or adapt to any use case.  
It should achieve this by being highly modular and by having a flexible syntax.  
Its internals should be readily accessible and easy to configure from a single entry point.  
It should be compatible with Dependency Inversion principles if not directly implementing them.  
All aspects of the language should be open to modification by the final user, who is assumed to know best.

# Runtime Efficiency

Predicates should always be heavily optimized.  
The bulk of computation should be done as early as possible, ideally before runtime.  
If something _needs_ to happen at runtime, then it _needs_ to be extensively profiled and optimized.  
Elegance should be sacrificed for performance when the gains are nontrivial.

# Painless Debugging

(TODO; debugging is painful at the moment)
