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


## VBlocks

We introduce the concept of a VBlock that may consist of multiple blocks.
A VBlock has a context, a single entry point (i.e., a unique first instruction),
and potentially multiple last blocks. There may be multiple control-flow decisions
between the blocks within a VBlock, but none of them may modify the context
of the execution. That is, they either must be GOTO or ATHROW instructions or 
IF instructions on plain values.

Every last block within a VBlock must jump to the next VBlock after updating
that block's condition if necessary. If a block ends with a variational decision 
between two VBlocks, it must update their conditions and jump to the one further
back (with the lower ID). If the next VBlock starts immediately after the
current instruction, no jump is necessary.

The first instruction of a VBlock determines whether the VBlock can be skipped.


We need to perform a dataflow analysis to determine which blocks can be grouped 
into a VBlock.



## Notes

Both variational if instructions and INVOKE instructions can only happen at the end of a
VBlock. Variational INVOKE instructions cannot occur with any elements remaining on the stack.