# Introduction

Hey, my name is Steve and I am the creator of this project, in this guide I will be demonstrating how to integrate the widget in your own website. My goal was to build a widget that is easy to use **and** integrate, so I feel confident you will have no issues.

Steps:
1. Installation
2. Properties

# Installation

Depending on what web framework you use, the installation may be different.
In this guide, I will be covering on how to install the widget in a vanilla environment.

## vanilla

Installing the widget is fairly easy when using vanilla, we simply include this line in an `.html` file.
```html
<script src="https://unpkg.com/bancor-conversion-widget@latest"></script>
```
Our browser will download this "script" and then load it, which will expose a `BancorConversionWidget` class in the global scope, making it accessible by javascript.
However we still need to tell the website to initialise the widget, and display it somewhere.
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

* line 1: `onload="render()"` will trigger once the website has finished downloading our `scripts` and `body` has initialised.
* line 3: `render` function gets once the website is initialised.
* line 4: `new BancorConversionWidget` initialise our widget
* line 5: `target: document.body` the widget will display in `document.body`
* line 6: `props: {}` props are properties that can modify the behaviour of the widget, we will go more in depth on this later on

This will initialise our widget and display it!

# Properties

In `line 6`, we can pass an object with properties that modify the widgets behaviour, this includes different colours, initial token selection, affiliate info and more.

I will demonstrating by including an affiliate fee into our current example.
```html
  <body onload="render()">
    <script>
      const render = () => {
        new BancorConversionWidget({
          target: document.body,
          props: { // include custom properties
            account: "0xB9F0F9c5ac768F44dE84933a18aFA818abc65636",
            fee: 1
          },
        });
      };
    </script>
  </body>
```
Here is a breakdown of the above snippet:

* line 7: `account` which address the affiliate fee should be sent to
* line 8: `fee` how much **percent** of `BNT` converted should go to the affiliate address, maximum is `3%`

We have now added an affiliate fee, every `BNT` conversion will reward you with `1%` of the total `BNT` converted.
You can find the full list of properties [here](https://github.com/nionis/bancor-conversion-widget#available-properties).

Thank you