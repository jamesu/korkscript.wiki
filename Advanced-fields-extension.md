## What does this extension do?

The advanced fields extension adds allows value types to implement their own field accessors, overriding standard behaviour. 
Since this extension relies on typed values, the [[Typed values extension]] is also required.

For example:

```
   %point : TypeMyPoint3F = 1,2,3;
   %point.x = 10;
   %point.y = 20;
   %point.z = 30;
   // %point is now 10 20 30
```

Arrays are also supported, however since "[<expr>]" is already used by torques variable name expansion hack to support arrays we instead opt to use the unconventional "{<expr>}" instead.

For example:

```
   %vec : TypeS32Vector = 5,6,7;
   %vec{1} = 42;
   // %vec is now 5 42 7
```

Tuples are also supported, though as of yet this is just to round out the feature. In addition its currently not possible to use the array or field accessor with free-floating tuple values as there is currently no provision to assign types to them.

For example:

```
   %probe : TypeTupleProbe = "";
   %probe.capture = 1,2,3;
   // %probe got assigned "1 2 3" under capture
```

This extension does not affect untyped values, so accessing object fields should perform the usual lookup.

NOTE: opting into using "[<expr>]" everywhere is intended to also be implemented at some point, at the expense of losing the variable name expansion capability.

## Embedding API

In order to define where the data for fields or array accessors is loaded from, `ResolveFieldFn` is provided under `TypeInterface`. i.e.:

```
typedef bool(*ResolveFieldFnType)(void* userPtr,
                                  Vm* vm,
                                  TypeStorageInterface* baseStorage,
                                  StringTableEntry fieldName,
                                  ConsoleValue arrayIndex,
                                  TypeStorageInterface* outStorage,
                                  bool wantWrite);
```

The intent of this API is for `ResolveFieldFnType` to initialize `outStorage`, returning true if everything got initialized correctly. Consequently, this ends up acting similar to normal object field access, the key difference being that the "storage" for the element is determined entirely by the user function instead of being derived from the field data.

For convenience, `torqueSim` provides the `ConsoleResolveField` macro to wrap this under the `ConsoleBaseType` wrapper. e.g.:

```

ConsoleResolveField( TypeMyPoint3F )
{
   if (!fieldName || !arrayIndex.isNull())
   {
      return false;
   }

   MyPoint3F* point = static_cast<MyPoint3F*>(baseStorage->data.storageAddress.evaluatePtr(vmPtr->getAllocBase()));
   if (!point)
   {
      return false;
   }

   F32* component = nullptr;
   if (!dStrcmp(fieldName, "x"))
      component = &point->x;
   else if (!dStrcmp(fieldName, "y"))
      component = &point->y;
   else if (!dStrcmp(fieldName, "z"))
      component = &point->z;

   if (!component)
   {
      return false;
   }

   return vmPtr->initFixedTypeStorage(component, TypeF32, true, outStorage);
}
```