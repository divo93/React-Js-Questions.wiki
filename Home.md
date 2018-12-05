Welcome to the React-Js-Questions wiki!

1. Lifecycle methods of React.js
2. Output in the following cases, just a js question
   s = "10.2abc"
   parseInt(s) => 10
   pasreFloat(s) => 10.2
   + s => NaN

> The parseInt() and parseFloat() functions parse a string until they reach a character that isn't valid for the specified number format, then return the number parsed up to that point. However the "+" operator simply converts the string to NaN if there is an invalid character contained within it. Just try parsing the string "10.2abc" with each method by yourself in the console and you'll understand the differences better.
