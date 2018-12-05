Welcome to the React-Js-Questions wiki!

1. Lifecycle methods of React.js
2. Output in the following cases, just a js question
  ` s = "10.2abc"`
   `parseInt(s) => 10`
   `pasreFloat(s) => 10.2`
   `+ s => NaN`

> The parseInt() and parseFloat() functions parse a string until they reach a character that isn't valid for the specified number format, then return the number parsed up to that point. However the "+" operator simply converts the string to NaN if there is an invalid character contained within it. Just try parsing the string "10.2abc" with each method by yourself in the console and you'll understand the differences better.

3. Difference between these two method calls
`s = () => {}
 s = ({}) => {}

4. Variable hoisting
`console.log(x)
 var x;
`
5. Type Coersion (automatic cast) "==". To avoid type coercion, "==="
`
123 == '123' // true
123 === '123' // false 

6 for...of
`for(let value of array)`

7 for...in
`
 for(let index in array)
 for(let a in object)
`