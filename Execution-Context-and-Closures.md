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
- The block passed in to the currently running method call, if any (note that local variable contexts created by `class` or `module` statements will adopt the block from the local variable context they are nested within, if any)
- Some hidden "special variables":
 - The current local value of `$_` (i.e. last line read e.g. by `gets`)
 - The current local value of `$~` (i.e. last regular expression match object), and the associated values of:
    - `$&` - the substring that was matched by the pattern
    -  ```$` ``` - the portion of the input string before the matched substring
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

Code in the top context of all source files (excluding those loaded with the "wrap=true" option) all shares a single common object for `self`, maintained by Ruby internally. The object is an instance of Object, with certain methods defined  in its singleton class (e.g. `public`).

If a source file is loaded with the "wrap=true" option, the top context of that source file is a clone (at the time of loading) of the initial top self object.

The self object is the target for:
- Method calls which have not specified a target
- Instance variables

# Class reference stack
Each point of code has a stack of classes/modules in scope for it corresponding to the code structures it is nested within. There is also a visibility mode flag indicating whether methods should be created as public, protected, private or "modfunc".

Classes/modules are pushed onto the stack by the following structures.
- `def` statements, defining methods
- `class` statements, defining classes
- `module` statements, defining modules
- The ruby sourcefile ("top" context)

Classes/modules can also be pushed onto the stack by APIs designed to run a code block with an altered class reference stack:
- `module_exec`
- `module_eval`
- `class_exec`
- `class_eval`
- `instance_exec`
- `instance_eval`

`def`, `class` and `module` statements push the class/module on which they're operating onto the stack. The top context has Object. If a source file is loaded with wrap=true, its top context will also have pushed an instance of Module which has been included in the context's `self`'s singleton class.

When a class is pushed onto the stack by one of these options, a new visibility flag is pushed on as well defaulting to "public".

There are 4 execution contexts that come from the class reference stack. All of them access the innermost class matching certain criteria - they differ by their criteria.
- Class base - skips any `nil` classes pushed on the stack (when `instance_eval` or `instance_exec` is invoked on an immediate value e.g. a Fixnum, `nil` is pushed on because immediate values can't have singleton classes). This is the target used for:
 - `alias`, `undef` statements, operating on methods
 - `def` statement, defining methods (excluding singleton method form)
   - Note this will not skip `nil` - `def` will fail if `nil` is innermost on the stack
 - The default (`Kernel`) implementation of `autoload` and `autoload?` methods
- Constant base - as with class base, but skipping any classes pushed on the stack by an eval/exec method invoked with a block (but not one invoked with a string) - therefore the constant (and class variable) base of blocks can't be altered even by eval/exec methods. This is the target used for:
 - Setting non-explicitly-namespaced constants
 - Getting and, if necessary, setting constants for non-explicitly-namespaced classes/modules being defined by `class` or `module` statement
 - This is also part of the search algorithm for getting non-explicitly-namespaced constants
- Class variable base - as with constant base, but skipping any singleton classes on the stack. This is the target used for:
 - Getting and setting class variables
- Visibility context - the innermost visibility flag on the stack. Used for:
 - `def` statements (excluding singleton method form) - determines if the method will be created public, protected or private. If the visibility is "modfunc", it will create the method as private on the target class and also as public on the singleton class of the target class.
 - `attr`, `attr_reader`, `attr_writer`, `attr_accessor` methods - determines if the methods will be created public, protected or private. If the visibility is "modfunc" this is the same as "private".

# Dynamic Evaluation API

There are a few ways in which Ruby code can be run within a dynamically chosen execution context.

A block can be evaluated in a modified context, where it's run with a modified `self` and with an additional class pushed onto the block's existing class reference stack. The newly pushed class forms a class base but is not eligible to be a constant base or class variable base. There are 2 options:
- The block can be run in the context of an object, such that `self` will be the object and the class base will be its singleton class (or `nil` if the object is immediate)
- The block can be run in the context of a module/class, such that the module/class will be both `self` and the class base

A String of text can be compiled as Ruby code (grammatically it's treated as a sourcefile) in a dynamically chosen context and then evaluated. The context is as though the Ruby code was an ordinary block, rather than a String - it has access to local/dynamic variable contexts, `self`, the class reference stack, and all other context information (e.g. that required for `super`). Also, like blocks, the evaluated String forms its own dynamic variable context. There are 4 variations:
- Current context - all the context is taken from the current context at the point that the evaluation API is called
- Current context with modified `self`
- Current context with modified `self` and class reference stack - there are 2 options for this similar to the options for blocks above, except that the pushed class reference is added to the current context's class reference stack (as opposed to the block's class reference stack), and the pushed class is potentially eligible to be a constant base and class variable base
- Binding context - the complete current context (including e.g. context required for `super`) can be encapsulated in a Binding object through API, and then a string can be evaluated in the the context associated with the Binding object.
 - Note that after the string is compiled (but before its evaluated), the dynamic variable context of the String will be added on to the dynamic variable context stack in the Binding object. Therefore, any local variables defined by the String will be captured in the Binding object's closure for potential use elsewhere, before the String is evaluated.

***

    Kernel::eval <string>, [ <binding> ], [ <filename> ], [ <lineno> ]
    private Kernel#eval <string>, [ <binding> ], [ <filename> ], [ <lineno> ]

If `<binding>` is not provided, the string is evaluated with modified `self` - the string's `self` will be the object that `eval` was invoked on.

If `<binding>` is provided, it must be a Binding object, and the string is evaluated in the context of `<binding>`.

If `<filename>` or `<lineno>` is provided, these will be taken as the source location of the string.

Returns the return value of the evaluated string.

***

    BasicObject#instance_eval <string>, [ <filename> ], [ <lineno> ]
    BasicObject#instance_eval { <block> }

The `<string>` or `<block>` is evaluated with modified `self` and class reference stack - the string's `self` will be the object that `eval` was invoked on, and the object's singleton class (or `nil` if the object is immediate) will be pushed onto the block's (in the `<block>` case) or calling context's (in the `<string>` case) class reference stack.

In the `<block>` form, the pushed class reference is not eligible to be a constant base or class variable base. The block is invoked with a single argument, whose value is the same as `self`.

If `<filename>` or `<lineno>` is provided, these will be taken as the source location of the string.

Returns the return value of the evaluated string.

***

    Module#module_eval <string>, [ <filename> ], [ <lineno> ]
    Module#module_eval { <block> }
    Module#class_eval <string>, [ <filename> ], [ <lineno> ]
    Module#class_eval { <block> }

These are the same as `BasicObject#instance_eval` except that `self` is pushed onto the class reference stack, instead of `self`'s singleton class.

