The following types are used inherently in the Ruby language.

# All values are objects
Note that all ruby values have these characteristics:
 - A class (and therefore, methods that can be called on them)
 - A set of instance variables

This has interesting consequences for immediate type values:

    class Fixnum
      alias old_minus -

      def - val
        @counter ||= 0
        @counter += 1
        print "Hello #{self} - #{val}! #@counter\n"
        old_minus val
      end
    end

    p 43 - 12
    p 30 + 13 - 5
    p (45 - 2) - 5

    =>

    Hello 43 - 12! 1
    31
    Hello 43 - 5! 2
    38
    Hello 45 - 2! 1
    Hello 43 - 5! 3
    38

*Note that from Ruby 2.0 all immediate types except Symbols are frozen, so this example will no longer work.*

Reference types also support "flags" including tainted, untrusted, frozen, and other implementation-defined flags that Ruby C API components can specify. Ruby has implemented freezing for immediate types, but not tainting/untrusting.

    3.taint; 3.tainted?
    => false
    3.untrust; 3.untrusted?
    => false
    3.freeze; 3.frozen?
    => true

# Immediate types
Immediate type values have no object ID or unique memory location associated with them, so two of these with the same value are actually the same object e.g. `(3-2)` and `1` are the same object.

## Boolean(ish) types
These are the literals `true`, `false` and `nil`.

    true.class  => TrueClass
    false.class => FalseClass
    nil.class   => NilClass

In true/false contexts, `false` and `nil` evaluate to `false`, every other value evaluates to `true`.

    !false and !nil    => true
    !true or !0 or !"" => false

## Fixnum
This is the basic integer data type of Ruby, a signed integer of probably 31 bits on a 32 bit platform, or 63 bits on a 64 bit platform. Integer literals have a C-like form, but digits can also be separated by underscores as long as the underscores are not consecutive or leading/trailing the digits.

If the integer literal is too large to be represented as a Fixnum, it will be a Bignum instead.

Decimal:

    1_000_000   => 1000
    0d1_000_000 => 1000000
    
Hexadecimal:

    0x1000000   => 16777216

Octal:

    01_000_000  => 262144
    0_1_000_000 => 262144
    0o1_000_000 => 262144

Binary:

    0b1000000   => 64

##Symbol
A symbol can be thought of as an immutable string which is stored internally as an index into the global symbol table - the same global symbol table where the names of all types of variables and methods are stored. It is an immediate type - if two sections of ruby code access `:mysym`, they are both accessing the same object.

They are useful in situations where you would like to reference something by a string, but with the performance of using a number - they are similar in this way to the "enum" type in other languages, although with Ruby's typical thin type safety.

There are 2 forms of symbol literal, although both create the same Symbol type.

### Identifier symbol literal

This form can be used for symbol literals on any valid Ruby identifier (i.e. anything valid as a function name, or a global/instance/class variable).

The symbol name is resolved to an index at compile time.

    :hello
    :hello?
    :hello!
    :hello=
    :HELLO
    :$hello
    :@hello
    :@@hello
    :>=

### String symbol literal

This form can be used for symbol literals on any string, and is processed according to the same rules as string literals.

The symbol name is resolved to an index at compile time, unless the string has interpolated components, in which case it's resolved at runtime.

    :''                      => :""
    :'hello'                 => :hello
    :"hello"                 => :hello
    :'hello hello'           => :"hello hello"
    :"hello #{'wo' + 'rld'}" => :"hello world"

# Reference types
Reference types have a unique ID - two separately created instances of them are distinct even if they have the same value.

## Float
Floating point and scientific notation literals of the usual format are represented as a Float object, whose value is internally represented as a C "double" type. In these literals, no leading 0 is permitted. Underscores can once again separate digits but they most not be consecutive or leading/trailing a set of digits.

    100.5   => 100.5
    -100e-5 => -0.001
    100E+5  => 10000000.0
    1_000e4 => 10000000.0

## Bignum
If an integer literal would overflow a Fixnum, it becomes a Bignum instead. Bignums are signed integers of unlimited size.

## String
TODO

## Array
TODO

## Hash
TODO

## Regexp/Match
TODO

## Class
TODO

## Module
TODO