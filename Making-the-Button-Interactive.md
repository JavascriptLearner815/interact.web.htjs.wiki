Now that we have a button shown up on the screen, it doesn't really do much. We can click on it all we want, but nothing happens.

Let's dive back into the `Button` class internals again:

```javascript
class Button {
  constructor(text = `Button${buttonIDGenerator.next().value}`, listener = undefined, options = { pureText: false }) {
    // ...
  }
}
```

So far, we only have this code:

```javascript
const { Button } = require("interact.web.htjs")
new Button(undefined, undefined, { pureText: true })
```

`text` is `Button[index]` by default, and we're letting that slide. This is fine behavior for teaching purposes, but you should always add your own string to `text` outside of this wiki.

`listener` wasn't set before. Remember, that runs when the button is clicked. It's very obvious that we need to set that.

This code would log `"Hello World"` to the console when its arrow function is run:

```javascript
() => console.log("Hello World")
```

This is perfect for our listener:

```javascript
const { Button } = require("interact.web.htjs")
new Button(undefined, () => console.log("Hello World"), { pureText: true })
```

Now `Button1` logs `"Hello World"` to the console when it is clicked. Great.

## Checking Two Buttons

Now, what if we want to have two buttons linked to two variables, and log `"Hello World!!!"` when both are turned on?

This is as simple as it seems:

```javascript
const { Button } = require("interact.web.htjs")
let button1var = false
let button2var = false
new Button(undefined, () => button1var = !button1var, { pureText: true })
new Button(undefined, () => button2var = !button2var, { pureText: true })
// ???
```

Now we need to check if both variables are `true` everytime we click on either button. Small functions are great for this:

* `handleButtonClick(buttonVar)`
  * `toggle(variable)`
  * `checkButtonVars()`

```javascript
const { Button } = require("interact.web.htjs")
let button1var = false
let button2var = false
new Button(undefined, () => handleButtonClick(button1var), { pureText: true })
new Button(undefined, () => handleButtonClick(button2var), { pureText: true })
function handleButtonClick(buttonVar) {
  toggle(buttonVar)
  checkButtonVars()
}
function toggle(variable) {
  // ...
}
function checkButtonVars() {
  // ...
}
```

Now we have the variables coupled to their corresponding buttons with a check after toggling the variable on button click. Now we need to actually write the toggling/checking functions.

```javascript
const { Button } = require("interact.web.htjs")
let button1var = false
let button2var = false
new Button(undefined, () => handleButtonClick(button1var), { pureText: true })
new Button(undefined, () => handleButtonClick(button2var), { pureText: true })
function handleButtonClick(buttonVar) {
  toggle(buttonVar)
  checkButtonVars()
}
function toggle(variable) {
  variable = !variable
}
function checkButtonVars() {
  if (button1var && button2var) console.log("Hello World!!!")
}
```

Now, if we click both `Button1` AND `Button2` AN ODD NUMBER OF TIMES EACH, `"Hello World!!!"` is logged to the console.

### Making It Even More Human-Readable

The best way to make your code even more human-readable is to extract each and every thing that does a new action into small functions, as well as good variable and function names, with comments if all else fails.

Here is our new implementation with more small functions:

```javascript
const { Button } = require("interact.web.htjs")
let button1TurnedOn = false
let button2TurnedOn = false
createButtons()
function createButtons() {
  new Button(undefined, () => handleButtonClick(button1var), { pureText: true })
  new Button(undefined, () => handleButtonClick(button2var), { pureText: true })
}
function handleButtonClick(buttonVar) {
  toggle(buttonVar)
  checkButtonVars()
}
function toggle(variable) {
  variable = !variable
}
function checkButtonVars() {
  if (button1var && button2var) console.log("Hello World!!!")
}
```

Now, when I read this code with the small functions collapsed, this is what I see:

```javascript
const { Button } = require("interact.web.htjs")
let button1TurnedOn = false
let button2TurnedOn = false
createButtons()
function createButtons() {...}
function handleButtonClick(buttonVar) {...}
function toggle(variable) {...}
function checkButtonVars() {...}
```

I don't care about the functions. And plus, if a function has an error, I can easily debug each and every one without the huge pain of testing a whole large function.