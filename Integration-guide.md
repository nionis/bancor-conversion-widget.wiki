# Introduction

Hey, my name is Steve and I am the creator of this project, in this guide I will be demonstrating how to integrate the widget in your own website. My goal was to build a widget that is easy to use (from a user's prospective) **and** integrate as a developer.
Steps:
1. Installation
2. Properties

# Installation

Depending on what web framework you use, the installation process may be different.
In this guide, I will be covering on how to install the widget in a vanilla environment.

## vanilla

Installing the widget is fairly easy when using vanilla, we simply include this line in an `.html` file.
```html
<script src="https://unpkg.com/bancor-conversion-widget@latest"></script>
```
Our browser will download this "script" and then load it, which will expose a `BancorConversionWidget` class in the global scope, making it accessible by JavaScript.
However we still need to tell the website to initialize the widget, and display it somewhere.
```html
  <body onload="render()">
    <script>
      const render = () => {
        new BancorConversionWidget({
          target: document.body,
          props: {},
        });
      };
    </script>
  </body>
```
Here is a breakdown of the above snippet:

* line 1: `onload="render()"` will trigger once the website has finished downloading our `scripts` and `body` has initialized.
* line 3: `render` function gets called once the website is initialized.
* line 4: `new BancorConversionWidget` will initialize our widget
* line 5: `target: document.body` displays the widget in `document.body`
* line 6: `props: {}` are properties that can modify the behavior of the widget, we will go more in depth on this later

The widget is now ready to use!

# Properties

In `line 6`, we can pass an object with properties that modify the widgets behavior, this includes different colors, initial token selection, affiliate information and more.

I will be demonstrating this by including an affiliate fee into our current example.
```html
  <body onload="render()">
    <script>
      const render = () => {
        new BancorConversionWidget({
          target: document.body,
          props: { // include affiliate
            affiliate: {
              account: "0xB9F0F9c5ac768F44dE84933a18aFA818abc65636",
              fee: 1
            }
          },
        });
      };
    </script>
  </body>
```
Here is a breakdown of the above snippet:

* line 8: `account` is the address the affiliate fee should be sent to
* line 9: `fee` is the **percentage** of total `BNT` converted that should go to the affiliate address, the maximum is `3%`

Now that we added an affiliate fee, every `BNT` conversion will reward you with `1%` of the total `BNT` converted.
You can find the full list of properties [here](https://github.com/nionis/bancor-conversion-widget#available-properties).

### Live examples:

- [vanilla](https://codesandbox.io/s/bancor-conversion-widget-in-vanilla-2q28g?fontsize=14&hidenavigation=1&theme=dark)
- [react](https://codesandbox.io/s/awesome-grass-e12df?fontsize=14&hidenavigation=1&theme=dark)
- [svelte](https://codesandbox.io/s/musing-dirac-8zmr9?fontsize=14&hidenavigation=1&theme=dark)


That's it! I hope you have found this guide helpful and feel free to open an issue if you have encountered any bugs.