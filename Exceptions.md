setup_exception etc.
raised flag
special exceptions
fatal exceptions
throw/catch
accessing errinfo from ruby code

- Exception - The root exception class - all objects to be raised as exceptions must inherit from this class.
 - NoMemoryError - Raised when memory allocation failed (out of memory)
 - SystemStackError - Raised when ran out of C stack or Ruby VM stack, e.g. method or proc calls nested too deep
 - SecurityError - Raised when Ruby security features are enabled, and a disallowed insecure operation was attempted
 - SystemExit - Raised to instruct the Ruby VM to terminate, typically by the `Kernel#exit` or `Kernel#abort` methods
 - SignalException - Raised when the Ruby VM receives an OS signal (other than the SIGINT signal) that it has been configured to raise as an exception 
    - Interrupt - Like SignalException, for the SIGINT signal
 - ScriptError - A container for exceptions due to problems with Ruby code
    - LoadError - Raised when the Ruby VM is unable to open a Ruby sourcefile or extension library that it is attempting to load
    - SyntaxError - Raised when the Ruby VM encounters invalid code when trying to compile Ruby code, e.g. a Ruby sourcefile or eval string.
    - NotImplementedError - Raised when functionality is invoked which is not available or not yet supported on the current platform
 - StandardError - A container for "regular" exceptions, i.e. all exceptions other than the special circumstance exceptions described above. The `rescue` clause catches StandardError by default. Application-defined exceptions should inherit from this class.
    - ArgumentError - Raised when invalid arguments were provided to a method (and there is not a more specific exception type that could be thrown instead)
    - EncodingError - A container for exceptions related to problems with translating between different String character set encodings. Note that a failure due to invalid byte sequences when interpreting against a single encoding is raised as an ArgumentError.
      - Encoding::CompatibilityError - Raised when an operation requires strings to be bytecode-compatible with different character sets, and they are not
      - Encoding::ConverterNotFoundError - Raised when Ruby can't transcode between character encodings because the necessary converters are not available
      - Encoding::InvalidByteSequenceError - Raised when Ruby can't transcode between character encodings due to invalid byte sequences in the source string
      - Encoding::UndefinedConversionError - Raised when Ruby can't transcode between character encodings because the target encoding does not support a character in the source string
    - FiberError - Raised for errors associated with creating and manipulating Fibers
    - IOError - Raised for general errors associated with I/O operations, other than OS-raised errors which are raised as SystemCallErrors
      - EOFError - Raised for end-of-file errors associated with I/O operations
    - IndexError - Raised when an invalid index was specified, e.g. into an array
      - KeyError - Raised when an invalid key was specified, e.g. into a hash table
      - StopIteration - Raised when using external (pull-style) iteration with an Enumerator object when the iteration is complete. Rescued by `Kernel#loop` so this method can be used as a convenience to convert from pull-style to push-style enumeration.
    - LocalJumpError - Raised when a yield or control transfer instruction fails to resolve
    - Math::DomainError - Raised when a math function is invoked with arguments outside its valid domain
    - NameError - Raised for errors associated with identifiers specified in Ruby code - e.g. methods, variables or constants which are invalid, don't exist or are disallowed in the context (excluding those raised for NoMethodError)
      - NoMethodError - Raised when attempting to call a method on an object and the call is not resolved, either directly or via `method_missing`. `method_missing` is required to raise this exception when invoked with methods that it doesn't implement.
    - RangeError - Raised for general errors where a numerical argument is outside the valid range for the operation
      - FloatDomainError - Raised when attempting to convert special floating-point values (such as Infininty and NaN) to other numeric types which don't support them
    - RegexpError - Raised for invalid regular expressions
    - RuntimeError - A generic exception class for errors not falling in other categories. This is the default exception class raised by e.g. `Kernel#raise` if no other exception class is specified.
    - SystemCallError
      - Errno::*
      - Errno::NOERROR
    - ThreadError - Raised for errors associated with creating and manipulating Threads and Mutexes
    - TypeError - Raised for general errors where an argument is not of the expected class
    - ZeroDivisionError - Raised when attempting to divide by 0