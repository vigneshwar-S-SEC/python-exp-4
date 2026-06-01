# MODULE-4

---

# EXP NO:1 PYTHON PROGRAM TO CREATE A DICTIONARY OF REVERSED WORDS

## AIM:
To write a Python program that takes a string of words as input and creates a dictionary where each word is a key and its reversed string is the corresponding value.

## Algorithm:
1. Start.
2. Read a string input from the user and store it in the variable `text`.
3. Split the `text` into a list of words using a space as the separator and store it in `words`.
4. Initialize an empty dictionary called `word_dict`.
5. Iterate through each `word` in the `words` list using a for loop.
6. Inside the loop, reverse the `word` using string slicing (`word[::-1]`) and add the key-value pair to `word_dict` using the `update()` method.
7. After the loop completes, print the resulting dictionary.
8. Stop.

## PROGRAM:

```python
text = input()
words = text.split(' ')
word_dict = dict({})
for word in words:
    word_dict.update({word: word[::-1]})
print("The obtained dictionary is d = ", word_dict)
```

## Output:

<img width="1250" height="140" alt="image" src="https://github.com/user-attachments/assets/e509ef35-5772-4ecb-8617-0498b9e11f8f" />


## RESULT:
Thus, the Python program to create a dictionary of words and their reversed forms was executed and verified successfully.

---

---

# EXP NO:2 PYTHON PROGRAM TO GUESS A NUMBER USING CUSTOM EXCEPTIONS

## AIM:
To write a Python program that creates and handles user-defined exceptions to guide a user in guessing a predefined target number.

## Algorithm:
1. Start.
2. Define a custom exception class `TooLarge` that inherits from the base `Exception` class.
3. Define a custom exception class `TooSmall` that inherits from the base `Exception` class.
4. Read an integer input from the user and store it in the variable `user_guess`.
5. Initialize a variable `target_number` with a predefined value (e.g., 10).
6. Enter a `try` block to evaluate the user's guess.
7. If `user_guess` is greater than `target_number`, raise the `TooLarge` exception.
8. If `user_guess` is less than `target_number`, raise the `TooSmall` exception.
9. If neither condition is met (meaning the guess is correct), print a congratulatory message.
10. Use an `except` block to catch the `TooLarge` exception and print "This value is too large, try again!".
11. Use an `except` block to catch the `TooSmall` exception and print "This value is too small, try again!".
12. Stop.

## PROGRAM:

```python
class TooLarge(Exception):
    pass
class TooSmall(Exception):
    pass

user_guess = int(input())
target_number = 10

try:
    if user_guess > target_number:
        raise TooLarge
    
    if user_guess < target_number:
        raise TooSmall
    else:
        print("Congratulations! You guessed it correctly.")
except TooLarge:
    print("This value is too large, try again!")
except TooSmall:
    print("This value is too small, try again!")
```

## Output:

<img width="582" height="162" alt="image" src="https://github.com/user-attachments/assets/eca2c194-ae39-4881-814c-f9eb79ee5b1e" />


## RESULT:
Thus, the Python program to handle custom exceptions for a number guessing game was executed and verified successfully.

---


---

# EXP NO:3 PYTHON PROGRAM TO FIND THE LONGEST WORD IN A FILE

## AIM:
To write a Python program that creates a file with given content, reads from it, and finds the longest word in the file.

## Algorithm:
1. Start.
2. Define a function `create_file` that takes a file path and content, opens the file in write mode, and writes the content to it.
3. Define a function `find_longest_word` that takes a file path as its argument.
4. Inside the function, open the file in read mode.
5. Read the first line of the file and split it into a list of words.
6. Initialize a variable `largest` to 0 and an empty string `word` to store the longest word found.
7. Iterate through each word in the list using a for loop.
8. Check if the length of the current word is greater than `largest`. If true, update `largest` with the new length and update `word` with the current word.
9. Return the longest word found after the loop finishes.
10. Stop.

