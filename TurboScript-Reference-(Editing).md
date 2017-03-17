Editing... :construction:

This part of the TurboScript section serves as a repository of facts about the TurboScript language. Read more [about this reference](About-this-reference).
# Global Objects
This chapter documents all the TurboScript standard built-in objects, along with their methods and properties.

| Icon |   Meaning   |
| ---- | ----------- |
| 🍼   | Need improvement |
| 🚧   | Implementing |
| 🕥   | Planned |
| ❗️   | Bug in Implementation |
| 👎   | Not usable |
| ❌   | Removed |
| ⚠️   | Deprecated |

## Value properties
These global properties return a simple value; they have no properties or methods.

* [Infinity](Infinity) 🕥 
* [NaN](NaN) 🕥
* [undefined](undefined) 🕥
* [null](null) literal

## Function properties
These global functions—functions which are called globally rather than on an object—directly return their results to the caller.

* [isFinite()](isFinite) 🕥
* [malloc()](malloc)
* [free()](free)

## Fundamental objects
These are the fundamental, basic objects upon which all other objects are based. This includes objects that represent general objects, functions, and errors.

* [Object](Object) 🕥
* [Function](Function)
* [boolean](boolean)
* [Error](Error) 🕥
* [InternalError](InternalError) 🕥
* [RangeError](RangeError) 🕥
* [ReferenceError](ReferenceError) 🕥
* [SyntaxError](SyntaxError) 🕥
* [TypeError](TypeError) 🕥

## Numbers and dates
These are the base objects representing numbers, dates, and mathematical calculations.

* [int/uint](integer)
* [float](float)
* [Math](Math) 🚧 
* [Date](Date) 🕥

## Text processing
These objects represent strings and support manipulating them.

* [string](string)

## Indexed collections
These objects represent collections of data which are ordered by an index value. This includes (typed) arrays and array-like constructs.

* [Array](Array) 🚧 
* [Int8Array](Int8Array) 🚧 
* [Uint8Array](Uint8Array) 🚧 
* [Uint8ClampedArray](Uint8ClampedArray) 🚧 
* [Int16Array](Int16Array) 🚧 
* [Uint16Array](Uint16Array) 🚧 
* [Int32Array](Int32Array) 🚧 
* [Uint32Array](Uint32Array) 🚧 
* [Float32Array](Float32Array) 🚧 
* [Float64Array](Float64Array) 🚧 

## Keyed collections
These objects represent collections which use keys; these contain elements which are iterable in the order of insertion.

* [Map](Map) 🕥
* [Set](Set) 🕥
* [WeakMap](WeakMap) 🕥
* [WeakSet](WeakSet) 🕥

## Vector collections
SIMD vector data types are objects where data is arranged into lanes.