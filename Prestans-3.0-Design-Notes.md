A Python 3 compatible ground up implementation of all features identified in Prestans 2.0. 

- testsuite implementation for all components of the framework
- separation of parser and attribute filter packages from types
- formal implementation of blueprint (ways implemented as a dictionary, change this to a formal concept, allows client side utilities to use a formal object paradigm)
- lazy loading internal packages to allow independent use of types package
- cleaner exception handling and logging, standardised messaging in exceptions

Wish list:

- Attribute filters should be aware of the model they originated from
- Discussion on different response types for each code, consider stack traces
- Uniform configuration using Class references not instances
- Clean up code generation scripts
- Restrict dynamic configuration of response template fields (via attribute filters)
- Consistent implementation pattern for types allowing developers to implement custom types
- Prestans defined way of declaring constants, client to generate constants as part of stubs

CLI:

- Documentation generation via Blueprint
- Code generation
- Drop development server ideas

Client:

- Annotate properly for closure compiler
- Map all Array functions from goog.array?
- Full unit testing