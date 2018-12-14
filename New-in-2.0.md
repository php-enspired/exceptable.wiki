Version 2 brings not only improvements, but also breaking changes!

The _Exceptable_ Interface
--------------------------

### New Constructor Signature
####   public __construct(int $code [, array $context = [] [, Throwable $previous]]) : void

Version 1 had four optional (and omittable) constructor arguments. This effectively gave it 10 different valid signatures… which is very bad for clarity and maintainability. Further, one of the primary goals of this package is to keep errors from being defined as "one-off" messages throughout a codebase, yet we still accept a `$message` argument.

Version 2 simplifies the constructor with a single signature, and removes the `$message` argument entirely. 

### Removed Methods

Version 2 removes the `isError`, `isWarning`, and `isNotice` methods from the interface. These were convenience methods, and rarely used. Check the return value of `getSeverity` directly instead.

Also removed are the `addContext` and `setSeverity` methods. Context and severity are both used mainly in composing the Exceptable message during construct, which means that allowing them to be changed later is inconsistent — or at the very least, is a waste of effort.