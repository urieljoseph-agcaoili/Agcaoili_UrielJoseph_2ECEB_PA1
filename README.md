# Agcaoili_UrielJoseph_2ECEB_PA1

# ECE2112

The codes made for this project was created using the coding software python.

## A. WORD ROTATION PROBLEM
Create a function that accepts a non-empty string, then moves the first character of the string to the end while keeping the remaining characters in their original order. The capitalization of every character just not be affected.

## Code Process:

First A function is defined which takes a string of text. The next line of code then moves the first letter/character to the end while not affecting the order of the other letters/characters and its capitalization. The manipulated string of text is then returned after it is done.
```python
def rotate_word(text):   #Defines a function named rotate_word() where it takes the string "text" for sorting.
    return text[1:] + text [0]   #Gets the first character of the string and puts it in the end of the string.
```

These lines of codes are examples to test the output of the written code when ran.
```python
rotate_word("python")   #Example 1
rotate_word("logic")   #Example 2
rotate_word("Code")   #Example 3
rotate_word("A")   #Example 4
```
## B. Username Builder Problem
Create a function that creates a username by accepting two strings: first_name and last_name. The function must also convert all letters to lowercase, remove all spaces, and join the first and last name using a period (.).

## Code Process:

The function is defined to take the first name and last name of the user to be generated as a username. The next two lines of codes then changes the first name and last name to lowercase and removes any spaces in them. The first and last name is then returned combined with a period between them.
```python
def make_username(first_name, last_name):   #Defines a function named make_username() that takes the first name and last name of the user for username generation.
    first_name = first_name.lower().replace(" ", "")   #Changes the first name to lowercase and removes any spaces in the name.
    last_name = last_name.lower().replace(" ", "")   #Changes the last name to lowercase and removes any spaces in the name.
    return first_name + "." + last_name   #Combines the first and last name with a period in between them.
```

These lines of codes are examples to test the output of the written code when ran.
```python
make_username("Ada", "Lovelace")   #Example 1
make_username("Alan", "Turing")   #Example 2
make_username("Ana Maria", "De Leon")   #Example 3
```

## C. Bookend Swap Problem
Create a function that accepts a list containing at least two elements and unpacks the list into three variables: first, middle, last. Using the three variables return a new list where the first and last elements have swapped positions, while the middle elements remain unchanged.

## Code Process:

A function if defined to get a list of atleast two elements to be manipulated, the first, middle and last elements in the list are then defined by the next line of code. The list is then returned swapping the places of the first and last elements while not affecting the order of the middle elements in the list.
```python
def swap_bookends(items):   #Defines a function that is named swap_bookends() which takes a list of atleast two elements.
    first, *middle, last = items   #Defines the first, middle and last elements of the list.
    return [last, *middle, first]   #Swaps the places of the first and last elements in the list.
```

These lines of codes are examples to test the output of the written code when ran.
```python
swap_bookends([1, 2, 3, 4, 5, 6])   #Example 1
swap_bookends(["red", "green", "blue"])  #Example 2
swap_bookends([8, 3])   #Example 3
```

## Version:
* 0.1 - initial code and readme file.

## Author
Uriel Joseph T. Agcaoili
