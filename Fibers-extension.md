## What are fibers?

Fibers are a form of co-routine which can be co-operatively run by a native function.

There are no specific language constructs which control fibers, rather everything is handled through native functions. The general idea is you bring your own scheduler to run them.

Unlike regular Torquescript, Korkscript internally runs everything within a fiber, though in practice the intention is for anything that requires yielding execution to be run in a spawned fiber.

## Example of testrunner API

An example API has been implemented in the `testrunner`. This works as follows:

```
function myCode()
{
   %returnedYield = yieldFiber(123); // first yield (should return 1)
   %returnedYield = yieldFiber(456); // second yield (should return 2)
   return "Finished";
}

// Create fiber
%fiberId = createFiber();
// Evaluate myCode in the fiber and return the first yield (123)
%yieldedValue = evalInFiber(%fiberId, "myCode();");
// Resume execution, return second yield (456)
%yieldedValue = resumeFiber(%fiberId, 1);
// Yield again, should get "Finished"
%yieldedValue = resumeFiber(%fiberId, 2);
```

## Serializing fibers

Fibers can be serialized through the `dumpFiberStateToBlob` API function. An example API for this has also been implemented in `testrunner`. This works as follows:

```
// Saves state to file
saveFibers(%fiberId1 SPC %fiberID2, "myFiberState.dat");
// Restores state from file
%restoredFiberIds = restoreFibers("myFiberState.dat");
```

In addition to the fiber state, any code blocks currently used in any of the running fibers are also stored into the file. These code blocks are used until the current function running in the fiber returns.

## Actual API

The following fiber related APIs are implemented in the VM:

### `void setCurrentFiberMain();`

Sets the currently finning fiber to the main one.

### `void setCurrentFiber(FiberId fiber);`

Sets the currently finning fiber to `fiber`.

### `FiberId createFiber(void* userPtr = NULL);`

Creates a new fiber. Supply `userPtr` if you require extra state in your scheduler.

### `FiberId getCurrentFiber();`

Gets the id of the current active fiber.

### `FiberRunResult::State getCurrentFiberState();`

Gets the current fiber state which is one of `INACTIVE`, `RUNNING`, `SUSPENDED`, `ERROR`, `FINISHED`

### `void clearCurrentFiberError();`

Clears any error state set in the current fiber.

### `void* getCurrentFiberUserPtr();`

Gets the user pointer set in the related `createFiber` function for the current fiber.

### `void cleanupFiber(FiberId fiber);`

Cleans up everything active in the specified `fiber`.

### `void suspendCurrentFiber();`

Suspends the current fiber, intended to be used in wrapped functions. Anything you return from your function will be considered the yield value of the fiber.

### `void throwFiber(U32 mask);`

Throws the specified `mask` exception code in the current fiber. May end execution.

### `bool getCurrentFiberFileLine(StringTableEntry* outFile, U32* outLine);`

Gets the current file and line being executed by the fiber.

### `FiberRunResult resumeCurrentFiber(ConsoleValue value);`

Resumes a suspended fiber. `value` is the value that will be returned from whatever wrapped function the interpreter originally yielded to.
