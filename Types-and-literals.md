The following types are used inherently in the Ruby language.

# Value types
Value type values have no object ID or unique memory location associated with them, so two of these with the same value are actually the same object e.g. `(3-2)` and `1` are the same object.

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
A symbol can be thought of as an immutable string which is stored internally as an index into the global symbol table - the same global symbol table where the names of all types of variables and methods are stored. It is a value type - if two sections of ruby code access `:mysym`, they are both accessing the same object.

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

## Object
TODO
 - taint/untrust/frozen
 - class
 - instance variables

## Float
Floating point and scientific notation literals of the usual format are represented as a Float object, whose value is internally represented as a C "double" type. In these literals, no leading 0 is permitted. Underscores can once again separate digits but they most not be consecutive or leading/trailing a set of digits.

    100.5   => 100.5
    -100e-5 => -0.001
    100E+5  => 10000000.0
    1_000e4 => 10000000.0

## Bignum
TODO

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