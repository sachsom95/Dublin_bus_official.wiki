<h3> Js Variables var and let </h3>

There seem to be two ways of declaring a variable using the keyword `var` and `let`. Both the keyword have certain differences. var is an old way of js and has some unusual quirks so unless you want to support all javascript use the `let` to declare variables.

An example will show how bewildering var is:
```javascript
name = 'sachin'

    some code

var name;
```
here we see that we first assigned name then declared the variable and it will work. Something not normal in regular programming languages. This is due to `hoisting`.

<h3> Hoisting </h3>

Hoisting in simple terms is that the program will automatically put initialization code to the top of the current scope. So if you initialize a variable say var x at end of function. It's as if it was initialized at top. Note that I said variable initialization and not assignment. That means if we put at end of function var x =7. Hoisting will make it look as if var x; at top of program and initialization will happen only at the end. This is pain of using var instead of `let`. `let doesn't allow hoisting`.


Now next weird quirk of var is that it allows multiple initializations of same variable example

```
var name = 'sachin'
var name = `potato`
```
is valid unlike many programming languages where we have something like this
```java
String name = 'sachin'
name = 'potato'
```

All these issues can be avoided if we simply use `let`


