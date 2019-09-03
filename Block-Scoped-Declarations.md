* Instead of using `var` to declare local variables, we use `const` and `let`.
* The main difference is that `var` is scoped to a function, while `const` and `let` are scoped to a block.

###  let
* `let` allows you to declare variables that are limited to a scope of a block statement, unlike the `var` keyword, which defines a variable globally, or locally to an entire function regardless of block scope
* Redeclaring the same variable within the same function or block scope raises a `SyntaxError`.
* Unlike variables declared with `var`, which will start with the value `undefined`, `let` variables are not initialized until their definition is evaluated. Accessing the variable before the initialization results in a `ReferenceError`. The variable is in a **temporal dead zone** from the start of the block until the initialization is processed.

### const
* variables declared with `const` can only be assigned a value once
* Assigning another value to the same name will throw a compiler error.
* Note that if the value assigned to a `const` variable is an object or array, the object or array may still be modified.
* It's only the variable name that is bound permanently -- the value itself is still mutable.

[Try it here](https://mithlesh-kumar.github.io/bsd.html)