## PROGRAM:

```python
def create_file(file_path, content):
    with open(file_path, 'w') as file:
        file.write(content)

def find_longest_word(file_path):
    with open(file_path, 'r') as file:
        line = file.readline()
        words_list = line.split()
        largest = 0
        word = ''
        for current_word in words_list:
            if len(current_word) > largest:
                largest = len(current_word)
                word = current_word
        return(word)
```

## Output:

<img width="517" height="226" alt="image" src="https://github.com/user-attachments/assets/fc341f95-dfa9-4678-a877-3af7d1cfbc23" />


## RESULT:
Thus, the Python program to create a file and find the longest word within it was executed and verified successfully.

---

---

# EXP NO:4 PYTHON PROGRAM TO IMPLEMENT A SIMPLE CALCULATOR CLASS

## AIM:
To write an object-oriented Python program that implements a simple calculator class to perform basic addition and subtraction operations based on user choices.

## Algorithm:
1. Start.
2. Define a class named `calculator`.
3. Inside the class, define a method `setvalues` to read two integers from the user and store them as instance variables `val1` and `val2`.
4. Define a method `add` to return the sum of `val1` and `val2`.
5. Define a method `sub` to return the difference between `val1` and `val2`.
6. Create an object `calc` of the `calculator` class and call the `setvalues` method to initialize the numbers.
7. Read a string input from the user and store it in the variable `choice`.
8. Enter an infinite `while` loop to repeatedly process user choices.
9. Inside the loop, check the value of `choice`:
   - If it is '1', call the `add` method and print the result.
   - If it is '2', call the `sub` method and print the result.
   - If it is '0', print "Exiting!" and break out of the loop.
   - For any other input, print "invalid choice".
10. Read the next `choice` at the end of the loop iteration to continue the process.
11. Stop.

## PROGRAM:

```python
class calculator:
    def setvalues(self):
        self.val1 = int(input())
        self.val2 = int(input())
    def add(self):
        return (self.val1 + self.val2)
    def sub(self):
        return (self.val1 - self.val2)

calc = calculator()
calc.setvalues()
choice = input()
while (True):
    if (choice == '1'):
        print("Result: ", calc.add())
    elif (choice == '2'):
        print("Result: ", calc.sub())
    elif (choice == '0'):
        print("Exiting!")
        break
    else:
        print('invalid choice')
    choice = input()
```

## Output:

<img width="269" height="224" alt="image" src="https://github.com/user-attachments/assets/7e8b1dc1-ec70-457a-89fe-a71874fcc12f" />


## RESULT:
Thus, the object-oriented Python program to implement a simple calculator was executed and verified successfully.

---

---

# EXP NO:5 PYTHON PROGRAM TO IMPLEMENT A STUDENT CLASS

## AIM:
To write an object-oriented Python program that creates a student class, initializes attributes using a constructor, and displays the student details.

## Algorithm:
1. Start.
2. Define a class named `student`.
3. Define an `__init__` method (constructor) to initialize the instance variables `student_id` and `student_name`.
4. Define a `display` method to print the student's ID and name with appropriate labels.
5. Read two input values from the user representing the student ID and student name.
6. Create an object `student_obj` of the `student` class, passing the user inputs to the constructor.
7. Call the `display` method using `student_obj` to print the initialized details.
8. Stop.

## PROGRAM:

```python
class student:
    def __init__(self, student_id, student_name):
        self.student_id = student_id
        self.student_name = student_name
        
    def display(self):
        print("Original attributes and their values of the Student class:")
        print("Student id:", self.student_id)
        print("Student Name:", self.student_name) 

student_obj = student(input(), input())
student_obj.display()
```

## Output:

<img width="1127" height="267" alt="image" src="https://github.com/user-attachments/assets/42837d0e-13e6-4952-8ec9-85236732c8f9" />


## RESULT:
Thus, the object-oriented Python program to implement a student class and display its attributes was executed and verified successfully.

---
