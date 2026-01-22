## What are typed values?

Typed values are variables that express a type name. Adding a type to a variable alters both its behaviour and storage compared to the standard variables in torque (which practically are always strings).

Typed values also combine with the [[Tuples extension]] so you can easily assign values to any typed variable without needing to use strings.

## How do I define them?

Simply add a `: TypeName` onto the end of the variable when declaring it. The type will persist through the current scope; i.e. if you define `%v : TypePoint3F` it will stay as a `Point3F` inside the function.

For example:
```
%v : TypePoint3F = 1,2,3;
%v *= 2; // %v is now 2,4,6 and still TypePoint3F
```

If you have variables of two types, e.g. `TypePoint4F` and `TypePoint3F` it will try and cast the value to the appropriate variable type, i.e.:

```
%a : TypePoint3F = 1,2,3;
%b : TypePoint4F = "1 2 3 4";

%b = %a; // %b is now 1,2,3,0 and still TypePoint4F
```

When using the array syntax, you need to first define a type for the base name. After that, any array expression using that variable will use the desired type.

```
%a : TypePoint3F;
%a[123] = 1,2,3; // %a[123] i.e. %a123 is now 1,2,3 and TypePoint3F
```

## How do I define them... in objects?

In Torquescript, field types in objects could only be defined in C++, and they didn't work with dynamic fields. In Korkscript, dynamic fields can now be assigned types.

Typed dynamic fields mostly work the same as their static counterparts. In order to define them, simply use the following syntax when creating an object:

```
%foo = new ScriptObject() {
   a : TypePoint3F = 1,2,3;
};
echo(%foo.a * 2); // should ideally print 2 4 6
```

Currently this is the only way to add dynamic typed fields onto an object.

