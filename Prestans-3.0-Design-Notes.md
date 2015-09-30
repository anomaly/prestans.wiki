A Python 3 compatible ground up implementation of all features identified in Prestans 2.0. 

- Testsuite implementation for all components of the framework
- Separation of parser and attribute filter packages from types
- Formal implementation of blueprint (ways implemented as a dictionary, change this to a formal concept, allows client side utilities to use a formal object paradigm)
- Lazy loading internal packages to allow independent use of types package
- Cleaner exception handling and logging, standardised messaging in exceptions
- Ensure that entire code base is linted

Wish list:

- Attribute filters should be aware of the model they originated from
- Discussion on different response types for each code, consider stack traces
- Uniform configuration using Class references not instances
- Clean up code generation scripts
- Restrict dynamic configuration of response template fields (via attribute filters)
- Consistent implementation pattern for types allowing developers to implement custom types
- Prestans defined way of declaring constants, client to generate constants as part of stubs
- Better definition of Parameter Sets, consider formalising this as a construct on the client
- Use Prestans client to build REST clients, consume REST services and use models parameters sets to parse the response and request payload
- Validation checks conditional on related model fields, ie field A is only valid if it matches field B (Very difficult but awesome if we could achieve!)
- Review the behaviour of default values and request attribute filters

CLI:

- Documentation generation via Blueprint
- Code generation
- Drop development server ideas
- Generate model and filter in the same file

Client:

- Annotate properly for closure compiler
- Map all Array functions from goog.array?
- Full unit testing
- Client: Add cancel by group functionality, could also have a priority
- Implement something similar to data adapters but for two regular client side objects. Usage is for when partial data needs to be merged back into an existing object (such as when using filters in a list/view setup)
- Add a subdirectory called prestans which contains all JS code. That way all library files can be isolated from any top level util files/folders