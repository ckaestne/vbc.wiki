# Design sketch for handling variational exceptions

Exceptions are rare events. We do not want to change all methods and extract results in nonexception cases everywhere.

## Infrastructure
Instead we define a special exception class

```scala
class VException(cond: FeatureExpr, e: V[Throwable], v: V[Any]) extends RuntimeException
```

that stores both the exception cases and the successful return values.


Each function (with exceptions) will require two additional local variables for the returned exception value `<exceptionVar>` (type `V[Throwable]` initialized to `One(null)`) and the condition under which the method throws an exception `<exceptionCondVar>` (type `FeatureExpr`, initialized to `false`)

## throw 

A throw operation will be encoded as follows:
```
  <new exception is on the stack>
  ALOAD <currentCtx>
  SWAP
  ALOAD <exceptionVar>
  INVOKESTATIC Choice.create
  ASTORE <exceptionVar>
  ALOAD <exceptionCondVar>
  ALOAD <currentCtx>
  INVOKEINTERFACE FeatureExpr.or
  ASTORE <exceptionCondVar>
  <update last blocks condition with this and set currentCtx to False>  
```

This way, the special exception variable knows about the exception and the condition under which it occurs.
At the same time the program does not return immediately, but continues execution with all other blocks
of the program until it's time to return.