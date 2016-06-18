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
 - StandardError
    - ArgumentError
    - EncodingError
      - Encoding::CompatibilityError
    - IndexError
      - KeyError
    - LocalJumpError
    - NameError
      - NoMethodError
    - RangeError
    - RuntimeError
    - SystemCallError
    - TypeError