## What are tuples

Tuples are ordered collections of value types e.g. `1,2,3` or `%a, %b, %c`. They designed to be used in assignments in order to avoid unnecessary string conversions. e.g.:

```
%a = 1,2,3;
%obj.field = 4,5,6;
```

If you assign a tuple to an untyped variable, all elements except the first will be dropped. e.g.

```
%newStr = lemon, giraffe; // sets %newStr to lemon
```

Tuples currently cannot be used in math expressions as there is no wrapper for tuples to be used in such expressions. e.g. you can't do something like:

```
%a = (1,3,4) * (5,6,7);
```

Instead use something like:

```
%a : TypePoint3F = 1,3,4;
%b : TypePoint3F = 5,6,7;
%c = %a * %b; // %c will now be "5 18 28"
```
