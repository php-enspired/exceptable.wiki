# SPL Exceptable Classes

Classes that extend each of PHP's built-in SPL Exceptions are included. These provide convenient base classes to build your Exceptables from that can also be handled in an exceptable-agnostic way.

```
<?php
namespace Example1;

use RuntimeException;
use at\exceptable\Spl\RuntimeException as RuntimeExceptable;

try {
  throw new RuntimeExceptable(RuntimeExceptable::RUNTIME_ERROR);
} catch (RuntimeException $e) {
  echo $e->getMessage();  // Runtime error
}
```
```
<?php
namespace Example2;

use InvalidArgumentException;
use at\exceptable\Spl\InvalidArgumentException as InvalidArgumentExceptable;

class MyInvalidArgument extends InvalidArgumentExceptable {

  public const MOST_BOGUS = 2;
  public const INFO = parent::INFO + [
    self::MOST_BOGUS => [
      "message" => "A Most Bogus argument",
      "format" => "Most Bogus - expected a multiple of {factor}; {number} provided"
    ]
  ];
}

function divideByTen(int $number) : int {
  if ($number % 10 !== 0) {
    throw new MyInvalidArgument(MyInvalidArgument::MOST_BOGUS, ["number" => $number, "factor" => 10]);
  }
}

try {
  divideByTen(15);
} catch (InvalidArgumentException $e) {
  echo $e->getMessage();  // Most Bogus - expected a multiple of 10; 15 provided
}
```
