This command is short for "return" as found in many other languages, and does what you would expect from a return statement.

Because a method can be called to return information or return nothing (void), there are 2 ways you can use it

Returning nothing:
```
ret
```

and returning data:
```
ret :0
```
in the above context `:0` is the register/address you want to return.


###An example of the `re` statement:
```
set 1 VOR 0
pt 0
set :0 INT32 123
ret :0
```

### Break down
In this example, we want to set the global variable `1` to a 4 byte integer value of `123` returned from method 0

First of all we have to make a `pt`, and in this case we'll be using it as a method that returns our number.

We'll set this points ID at 0
```
pt 0
```

Next we'll need to create a variable for us to return

```
set :0 INT32 123
```

Note that we're using a private `:` variable, this ensures that the variable is in the methods context.

Now we will return our variable that we just created with the `re' statement

```
ret :0
```

Now that we have created our method that creates and returns our variable, let's use it!

The below code sets the global variable `1` to what the method 0 returns (our number `123`)
```
set 1 VOR 0
```
Note that the `0` is the assigned method number we gave it at the pt statement

