## What are exceptions?

Exceptions are a control flow extension which allows you to handle errors by providing handler blocks for any defined exception code emitted by your native function. It works similar in concept to exception handlers in other languages.

For example:

```
// Exception type bits
$MyExceptionType = 0x1;
$MyOtherExceptionType = 0x2;

try
{
  doSomeNativeFunction();
}
catch ($MyExceptionType)
{
  echo("MyExceptionType thrown");
}
catch ($MyOtherExceptionType)
{
  echo("MyOtherExceptionType thrown");
}
```

So in the above example, if `doSomeNativeFunction` throws an exception code either the `$MyExceptionType` block or the `$MyOtherExceptionType` block will be triggered. If the exception code cant be handled by either, the script will error out and stop excecution.

## How do the exception codes work?

Exception codes are basically just numbers which act as bitsets. When an exception is triggered, it tests the bits of the exception codes for each `catch` block and if there is a match, it will trigger that catch handler. So in the previous example, if you had a `catch` handler for `$MyExceptionType | $MyOtherExceptionType`, it will get triggered if either of those exceptions are thrown.


