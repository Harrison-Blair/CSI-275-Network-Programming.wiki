**Problem Statement:** Since we will be using Python to implement network sockets and protocols, we want to make sure everyone is comfortable using the language. This assignment is intended to give students experience with some of the language’s basic concepts.

**Instructions:**
1. Your mission is to write a function that collects numeric inputs from the user, sorts them,
and prints the sorted numbers back to the console. In particular, your code should contain
two functions:
a. build_list(): This function should continuously collect input from the user until a
special input (such as the string “Done”) is provided. Each input is added to a list,
and the full list should be returned by the function.
b. sort_list(unsortedList): This function takes an unsorted list as input and sorts the
numbers contained in the list from lowest to highest (you can use the built-in
sort() function). The list should be modifiable directly as a parameter, so you
don’t have to return it explicitly.
2. Your code file must also have a “main” function of some sort that calls build_list(), calls
sort_list(), and then prints the sorted array.
3. Characters and strings should not be included in your list, so your code must perform
proper input validation to ensure your list only includes numbers (floats are okay).
Conditionals and exception handling could come in very handy here!