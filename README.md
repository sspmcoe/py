# Python Practical Questions with Code 

## 1. Swap Two Numbers (Without Third Variable) 
Write a program to swap two numbers without using third variable. 
```python
a = int(input("Enter first number: ")) 
b = int(input("Enter second number: ")) 

a = a + b 
b = a - b 
a = a - b 

print("After swapping:") 
print("a =", a) 
print("b =", b) 
```
 Concept: operators + logic 
 Viva: "Without temp variable kaise swap kiya?" 

##  2. Check Positive, Negative or Zero 
Write a program to check whether a number is positive, negative, or zero. 
```python
num = int(input("Enter number: ")) 
if num > 0:
print("Positive") 

elif num < 0: 
print("Negative") 
else: 
print("Zero") 
```

##  3. Factorial of Number 
Write a program to find factorial of a number. 
```python
num = int(input("Enter number: ")) 
fact = 1 

for i in range(1, num + 1): 
fact = fact * i 

print("Factorial is:", fact) 
```

##  4. Reverse a Number 
Write a program to reverse a number (e.g., 123 → 321). 
```python
num = int(input("Enter number: ")) 
rev = 0
while num > 0: 

digit = num % 10 
rev = rev * 10 + digit 
num = num // 10 

print("Reversed number:", rev) 
```

##  5. Sum of Numbers 
Write a program to find sum of numbers from 1 to N. 
```python
n = int(input("Enter number: ")) 
sum = 0 

for i in range(1, n + 1): 
sum += i 

print("Sum is:", sum) 
```

## 6. List Operations 
Write a Python program to: 
● Create list Store number in a list 
● Create a new list of only even numbers ● Print both original list and even list 

```python
numbers = [2,4,5,6,1,7] 
even_list = [] 
for num in numbers: 
if num % 2 == 0: 
even_list.append(num) 

print("Original List:", numbers)
print("Even List:", even_list) 
```

## 7 . Email Validation using Function 
Write a Python program to: 
● Take an email from the user 
● Create a function to check whether the email is valid or not ● Print "Valid Email" or "Invalid Email" 

```python
import re 
def check_email(email): 
pattern = r'^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$' 

if re.match(pattern, email): 
return "Valid Email" 
else: 
return "Invalid Email" 

email = input("Enter email: ") 
result = check_email(email) 

print(result) 
```

##  8. File Handling 
Write a program to write "Hello Students" into a file and read it. 
```python
# Write 
f = open("file.txt", "w") 
f.write("Hello Students") 
f.close() 

# Read 
f = open("file.txt", "r") 
print(f.read()) 
f.close() 
```

##  9. OOP Program
Create a class Student with name and marks and display them. 

```python
class Student: 
def __init__(self, name, marks): 
self.name = name 
self.marks = marks 

s1 = Student("Rahul", 90) 
print("Name:", s1.name) 
print("Marks:", s1.marks) 
```

##  10. Simple Calculator 
Create a calculator using functions (+, -, *, /). 
```python
def add(a, b): 
return a + b 

def sub(a, b): 
return a - b 

def mul(a, b): 
return a * b 

def div(a, b): 
return a / b 

a = int(input("Enter first number: ")) 
b = int(input("Enter second number: ")) 

print("Add:", add(a, b)) 
print("Sub:", sub(a, b)) 
print("Mul:", mul(a, b)) 
print("Div:", div(a, b))
```
