In the old days, you could just include a `<script>` tag in the header of your webpage, and your JavaScript would run as intended. These days, we **preprocess our JavaScript** in order to access experimental features and language extensions like JSX.

### Babel
* Babel is the main tool used to preprocess JavaScript.
* Babel is a highly configurable compiler that lets you use experimental features and extensions, compiling down into older versions of JavaScript that can be supported on a wider range of platforms.
* Babel enables debugging of the original source code by including source maps with the compiled JavaScript.
* JavaScript interpreters will run the compiled code, but map it to the source code in the debugger so that you can debug the source code instead of the (generally quite ugly) compiled output.

### Babel Configuration
* Configure Babel by including a `.babelrc` file in the root directory of your project
* React Native takes care of properly configuring babel for you, so you generally won't need to create a `.babelrc`
