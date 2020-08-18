Welcome to the javascript-memo wiki!

# Variables, Types, and Collections

* Write code to create variables and initialize them correctly.
* Utilize strings, numbers, and dates effectively.
* Demonstrate awareness of type coercion and its effects.
* Distinguish truthy or falsy evaluations.
* Demonstrate data manipulation with arrays.
* Demonstrate how to operate the JSON object.

**Eight basic datatype:**  : string, number, BigInt, Boolean, null, undefined, object, symbol

1. string

const string1 = "A string primitive";
const string2 = 'Also a string primitive';
const string3 = `Yet another string primitive`;
const string4 = new String("A String object");

String conversion: It's possible to use String as a more reliable toString() alternative, as it works when used on null, undefined, and on symbols. F

1. number


1. BigInt
1. Boolean
1. null
1. undefined
1. object 

let o = {test:1};  typeof o > "object"
let o = [1,2]; typeof o > "object"

1. symbol