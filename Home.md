Welcome to the javascript-memo wiki!

# Variables, Types, and Collections

* Write code to create variables and initialize them correctly.
* Utilize strings, numbers, and dates effectively.
* Demonstrate awareness of type coercion and its effects.
* Distinguish truthy or falsy evaluations.
* Demonstrate data manipulation with arrays.
* Demonstrate how to operate the JSON object.

 En JavaScript, il y a 6 types de données **primitives**: String, Number, Boolean, Null, undefined, Symbol (nouveauté d'ECMAScript 2015).

**Eight basic datatype:**  : string, number, BigInt, Boolean, null, undefined, object, symbol

## string

`const string1 = "A string primitive";
 const string2 = new String("A String object");`

String conversion: It's possible to use String as a more reliable toString() alternative, as it works when used on null, undefined, and on symbols. F

## number

The JavaScript Number type is a double-precision 64-bit binary format IEEE 754 value, like double in Java or C#. 
The largest value a Number can hold is about 1.8×10308. Numbers beyond that are replaced with the special Number constant Infinity.

`let n = 10; let d = 10 / 3 => 3.333333;`

## BigInt

A BigInt is created by appending n to the end of an integer literal — 10n — or by calling the function BigInt().

## Boolean
## null
## undefined
## object 

`let o = {test:1};  typeof o > "object"`
`let o = [1,2]; typeof o > "object"`

## symbol 