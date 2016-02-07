In PASM there is a consistent number called `CurrentLine` that determines what line of code the engine will execute, and every time a line is finished that number increases by 1.

When moving through code we need it to jump back and forth between lines without using a conventional method, for example a for loop where we need to still be in the method context and jump back and forth in the method.

This is where the `mov` command comes in use, the only parameter it takes in is the `pt` (point) in which you want to move to.

Unlike the call command, it doesn't create a new method context, so it just moves the CurrentLine to where the given point is.

### Example of the mov command
The example PASM code below contains 1 method, it creates a variable and prints it out to the console.

```
im Standard
call 1
pt 1
set 0 INT32 123
calib Standard cout_num :0
re
```

When we run this code we would expect it to print out the number `123` once... Right?

Well what we get is that it prints the number `123` out twice (not what we want)

#####Breaking down the problem
When we jump into the method we're using the call command and creating a new instance, when we hit the re statement we return back to the call statement and keep going, hence executing the code a second time.

An easy way to stop this is creating another point (pt) and using it as an escape for the mov command.

The fixed code should look like this:
```
im Standard
call 1
mov 0
pt 1
set :0 INT32 123
calib Standard cout_num :0
re
pt 0
```

The mov command isn't just for escapes it's used in loops and if statements/logic.
