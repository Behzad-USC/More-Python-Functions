## Overview
This project focuses on fundamental Python programming concepts, including iteration, string manipulation, and conditional logic.

## Academic Context
This project was completed as part of DSCI 510 – Principles of Programming for Data Science at the University of Southern California. The assignment specification and starter code were provided by the course instructor. All implementation and logic are my own.

## Files
More_Python_Funsctions.ipynb: Contains implementations of all required functions

## Implemented Functions

1. Function 1: fibonacci(n: int)<br>
This function returns the n-th Fibonacci number. The Fibonacci sequence starts with 0 and 1, and each subsequent number is the sum of the previous two.

2. Function 2: check_email_registration(email: str)<br>
This function takes an email address as input and performs the following checks:
- If the domain of the email belongs to usc.edu, the function returns the username part of the email with a greeting “Trojan {username}”. 
- If the domain of the email belongs to ucla.edu, the function returns the username part of the email with the greeting “Bruin {username}”. 
- Finally, if the domain does not match any of the predefined domains, the function returns “not registered”

3. Function 3: create_fancy_username(username: str)<br>
This function takes a username as input and replaces certain characters with digits or special characters that resemble them visually. 
However, replacements only made on the even occurrence of those characters in the username, not the odd occurrences. In other words, the first time you see a character that can be replaced, we won’t change it. The second time you see a character that can be replaced, you should, and so on. The input will always be lower-cased.
