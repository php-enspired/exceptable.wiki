_Exceptable_ provides a set of Spl Exceptables that extend from php's built-in SPL Exception types, and are semantically equivalent:

Exceptions are divided into two main types, _logic_ errors and _runtime_ errors.
The differentiation is whether the error can (should) be detected before your code is actually running in production (e.g., via static analysis or unit testing) or not.
Errors in logic should lead directly to a fix in your code.

Always prefer to use subtypes where possible.

### Logic Exceptions
- **`LogicException`**
  Exception that represents error in the program logic.
- **`BadFunctionCallException`**
  Exception thrown if a callback refers to an undefined function or if some arguments are missing.
- **`BadMethodCallException`**
  This is like `BadFunctionCallException`, but for methods.
- **`DomainException`**
  This is used if a value does not adhere to a defined valid data domain.
- **`InvalidArgumentException`**
  Use this when an argument (such as method or function parameter) is not valid.
- **`LengthException`**
  This is used for invalid lengths - e.g., if a string is too long or too short.
- **`OutOfRangeException`**
  Exception thrown when an illegal index was requested.

### Runtime Exceptions
- **`RuntimeException`**
  Exception thrown if an error which can only be found at runtime occurs.
- **`OutOfBoundsException`**
  Should be thrown if a value is not a valid key. This is commonly used when trying to access items in an array that do not exist.
- **`OverflowException`**
  Exception thrown when adding an element to a full container.
  For example, if you have a container class and you try to add an element to it but it is full.
- **`UnderflowException`**
  Exception thrown when performing an invalid operation on an empty container, such as removing an element.
  This is the opposite of an OverflowException.
- **`RangeException`**
  Exception thrown to indicate range errors during program execution. 
  Normally this means there was an arithmetic error other than under/overflow. 
- **`UnexpectedValueException`**
  Exception thrown if a value does not match with a set of values.
  Typically this happens when a function calls another function and expects the return value to be of a certain type or value not including arithmetic or buffer related errors.

Why use Spl Exceptables?
------------------------

Aside from inheriting the semantics, Spl Exceptions are _standardized_ and built-in.
Extending from them make your exceptions more understandable to more code, even if that code doesn't know what an _exceptable_ is.