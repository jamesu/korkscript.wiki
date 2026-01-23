## Whats string interpolation

Essentially this just means you can stick expressions inside strings like in other languages such as ruby.

For example:

```
	%expr = 123;
	%blank = $"";
	%literal = $"abc";
	%expr1 = $"{123}";
	%expr2 = $"{%expr}";
	%expr3 = $"abc {123} def";
	%expr4 = $"abc {123} def {456}";
	%expr5 = $"abc { "string1" } def { "string2" }";
	%expr6 = $"abc { $"string1" } def { $"string2" }";
	%expr7 = $"abc { $"strin{GAH}g1" } def { $"string{2}" }";
```

This is implemented mainly in the lexer which basically converts it to something like:

`%expr7 = "abc" @ " " @ "strin" @ GAH @ "g1" @ " def " @ string @ 2;`

Regular parsing rules still apply so if you are doing any math within expressions you should enclose them in parenthesis e.g.:

```
%expr = "We have {(1 + 2)} eggs."; // good idea
%expr = "We have {1 + 2} eggs.";   // bad idea
```
