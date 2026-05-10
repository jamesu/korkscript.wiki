Korkscript is a scripting language based on the original TorqueScript, adding various improvements while maintaining compatibility with older scripts.

For now this wiki describes extensions added onto TorqueScript. If you need an overview of the original language, [The Torque2D Wiki](https://github.com/TorqueGameEngines/Torque2D/wiki/Scripting-Tutorial) has an excellent overview.

## Extensions

The following extensions are available:

* [[Typed values extension]]
* [[Tuples extension]]
* [[Exceptions extension]]
* [[Fibers extension]]
* [[Signals extension]]
* [[Classes extension]]
* [[Advanced fields extension]]
* [[Eggscript string interpolation]]

## Embedding

A lower level API as well as a more C++ focussed api derived from the original Torque bindings is provided. 
Starting points for embedding are:

* [Basic embedding example](Embed-Example)
* [Defining new functions](Embed-Functions)
* [Defining new classes](Embed-Classes)
* [Defining new types](Embed-Types)

## Is it usable?

Korkscript currently has an extensive API to embed into a project. However there are still a few issues with the design of the API remaining, so use at your own risk.
