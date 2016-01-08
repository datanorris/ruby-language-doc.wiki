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
- Method formal arguments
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

## Dynamic variable context stack
Local variable contexts can also have sub-contexts attached to them, called dynamic variable contexts. These function as an extra context added on to the local variable context for certain portions of code.

Dynamic variable contexts contain:
- Local variables
- Lambda expression and block formal arguments

Dynamic variable contexts are defined by the following structures:
- Lambda expressions and blocks

Code within one of these structures can access the dynamic variable context defined by that structure, as well as dynamic variable contexts defined by other structures that it is nested within, from inner to outer, up until the structure defining the local variable context - this is the dynamic variable context "stack" that the code can access. Code in dynamic variable contexts can also access the local variable context.

Examples:

    v = 3 # the local variable context "v"

    p = proc { v = 5 }       # the same "v" here, gets altered
    p = proc { |v| v = 5 }   # a new "v" formal argument in dynamic context, no impact on the "v" in the local context
    p = proc { |; v| v = 5 } # a new "v" block variable in dynamic context, no impact on the "v" in the local context

## Closures
Note that blocks and lambda expressions have access to local variables defined outside of them. Procs created from blocks/lambdas actually form "closures" over their execution context - in particular for local and dynamic contexts defined outside the block/lambda that it can access, these contexts will be preserved even after the code invocation that created them has finished, if there exists at least one Proc that can access them.

    def testClosure val
      [ proc { val += 1 },
        proc { val -= 1 },
        proc { puts val } ]
    end

    p1inc, p1dec, p1print = testClosure 10
    p2inc, p2dec, p2print = testClosure 30

    p1inc.()
    p1inc.()
    p1inc.()
    p1print.()
    p1dec.()
    p1print.()
    p2dec.()
    p2dec.()
    p2dec.()
    p2print.()
    p2inc.()
    p2print.()

# Self
The self object is accessed through the keyword `self` and has approximately usual meaning.

Self is defined by the following structures
- `def` statements, defining methods - `self` is the object on which the method is invoked
- `class` statements, defining classes - `self` is the class being defined
- `module` statements, defining modules - `self` is the module being defined
- The ruby sourcefile ("top" context)

All code contained within a `def`, `class` or `module` statement shares the same `self` (for a single invocation of said code, at least), except for nested `def`, `class` or `module` statements.

Code in the top context all shares a single common object for `self`, maintained by Ruby internally. The object is an instance of Object with an override of the "to_s" method in its singleton class.

If a source file is loaded with the "wrap=true" option, the top context of that source file is a clone (at the time of loading) of the VM-global top self object, rather than the object itself.

# Class reference stack
Each point of code has a stack of classes in scope for it corresponding to the code structures it is nested within. There is also a visibility flag indicating whether methods and attributes should be created as public, protected, private or modfunc.

Class references are pushed onto the stack by the following structures.
- `def` statements, defining methods
- `class` statements, defining classes
- `module` statements, defining modules
- The ruby sourcefile ("top" context)

Class references can also be pushed onto the stack by APIs designed to run a code block with an altered class reference stack:
- `module_exec`
- `module_eval`
- `class_exec`
- `class_eval`
- `instance_exec`
- `instance_eval`

`def`, `class` and `module` statements push the class on which they're operating onto the stack. The top context has Object. If a source file is loaded with wrap=true, its top context will also have pushed an instance of Module which has been included in the context's `self`'s singleton class.

There are 3 execution contexts that come from the class reference stack. All of them access the innermost class matching certain criteria - they differ by their criteria.
- class base
- constant base
- class variable base

method and method's class

Binding object
Eval/exec