***

    BasicObject#instance_exec [ <args> ] { <block> }

This is the same as `BasicObject#instance_eval` evaluating `<block>` except that the arguments to the block will be the arguments to `instance_exec`.

***

    Module#module_exec [ <args> ] { <block> }
    Module#class_exec [ <args> ] { <block> }

These are the same as `BasicObject#instance_exec` except that `self` is pushed onto the class reference stack, instead of `self`'s singleton class.

***

    class Binding < Object
    undef Binding::<alloc>		
    undef Binding::new

A Binding object encapsulates the complete execution context at the point of its creation, including a closure over local variables in scope, and allows you to compile and evaluate a String as Ruby code in the Binding's context.

A Binding object can only be created through dedicated APIs.

***
	
    Kernel::binding
    private Kernel#binding

Returns a Binding object encapsulating the calling context.

***

    Proc#binding

Returns a Binding object encapsulating the context and closure associated with the block inside the Proc.

***

    Binding#dup

Creates and returns a new instance of Binding (irrespective of the original object's class) with the same context and closure.

This override does not implement any of the other usual dup functions such as copying tainted/untrusted flags, instance variables, finalizers and invoking `initialize_dup`.

***

    Binding#clone

Creates and returns a new instance of the class of the original object with the same context and closure.

Similar to `Kernel#clone`, this also copies over tainted/untrusted/frozen flags, instance variables, and clones the singleton class if present. However, it doesn't copy finalizers or invoke `initialize_clone`.

***

    Binding#eval <string>, [ <filename> ], [ <lineno> ]

Equivalent to default implementation of `Kernel::eval` invoked with the same arguments and the Binding object.

***

    Object::TOPLEVEL_BINDING

This constant is the Binding object for the context of the top-level code inside the main sourcefile.

It is assigned a Binding object before any Ruby code is compiled or run, which has the properties associated with the main sourcefile's top context (i.e. it has the `self` object, its class reference stack contains `Object`, it has no local variables yet). The main sourcefile is evaluated in this Binding's context as though through a call to `Binding#eval`, including that once the main sourcefile is compiled, its dynamic variable context will be added to the Binding object.

This binding can therefore be used to evaluate Ruby code that:
- Accesses or modifies local variables in the main sourcefile's top context - this can be done before (e.g. through requiring libraries on the command line), during and after the execution of the main sourcefile
- Accesses the main sourcefile's `self` object

# Context API

The following methods provide information about the current execution context.

***

    Kernel::__method__
    private Kernel#__method__
    Kernel::__callee__
    private Kernel#__callee__

Returns the method name, in symbol form, of the method that the calling context's code belongs to (i.e. the method whose code invoked `__method__` or `__callee__`). If the calling context is a block, it's the method where the block was defined (not where it was invoked). If the calling context's code is not in a method, it returns `nil`.

The name returned is the name of the original method in which the code was defined, i.e. it is irrespective of any aliasing, undefining or removing of methods that happened subsequently to the original method being defined.

***

    Kernel::block_given?
    private Kernel#block_given?
    Kernel::iterator?
    private Kernel#iterator?

Returns `true` if the calling context has a block passed in that it can yield to (i.e. a block exists in its local variable context), otherwise false.

***

    Kernel::local_variables
    private Kernel#local_variables

Returns an array of symbols representing the local variables in scope in the calling context.

***

    Module::nesting

Returns an array of modules present in the class reference stack, from inner to outer, excluding any `nil`s and classes ineligible to be a constant base (i.e. those pushed on by invoking a block with a modified class reference stack), and excluding the top-level Object entry.

***

    Kernel::caller [ <levels> ]
    private Kernel#caller [ <levels> ]

Returns a backtrace starting from `<levels>` steps above the calling context. `<levels>` defaults to 1. The backtrace is an array of strings describing the file name, line number and block of code for each frame on the stack.
