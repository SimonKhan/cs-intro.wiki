Question: **whats the difference putting input(float()) vs float(input())**

To answer your question, you have to see what the functions for `input()` and `float()` are doing. You see, when you call a function, the syntax for that is defining it with a `def` and calling it with the parentheses "( )". When you see that, you know you are dealing with a function. Both `input()` and `float()` are functions that execute a certain piece of code. These functions can take inputs, and return outputs.

The answer to your question lies in the specific inputs and outputs of both of these functions. 

## Input()
For `input()`, this function can take at most one function parameter called 'prompt'. This is defined in the python documentation
[https://docs.python.org/3.5/library/functions.html#input](https://docs.python.org/3.5/library/functions.html#input)
the `input()` function uses this parameter called 'prompt' and displays it in the terminal when a user is about to enter something in the terminal.

Code (1a)
```python
input("Please enter number: ") # the input is a string "Please enter number: "
```

Output (1a) (Prompts user to enter something)
```
Please enter number: 
```

## Float()
For `float()` this function takes at most one function parameter called 'x'. This is defined in the python documentation
[https://docs.python.org/3.6/library/functions.html#float](https://docs.python.org/3.6/library/functions.html#float)

Essentially, this function takes in an input "x" and returns a floating point number from whatever x is. The input can be either a string representing a number, or an integer.

Code (1b)
```python
a = float("2.3") # the input here is a string "2.3" (as you can see by the quotation marks)
b = float(5) # the input here is an integer 5. (not a string since it does not have quotation marks)

print(a) # the output is a floating point number 2.3
print(b) # the output is a floating point number 5.0
```

Output (1b)
```
2.3
5.0
[Finished in 0.1s]
```

## input(float())

Question: what happens when you do ```input(float())```?

When seeing what's going on, break it up into different inputs and outputs.

1. when you call `float()` without any parameters, it will return a `0.0`.
2. you are taking the output of `float()` which is `0.0` and inputting it into `input()`.
3. Essentially, you are calling `input(0.0)`. Which is then prompting the user with a message saying
```0.0``` and waiting for a user response.

## float(input())

Question: what happens when you do ```float(input())```?

Again, let's break it up.

1. when calling `input()` without any parameters, you are prompting a user to enter something into the terminal without any prompt, and then **returning a string representation** of what that user typed in.
2. You are taking that string return value, and inputting it into `float()` which will convert a valid string data, into a floating point number.
3. Essentially, you are converting whatever the user inputs, into a floating point number. If a user types in the letter "c", your program will crash because Python does not know how to convert "c" into a decimal number.

