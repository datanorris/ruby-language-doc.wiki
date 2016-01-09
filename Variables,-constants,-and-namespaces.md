Variables (including constants) in Ruby have the following key characteristics:
- They are not "typed" - all variables can be assigned any Ruby object
- They are not declared - they just pop into existence when they are first assigned to
- The only characteristics of variables are their name, what they are attached to, and their value at any point in time - except for constants, which may be marked public or private
- Constant accesses may be resolved through a `const_missing` method, similar to `method_missing`
- The type of a variable (as in local/instance/class/global/constant) is determined by the first 1 or 2 characters in its name, so there are no name conflicts. However, constants and local variables can have the same name as methods.

In general, a variable name is any combination of alphanumeric, `_`, or non-ASCII characters.

Specific rules for the beginning of variable names:
- Constants must begin with an uppercase ASCII character
- Local variables must begin with a legal name character other than an ASCII uppercase or digit character
- Instance variables must begin with `@` followed by a legal name character other than an ASCII digit
- Class variables must begin with `@@` followed by a legal name character other than an ASCII digit
- Global variables must have one of the following forms:
 - begin with `$` followed by a legal name character other than an ASCII digit
 - be `$` followed by an ASCII digit other than 0 followed by any number of ASCII digits (i.e. a regular expression match backreference)
 - be `$-` followed by a single legal name character
 - be one of the following forms:

        $~
        $*
        $$
        $?
        $!
        $@
        $/
        $\
        $;
        $,
        $.
        $=
        $:
        $<
        $>
        $"
        $&
        $`
        $'
        $+
        $0

Global variables - as with other languages, global to a running Ruby program and accessible by any code. Execution context has no relevance for these as they are the same in all code.
Constants - fairly different to other languages, these are variables that are intended to be set once and then not changed, but this is not really enforced. They are attached to a class or module and generally accessible to any code that can access that class or module. Note that classes and modules themselves are merely objects usually stored in constants, and thus arises Ruby's one and only concept of namespace, through constants in classes and modules stored in constants attached to other classes and modules.

# Local variables
Local variables are, as with other languages, transient variables that are created when a unit of code runs and discarded afterwards (unless a closure is formed over them).

Local variables are pretty much the only thing in all of Ruby (apart from syntax rules and similar reasonable odds and ends) that is statically resolved at compile time. Failures to resolve cause compile-time errors.

Local variable gets are resolved by searching up the dynamic variable context stack, then the local variable context, for the first context where the local variable exists. If the local variable does not exist, and Ruby syntax permits, the reference is treated as a variable-call-style method call instead and resolved at runtime.

Local variable sets (assignments) are resolved by the same search - if not found, the local variable is created in the innermost dynamic variable context, or if not available, the local variable context.

# Instance variables
Instance variables, as with other languages, are variables attached to an object and accessible from methods executing on that object. Instance variables can never be accessed directly "outside" of an object, although APIs do exist that allow you to access them.

Instance variable gets and sets are resolved to `self`. If an instance variable get is performed and the variable doesn't exist, it will return the value `nil` and Ruby will issue a warning.

# Class variables
Class variables, as with other languages, are variables attached to a class (or module) and generally accessible from:
- Code defining that class, in a `class` or `module` statement, including (if they were defined within such a statement)
 - Methods run on instances of the class
 - "Static methods" run on that class

Class variable gets, both direct and API, are resolved in the following odd way:
- All possible resolutions of the class variable are identified with the following search:
 - For normal, direct class variable gets, begin searching with the class variable context class
 - For class variable gets on a specific class through API (i.e. the `class_variable_get` method), begin searching with that class
 - If the class is a metaclass (not possible with direct gets, as class variable context is never a singleton class), move to the class that the metaclass is attached to and search that
 - Move to each of the superclasses in turn and search them
- The **last** (i.e. highest in the inheritance tree) class variable found is returned
- If there was more than one resolution, the **first** class variable found is **deleted** from its class (because it has been overshadowed) with a warning
- If no class variable was found, an exception is raised

Class variable sets are resolved in the exact same way, except that if no class variable was found, it will be created on the first class that was searched.

# Global variables
- internal types
- parsing regexp ones
- tracing
Constants
- private
- const_missing
- namespaces
- rules for modifying