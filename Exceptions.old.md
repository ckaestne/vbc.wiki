**the following draft was discarded, because exceptions pop all values from the stack, so this approach could only be used on method calls with an otherwise empty stack. this would not be a general solution. we could still keep this as an optimization for those calls with otherwise empty stacks, but than we would need two copies of every target method.**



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

## Last block

Instead of returning the return value stored in a variable (or the top of the stack), the last
block will now check whether `<exceptionCondVar>` is satisfiable and throw a new `VException`
containing both the exception(s) and return value(s): `throw new VException(<exceptionCondVar>, <exceptionVar>, <returnVar>`.

## Catching exceptions from atomic instructions

Unless calling a lifted function, all bytecode instructions either throw an exception or they don't. 
That is, there is no chance that a normal bytecode instruction such as `IDIV` will succeed in some 
configurations but fail in others. It's just that we execute this instruction potentially in a context. Therefore, 
we can always catch such exception and handle the exception as the throws instruction with a context above. Note that
at the end of the exception handling code, we need to jump back to the successor of the original block 
(which may have an unsatisfiable condition now and might be skipped).

We will need to check that we only catch exceptions that are not already caught in the program.
Exceptions for which already a catch block exist are executed with the normal JVM mechanisms,
where we might run into a throw instruction if the exception gets rethrown, which we then can handle.

To identify a list of exceptions that each bytecode instructions can throw, a look into the [BCEL source code](https://svn.apache.org/repos/asf/commons/proper/bcel/trunk/src/main/java/org/apache/commons/bcel6/generic/IDIV.java) might help.

## Catching exceptions from calling lifted methods

The only place where an instruction may conditionally result in an exception is when calling a lifted 
method that may throw one of our `VException` exceptions. Therefore, every call to lifted methods will
need a special exception handler. If the lifted method does not throw an exception, everything is fine 
and we continue execution normally; otherwise, the JVM will take us to our exception handler, where 
we unpack the `VException` and update the `<exceptionVar>` and `<exceptionCondVar>` as in the throw instruction.
In contrast to the throw instruction, we now also update the original call's next block's condition
with the condition where the code did not fail. If that condition is satisfiable, we push the return 
value to the stack.

The tricky part may now be interacting with existing exception handling. We actually need
to look at every alternative exception and dynamically check whether there is an exception
handler in scope; if there is, we need to update the condition of that handler. If any of
the handlers is further back than the next block after the original call's block, we will
need to jump there (not sure whether it's worth performing dynamic checks on whether the
jump is really needed).


## Discussion and Optimization

 * Potential Optimization: When an exception is thrown on a nonvariational path within
   a method (i.e., guaranteed same context as the method itself), we could throw a normal
   exception. However, if this method is then called on a variational path, we still need
   to catch the exception as for atomic operations. (Similar to how we could return
   nonvariational results from a method if all returns return nonvariational values
   on nonvariational paths.)