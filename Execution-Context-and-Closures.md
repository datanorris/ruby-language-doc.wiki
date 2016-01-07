Having described the most important structural aspects of Ruby code (classes, modules, methods and blocks) this is probably a good time to describe the context in which Ruby code runs, what I'm calling the "execution context" - what can a line of Ruby code "see", and therefore access, around it.

A quick introduction to the different types of variables, covered in detail in another section but important to understand the execution context:
- Local variables -  as with other languages, transient variables that are created when a unit of code runs and discarded afterwards
- Instance variables - as with other languages, variables attached to an object and accessible from methods executing on that object. Instance variables can never be accessed directly "outside" of an object, although APIs do exist that allow you to access them.
- Class variables - as with other languages, variables attached to a class (or module) and generally accessible from the code defining that class, "static methods" run on that class and methods run on instances of the class.
- Global variables - as with other languages, global to a running Ruby program and accessible by any code. Execution context has no relevance for these as they are the same in all code.
- Constants - fairly different to other languages, these are variables that are intended to be set once and then not changed, but this is not really enforced. They are attached to a class or module and generally accessible to any code that can access that class or module. Note that classes and modules themselves are merely objects usually stored in constants, and thus arises Ruby's one and only concept of namespace, through constants in classes and modules stored in constants attached to other classes and modules.

# Dynamic execution context
self

# Lexical execution context
local variable context
- arguments
- local variables
- passed in block
- svars
 - flip-flops
 - $~, $&, $`, $', $+, backrefs, $_
dynamic variable context
- dynamic variables
method and method's class
class reference stack
class base (including cref base)
constant base
class variable base
