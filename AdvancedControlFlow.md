# Control flow with exceptions and unconditional jumps

The method is entered with a context that is assumed a baseline for the method.
The context can never get broader than this within this method. Complications
can arise in cases where parts of the method are executed in more narrow contexts.

Only the following three cases may modify the context for following blocks:

  * If/switch instructions depending on variational values
  * INVOKE* instructions throwing a VException
  * A statement is the jump target from multiple sources with potentially different contexts (cfg merge)


There are many more instructions that cause control-flow jumps, including ATHROW, GOTO, and all kinds of operations that throw exceptions (including non-VException exceptions in INVOKE* instructions). That is
the block structure is usually smaller than the number of blocks that can have different contexts.
Therefore, we also don't need so many context variables; in fact multiple blocks can share a single
variable. We only need to make sure that we have executed all blocks in the end that still have satisfiable 
conditions.

The challenge is now to mix variational jumps with nonvariational jumps. We can no longer assume to 
always go back?






Both variational if instructions and INVOKE instructions can only happen at the end of a
block. Variational INVOKE instructions cannot occur with any elements remaining on the stack.