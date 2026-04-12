## What are classes?

The script classes extension adds allows classes to be defined in script. Classes in this case are basically templates for creating objects, which define fields and the parent class & namespace linkage.

For example:

```
class SpoonCounter
{
   spoons = 3;
   manufacturer : string = "funky corp";
};

function SpoonCounter::reportStatus()
{
   echo("We have: " @ %this.spoons SPC "spoons manufactured by:" SPC %this.manufacturer);
}

$spoonStash1 = new SpoonCounter() {};
$spoonStash2 = new SpoonCounter() { spoons = 100; };

// Report status
$spoonStash1.reportStatus();
$spoonStash2.reportStatus();
```

Should print:

```
We have: 3 spoons manufactured by: funky corp
We have: 100 spoons manufactured by: funky corp
```

Classes can inherit from any base class provided it is defined by the time you are defining the child class. e.g.:

```
class Vehicle {};
class Car : Vehicle {};   // contains all fields in vehicle
class Truck : Vehicle {}; // contains all fields in vehicle
```

## Default base class

The default base class for script classes can be defined when creating the vm via the `defaultScriptClass` field in `KorkApi::Config`.

## Relation to ScriptObject and `class` fields in torqueSim

For `torqueSim`, this feature basically acts as a replacement for any case in which you would normally use `ScriptObject` or the relevant class fields to establish namespace linkage.

## Embedding API

Besides the extra class enumeration apis, the feature is largely consolidated into the VM code. The only thing to consider is when creating an object, you should first check if the vm has already assigned a namespace to the `KorkApi::VMObject` before trying to assign a namespace. If a namespace is already assigned, you should use that as the base namespace and not attempt to assign your own.

An example of handling namespace linkage for `name` and legacy `class` and `superclass` fields is provided in `torqueSim`.

Fields defined in a script class basically act like dynamic fields and thus end up requiring the use of `CustomFieldsInterface`.


