`at\exceptable\Exception`
=========================

Base implementation of the Exceptable interface.  Your Exceptables can extend from this class and need define only their exceptable codes and info (see [usage examples]()).

constants
---------

### Handler::INFO

Every child class must define codes for its error cases.  `INFO` is a code → details map of information about each error:

```
array INFO {
  array <code> {
    string "message"     the exception message
    int    "severity"    the exception severity
    string "tr_message"  a translatable exception message with {}-delimited placeholders
    mixed  ...           implementation-specific additional info
  }
  ...
}
```

---

inherited methods
-----------------

See [The Exceptable Interface](https://github.com/php-enspired/exceptable/wiki/API:-The-Exceptable-Interface) for details.
- `array get_info( int $code )`
- `bool has_info( int $code )`
- `void __construct( string, int, Throwable, array ...$arguments )`
- `Exceptable addContext( array $context )`
- `array getContext( void )`
- `Throwable getRoot( void )`
- `int getSeverity( void )`
- `bool isError( void )`
- `bool isWarning( void )`
- `bool isNotice( void )`
- `Exceptable setSeverity( int $severity )`

---

protected methods
-----------------

The Exception constructor uses these methods to prepare the Exceptable message, code, and severity.  If your Exceptable needs to change/modify this behavior,[*](#) start by looking at overriding these methods.

> [*](#) _it probably doesn't._

### Exception::_makeCode()
```
protected int _makeCode( [int $code] )
```  

Validates and/or provides a default exception code.

parameters:  
- int **`$code`**  
  The `$code` argument passed to the constructor.  Will be `null` if no code was passed.

**returns** a valid (known to the Exceptable class) code.

---

### Exception::_makeMessage()
```
protected string _makeMessage( [string $message], int $code )
```  

Validates and/or provides a default exception message.  Any context passed to the constructor will have already been added (use `getContext()` to access it) when this method is invoked.

parameters:  
- string **`$message`**  
  The `$message` argument passed to the constructor.  Will be `null` if no message was passed.
- int **`$code`**  
  The exception code returned from `_makeCode()`.

**returns** an exception message appropriate for the exception code.

---

### Exception::_makeSeverity()
```
protected int _makeSeverity( int $code )
```  

Provides a default severity based on the exception code.

parameters:  

- int **`$code`**  
  The exception code returned from `_makeCode()`.

**returns** one of `Exceptable::ERROR`, `Exceptable::WARNING`, or `Exceptable::NOTICE`.

---