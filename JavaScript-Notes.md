JavaScript is a language used to make websites interactive. Used both in client and server-side but mostly on client-side. Javascript is bit quirky and this will be used as personal learning and reference note for this language. Most of the stuff is already present in Mozilla developer site however this is for mental indexing of all the concepts

<h3> Adding JS to Website </h3>
There are two ways to add JS to the website on is adding code directly to Html page and the other is by linking the site. It's important to note that injecting js into HTML is extremely frowned upon and an inefficient way of making a website.

internal addition of js is like this


```javascript
<html>
<script>
    document.addEventListener("DOMContentLoaded", function() {
        function createParagraph() {
            let para = document.createElement('p');
            para.textContent = 'You clicked the button!';
            document.body.appendChild(para);
        }

        const buttons = document.querySelectorAll('button');

        for(let i = 0; i < buttons.length ; i++) {
            buttons[i].addEventListener('click', createParagraph);
        }
    });


</script>
</html>
```


External way of adding js is using 

```javascript
<script src="script.js" defer></script>
```
This is the way to add js


<h3> Script Loading </h3>

A webpage is loaded in the order in which it is read therefore if we load a JS script before the rest of HTML is loaded the website may not behave as intended. Especially if you load JS before the end of `<head>` tag in an Html.
In our internal js code above we saw a line like this

```javascript
document.addEventListener("DOMContentLoaded", function() {
  ...
});
```
Here an event listener listens for DOM content loaded fully event and then only will it proceed with execution of the rest of the code.

In external js, an old way was to add js code at end of Html however this will make the website slow in large sites. So modern techniques were introduced like `async` and `defer`.

<h3> async and defer</h3>

Look at the code

```javascript
<script src="script.js" defer></script>
```
Here we used a term called defer. Async and defer means that the script loading will happen in a different thread and normal rendering of page is not hampered. There is some difference in behavior between the two.

1. `async` means that scripts will be downloaded without preventing the render of HTML. And once the cript has downloaded it will immediately run. However, if we have say multiple scripts to download like in example:

```javascript
<script defer src="js/vendor/jquery.js"></script>

<script defer src="js/script2.js"></script>

<script defer src="js/script3.js"></script>

```
async doesn't guarantee in what order the scripts will be downloaded and run. So it may download script2 first and run it before downloading jquery.js. This means if script2.js was dependent on some stuff from jquery.js it will throw an error as script2.js ran before jquery.js was loaded. 

2. `defer` means that the script will be downloaded without preventing render of HTML. But the scripts will be downloaded in order in which it was read and the execution of the script will happen once the complete scripts have been downloaded and DOM is created. This means if there are scripts that have dependencies all the scripts will be loaded before execution preventing an error.

So if you have scripts that are independent of dependencies and must execute immediately use `async` else if complete loading of all scripts and DOM is required use defer 

Next [var, let and Hoisting - Variable declaration](https://github.com/sachsom95/Dublin_bus_official/wiki/Var,-let-and-Hoisting---Variable-declaration-in-Js)