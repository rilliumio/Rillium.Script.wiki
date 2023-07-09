Variables are declared using the `var` keyword.

```ts
// Declares an uninitialized variable.
var x;

// Once declared the variable can be set. 
x = 1.1;

// An example of declaration and initialization in one statement.
var x = 1.1;
```

## Strings
Strings can be initialized using `"` or a `'`.
```ts
var foo = "foo";
var bar = 'bar';
return foo + bar; // foobar
```
Try it out: https://dotnetfiddle.net/VTwh3e

## Arrays
Arrays support are initialized using the following syntax:
```ts
 var x = [2,4,8];
 return x.Length; // 3
```
In the above example, `Length` is a property on the array to get the length. The following properties and methods are available on an array.

|Name| Type | Descriptions|
|-|-|-|
|Length| Property | Returns the number of elements in the array.|
|Sum|Function | Returns the sum of all values in the array. |
|Average|Function | Returns the average of all values in the array. |
|Min|Function | Returns the minimum value in the array. |
|Max|Function | Returns the maximum value in the array. |

Try it out: https://dotnetfiddle.net/KDkDYd
