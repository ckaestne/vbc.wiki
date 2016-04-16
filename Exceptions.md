# Design sketch for handling variational exceptions

Every method may throw exceptions in some or all conditions. We solve this by returning exception objects from methods for conditional exceptions instead of throwing exceptions. If an exception is thrown in all contexts, we can use the normal throw mechanism. This implies that also void methods return a V now (null by default)

Constructors require special handling as they cannot return objects. Instead, we inject a field `$initexception` for conditional exceptions in each object that needs to be checked after the constructor call.


## Control flow

As with return statements, we rewrite the control flow that there is only a single point of return of each method. Results as well as exceptions are stored in the `$result` variable. Variable `$exceptionCond` stores under which condition that result is an exception.

## Returning from methods

There are the following scenarios:

 * No exception was thrown in the method. We simply return the `V` value of `$result` that represents the normal values of the method. If the method was `void` before, we return `null`.
 * An exception was thrown in the method's context. In this case, we can use the normal `ATHROW` instruction and terminate the method with the exception.
 * The method terminates with an exception in the method contexts, but multiple exceptions were thrown under different subcontexts. In this case, we throw a special `VException` with the `ATHROW` instruction that stores the choice of exceptions internally.
 * The method terminates with one or more exceptions only in part of the configuration space. In this case we construct a `VPartialException` object that wraps the exceptions and results. This class is technically implementing the `V` interface, but should not use the `V` methods but extract exceptions immediately after the method invocation.


## throw 

A throw operation will be encoded as follows:
```
  <new exception is on the stack>
  ALOAD <currentCtx>
  SWAP
  ALOAD <$result>
  INVOKESTATIC Choice.create
  ASTORE <$result>
  ALOAD <$exceptionCond>
  ALOAD <currentCtx>
  INVOKEINTERFACE FeatureExpr.or
  ASTORE <$exceptionCond>
  <update last blocks condition with this and set currentCtx to False>  
```

This way, we know about the exception and the condition under which it occurs.
At the same time the program does not return immediately, but continues execution with all other blocks
of the program until it's time to return.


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
method that may throw a normal exception (with the same context the method was called under),
a `VException` exception representing multiple exceptions, or it may return normally representing
successful computation in at least part of the computation.

Every call to lifted methods will need a special exception handler. If the lifted method does not throw an exception, everything is fine 
and we continue execution normally; otherwise, the JVM will take us to our exception handler, where 
we unpack the `VException` and process each alternative exception. If there was a try-catch handler
for the original call, we jump to the handler, otherwise we update `$result` and `$exceptionCond` 
as in the lifted throw instruction.

After every method call, we also check whether the result was of instance `VPartialException`
in which case we also extract exceptions as above but continue with the normal results in the 
other contexts.

## Constructors

todo