Having described the most important structural aspects of Ruby code (classes, modules, methods and blocks) this is probably a good time to describe the context in which Ruby code runs, what I'm calling the "execution context" - what can a line of Ruby code "see", and therefore access, around it.

A quick introduction to the different types of variables, covered in detail in another section but important to understand the execution context:
- Local variables -  as with other languages, transient variables that are created when a unit of code runs and discarded afterwards
- Instance variables - as with other languages, variables attached to an object and accessible from methods executing on that object. Instance variables can never be accessed directly "outside" of an object, although APIs do exist that allow you to access them.
- Class variables - as with other languages, variables attached to a class (or module) and generally accessible from the code defining that class, "static methods" run on that class and methods run on instances of the class.
- Global variables - as with other languages, global to a running Ruby program and accessible by any code. Execution context has no relevance for these as they are the same in all code.
- Constants - fairly different to other languages, these are variables that are intended to be set once and then not changed, but this is not really enforced. They are attached to a class or module and generally accessible to any code that can access that class or module. Note that classes and modules themselves are merely objects usually stored in constants, and thus arises Ruby's one and only concept of namespace, through constants in classes and modules stored in constants attached to other classes and modules.

# Local variable context
The local variable context defines the list of local variables that are available to Ruby code. Each point of Ruby code has one local variable context, and it can't access any local variable context other than its own.

Specifically, the local variable context contains:
- Local variables
- Method/block formal arguments
- The block passed in to the currently running method call, if any
- Some hidden "special variables":
 - The current local value of `$_` (i.e. last line read e.g. by `gets`)
 - The current local value of `$~` (i.e. last regular expression match object), and the associated values of:
    - `$&` - the substring that was matched by the pattern
    - ~~~$`~~~ - the portion of the input string before the matched substring
    - `$'` - the portion of the input string after the matched substring
    - `$+` - the substring matching the last parenthesized subexpression in the pattern that was successfully matched
    - `$1`, `$2` etc. - "backreferences" to the substring matching the numbered parenthesized subexpression
 - The current state of "flip-flops"

A unit of code's local variable context is recreated anew each time the unit of code is invoked (e.g. a method called twice will have two separate "instances" of its local variable context), so therefore local variables are unique to one invocation of the unit of code.

Local variable contexts are defined by the following code structures:
 - `def` statements, defining methods
 - `class` statements, defining classes
 - `module` statements, defining modules
 - The ruby source file (called the "top" context)

All code contained within a `def`, `class` or `module` statement shares the same local variable context, except for nested `def`, `class` or `module` statements.

Ruby code that is not within one of these statements has access to the top local variable context associated with its source file.

## dynamic variable context stack

## closures

# Dynamic execution context
self

# Lexical execution context

method and method's class
class reference stack
class base (including cref base)
constant base
class variable base

Binding object