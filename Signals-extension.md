## What are signals?

Signals are an implementation of the Observer pattern. They allow an object to dispatch a function call to several listener objects. Signals are defined by the `signal` keyword, and you invoke them by simply calling the signal like you would any namespace function.

For example:

```
signal MyObject::testSignal(); // defines a signal with no extra args

// Handler for testSignal being invoked on a SomeOtherObject object
function SomeOtherObject::onTestSignal(%this)
{
   echo(%this.getName() SPC "got test signal");
}

new MyObject(Signaller)
{
};

// Add some objects which will listen for testSignal
for ($i=0; %i<2; $i++)
{
   $obj = new SomeOtherObject(Receiver @ $i) {
   };
   Signaller.addListener(testSignal, %obj, onTestSignal);
}

// Invoke the signal
Signaller.testSignal();
```

Should print:

```
Receiver0 got test signal
Receiver1 got test signal
```

Signals can accept parameters besides the implicit `%this` parameter which can optionally be specified in the signal declaration e.g.:

```
signal MyObject::testSignal(%this); // %this can be explicitly specified but doesn't change behavior
signal MyObject::testSignal1Param(%a); // %this is implicitly added
signal MyObject::testSignal1ParamThis(%this, %a); // acts same as testSignal1Param
```

From native code, you may also use the `triggerNamespaceSignal` function to manually invoke a signal dispatch.


## Handling signals in embedded code

To implement handling signals in your objects, implement `ObjectSignalsInterface` in the associated `ClassInfo` struct. This basically handles forwarded function calls from your object when you call the signal method defined in the Namespace.

You must provide your own methods and storage to register listener objects with your object. The VM just performs notification through `ObjectSignalsInterface` that your signal needs to be invoked.

A signal interface implementation is optional. For `torqueSim`, an example implementation has been provided.

