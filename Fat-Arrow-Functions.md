* The **fat arrow** `=>` is used to define anonymous functions.
* There are two important differences in the behavior of these functions, compared to functions defined with `function`.

### Comparison
1. The binding for the keyword this is the same outside and inside the fat arrow function. This is different than functions declared with function, which can bind this to another other object upon invocation.
2. fat arrow functions don't have an arguments object defined. You can achieve the same thing using the **spread syntax**: `(...args) => doSomething(args[0], args[1])`.

### Variation
* If the function takes exactly one parameter, the parentheses can be omitted: `x => Math.pow(x, 2)`. 
* Any other number of arguments will need parentheses: `(x, y) => Math.pow(x, y)`.
* If the function body is not wrapped in curly braces (as in the previous sentences), it is executed as an expression, and the return value of the function is the value of the expression
* The function body can be wrapped in curly braces to make it a block, in which case you will need to explicitly `return` a value, if you want something returned

[Try it here](https://mithlesh-kumar.github.io/arrow.html)