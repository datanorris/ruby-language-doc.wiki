Ruby classes are broadly similar to classes in object-oriented languages such as Java, however there are important differences. Key characteristics of Ruby classes include:
- They are Objects themselves (and therefore they have a class, which is Class)
- They are not a static specification processed at compile time as in e.g. Java - they are defined at runtime
- They are almost completely mutable - you can add, modify and delete methods, constants and instance/class variables at runtime, however you can't change what its superclass is
- They don't have a namespace of themselves - class objects are typically assigned to a Ruby constant and accessed/instantiated by accessing this constant
 - Ruby constants are always attached to a module or class, and a namespace hierarchy emerges - top-level classes are objects in constants typically attached to the Object class, other classes can be stored in constants attached to top-level classes, etc.
- There is almost no Ruby syntax for defining classes - classes are defined by creating a class object with a specified superclass (typically using the `class` statement) and then *executing Ruby code* which adds components to the class object such as methods, constants and class variables. This code typically includes (but is not limited to):
 - the `def` statement, which adds a method to the in-scope class object
 - calls to methods defined on the Class class (and therefore callable on class objects), such as `attr_accessor`, which sets up a publically read-only property
 - nested `class` statements which create classes within the outer class's namespace
- Even classes in the Ruby core library are mutable - changing methods in core objects as part of a Ruby program is called "monkey patching"

Specifically, a class object's state is composed of the following:
- Because they are also Objects, they have their characteristics e.g.
 - a class object itself has a class (which is Class)
 - a class object may have instance variables attached to it
- They may have class variables, constants and methods attached to it (these characteristics are inherited from Module, because the Class class (of which class objects are instances) is a subclass of Module)
- They have a superclass