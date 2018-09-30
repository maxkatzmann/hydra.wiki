Welcome to the Hydra wiki!

In the following we explain how to use Hydra to create drawings in the hyperbolic plane.

### Getting Started with Hydra

Hydra interprets code line by line. You are allowed to have at most one statement in each line. Consequently, there is no need for an indicator (like `;`) to separate statements. For example, the following Hydra code defines a variable _a_ and assigns a value of _5.0_ to it.
```
var a = 5
```

On the other hand, the following statements would be invalid and can not be interpreted:
```
var = 5 var b = 0
var a
```

#### Variables

As we have seen above, variables are defined using the keyword `var`. Once a variable is defined, the value it contains can be accessed or new values can be assigned to it:
```
var a = 5
var b = a + 2
a = 2 * b
```
Note that you cannot assign a value to an undefined variable, which means you always need to define a variable using the `var` keyword, and assign an initial value to it, before further usage. It is, however, not allowed to define the same variable twice. Meaning the following code would lead to an error:
```
var a = 5
var a = 5
Error in line 1: Redefinition of : 'a'.
(Code was not interpreted.)
```