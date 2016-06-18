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
 - ScriptError - A container for exceptions due to problems with Ruby code. This class of exception is never raised directly in the Ruby core
    - LoadError - Raised when the Ruby VM is unable to open a Ruby sourcefile or extension library that it is attempting to load
    - SyntaxError - Raised when the Ruby VM encounters invalid code when trying to compile Ruby code, e.g. a Ruby sourcefile or eval string.
    - NotImplementedError - Raised when functionality is invoked which is not available or not yet supported on the current platform
 - StandardError - A container for "regular" exceptions, i.e. all exceptions other than the special circumstance exceptions described above. The `rescue` clause catches StandardError by default. Application-defined exceptions should inherit from this class.
    - ArgumentError - Raised when invalid arguments were provided to a method (and there is not a more specific exception type that could be thrown instead)
    - EncodingError
      - Encoding::CompatibilityError
      - Encoding::ConverterNotFoundError
      - Encoding::InvalidByteSequenceError
      - Encoding::UndefinedConversionError
    - FiberError
    - IOError
      - EOFError
    - IndexError - Raised when an invalid index was specified, e.g. into an array
      - KeyError - Raised when an invalid key was specified, e.g. into a hash table
      - StopIteration
    - LocalJumpError
    - Math::DomainError
    - NameError - Raised for errors associated with identifiers specified in Ruby code - e.g. methods, variables or constants which are invalid, don't exist or are disallowed in the context
      - NoMethodError
    - RangeError
      - FloatDomainError
    - RegexpError
    - RuntimeError
    - SystemCallError
      - Errno::*
      - Errno::NOERROR
    - ThreadError
    - TypeError
    - ZeroDivisionError