First, we need to install the package to our project folder:

`npm init -y && npm i interact.web.htjs`

Next, we need to create a file—I recommend naming it `index.js`.

Now we can import the features we need:

```javascript
const { Button } = require("interact.web.htjs")
```

This allows us to use the `Button` class for our button.

`Button` contains three parts:

1. `text`
2. `listener`
3. `options`

By default, the text of the button is `Button1`. The next button we create shows `Button2`, the next `Button3`, etc. This is fine for our example, but you can—and should—always create a string of your own.

The next is `listener`. It runs when the button is clicked. For the sake of this wiki page's brevity, let's omit that out, too.

Now for `options`. The only option we have is `pureText`, which is by default `false`. It means the content shown for the button cannot contain any HTML elements, e.g. like `<button><a href="https://example.com">Button1</a></button>`. `false` can potentially allow bugs, and if we want the content of the button to include any user input, we should enable `pureText` with `true`. So, since we like our visitors, we will set `pureText` to `true` instead.

That gives us the following code:

```javascript
const { Button } = require("interact.web.htjs")
new Button(undefined, undefined, { pureText: true })
```

🎉 Tada! Now we have a button that shows "Button1" in plain, black Arial text.