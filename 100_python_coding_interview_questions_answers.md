# 100 Python Coding Interview Questions & Answers

## Preparation for GenAI Engineer / AI Engineer / AI-ML Engineer roles

This collection progresses from Python fundamentals to data structures,
algorithms, and practical AI/ML/GenAI coding. Each question includes a
solution and, where useful, expected output or an interview note.

> Practice tip: Type every solution yourself, then try solving it again
> without looking. Understand the logic and time complexity rather than
> memorizing code.

------------------------------------------------------------------------

# Part 1: Basic Python (1--15)

## 1. Reverse a string

``` python
s = "python"
print(s[::-1])
```

Output: `nohtyp`

## 2. Check whether a string is a palindrome

``` python
s = "madam"
if s == s[::-1]:
    print("Palindrome")
else:
    print("Not Palindrome")
```

Output: `Palindrome`

## 3. Find the factorial of a number

``` python
n = 5
fact = 1
for i in range(1, n + 1):
    fact *= i
print(fact)
```

Output: `120`

## 4. Print the Fibonacci series

``` python
n = 10
a, b = 0, 1
for _ in range(n):
    print(a, end=" ")
    a, b = b, a + b
```

Output: `0 1 1 2 3 5 8 13 21 34`

## 5. Check whether a number is prime

``` python
n = 7
if n <= 1:
    print("Not Prime")
else:
    for i in range(2, int(n ** 0.5) + 1):
        if n % i == 0:
            print("Not Prime")
            break
    else:
        print("Prime")
```

Output: `Prime`

## 6. Find the largest of three numbers

``` python
a, b, c = 10, 25, 15
print(max(a, b, c))
```

Output: `25`

## 7. Swap two numbers without a third variable

``` python
a, b = 10, 20
a, b = b, a
print(a, b)
```

Output: `20 10`

## 8. Check whether a number is even or odd

``` python
n = 12
if n % 2 == 0:
    print("Even")
else:
    print("Odd")
```

Output: `Even`

## 9. Find the sum of digits of a number

``` python
n = 1234
total = 0
while n > 0:
    total += n % 10
    n //= 10
print(total)
```

Output: `10`

## 10. Reverse a number

``` python
n = 12345
rev = 0
while n > 0:
    digit = n % 10
    rev = rev * 10 + digit
    n //= 10
print(rev)
```

Output: `54321`

## 11. Check whether a number is an Armstrong number

``` python
n = 153
total = sum(int(d) ** len(str(n)) for d in str(n))
print("Armstrong" if total == n else "Not Armstrong")
```

Output: `Armstrong`

## 12. Count vowels in a string

``` python
s = "Artificial Intelligence"
vowels = "aeiou"
count = sum(1 for ch in s.lower() if ch in vowels)
print(count)
```

Output: `11`

## 13. Print a multiplication table

``` python
n = 5
for i in range(1, 11):
    print(n, "x", i, "=", n * i)
```

## 14. Find the GCD of two numbers

``` python
import math

a, b = 24, 36
print(math.gcd(a, b))
```

Output: `12`

## 15. Find the LCM of two numbers

``` python
import math

a, b = 12, 18
lcm = abs(a * b) // math.gcd(a, b)
print(lcm)
```

Output: `36`

------------------------------------------------------------------------

# Part 2: Strings (16--30)

## 16. Count the frequency of each character

``` python
s = "python"
freq = {}
for ch in s:
    freq[ch] = freq.get(ch, 0) + 1
print(freq)
```

Output: `{'p': 1, 'y': 1, 't': 1, 'h': 1, 'o': 1, 'n': 1}`

## 17. Find duplicate characters

``` python
s = "programming"
for ch in set(s):
    if s.count(ch) > 1:
        print(ch, s.count(ch))
```

Note: Set iteration order is not guaranteed. For predictable order,
iterate over `dict.fromkeys(s)` instead.

## 18. Remove duplicate characters while preserving order

``` python
s = "programming"
result = ""
for ch in s:
    if ch not in result:
        result += ch
print(result)
```

Output: `progamin`

## 19. Check whether two strings are anagrams

``` python
s1 = "listen"
s2 = "silent"
print(sorted(s1) == sorted(s2))
```

Output: `True`

## 20. Find the first non-repeating character

``` python
s = "swiss"
for ch in s:
    if s.count(ch) == 1:
        print(ch)
        break
```

Output: `w`

## 21. Count words in a sentence

``` python
s = "Python is easy to learn"
print(len(s.split()))
```

Output: `5`

## 22. Capitalize the first letter of each word

``` python
s = "python programming"
print(s.title())
```

Output: `Python Programming`

## 23. Remove spaces from a string

``` python
s = "Python is easy"
print(s.replace(" ", ""))
```

Output: `Pythoniseasy`

## 24. Find the longest word

``` python
s = "Python is very powerful"
words = s.split()
print(max(words, key=len))
```

Output: `powerful`

## 25. Check whether a string contains only digits

``` python
s = "12345"
print(s.isdigit())
```

Output: `True`

## 26. Find the frequency of each word

``` python
s = "python java python sql"
freq = {}
for word in s.split():
    freq[word] = freq.get(word, 0) + 1
print(freq)
```

Output: `{'python': 2, 'java': 1, 'sql': 1}`

## 27. Replace a word in a sentence

``` python
s = "I like Java"
print(s.replace("Java", "Python"))
```

Output: `I like Python`

## 28. Find all vowels in a string

``` python
s = "Artificial Intelligence"
result = [ch for ch in s.lower() if ch in "aeiou"]
print(result)
```

## 29. Check whether a string is a palindrome without slicing

``` python
s = "madam"
left, right = 0, len(s) - 1
while left < right:
    if s[left] != s[right]:
        print("Not Palindrome")
        break
    left += 1
    right -= 1
else:
    print("Palindrome")
```

## 30. Find the most frequent character

``` python
s = "success"
freq = {}
for ch in s:
    freq[ch] = freq.get(ch, 0) + 1
print(max(freq, key=freq.get))
```

Output: `s`

------------------------------------------------------------------------

# Part 3: Lists and Arrays (31--45)

## 31. Find the largest element in a list

``` python
numbers = [10, 25, 5, 80, 45]
largest = numbers[0]
for num in numbers:
    if num > largest:
        largest = num
print(largest)
```

Output: `80`

## 32. Find the second-largest distinct element

``` python
numbers = [10, 25, 80, 45, 60]
unique = sorted(set(numbers))
if len(unique) >= 2:
    print(unique[-2])
else:
    print("No second-largest distinct value")
```

Output: `60`

## 33. Find the smallest element in a list

``` python
numbers = [10, 5, 25, 2, 40]
smallest = numbers[0]
for num in numbers:
    if num < smallest:
        smallest = num
print(smallest)
```

Output: `2`

## 34. Remove duplicates from a list while preserving order

``` python
numbers = [1, 2, 3, 2, 4, 1, 5]
result = []
for num in numbers:
    if num not in result:
        result.append(num)
print(result)
```

Output: `[1, 2, 3, 4, 5]`

## 35. Find duplicate elements in a list

``` python
numbers = [1, 2, 3, 2, 4, 1, 5]
duplicates = []
seen = set()
for num in numbers:
    if num in seen and num not in duplicates:
        duplicates.append(num)
    seen.add(num)
print(duplicates)
```

Output: `[2, 1]`

## 36. Find the sum of all elements

``` python
numbers = [10, 20, 30, 40]
total = 0
for num in numbers:
    total += num
print(total)
```

Output: `100`

## 37. Reverse a list without using `reverse()`

``` python
numbers = [1, 2, 3, 4, 5]
result = []
for num in numbers:
    result.insert(0, num)
print(result)
```

Output: `[5, 4, 3, 2, 1]`

## 38. Separate even and odd numbers

``` python
numbers = [1, 2, 3, 4, 5, 6]
even = []
odd = []
for num in numbers:
    if num % 2 == 0:
        even.append(num)
    else:
        odd.append(num)
print("Even:", even)
print("Odd:", odd)
```

Output: `Even: [2, 4, 6]` and `Odd: [1, 3, 5]`

## 39. Find a missing number from 1 to n

``` python
numbers = [1, 2, 3, 5, 6]
n = 6
expected = n * (n + 1) // 2
actual = sum(numbers)
print(expected - actual)
```

Output: `4`

## 40. Find common elements in two lists

``` python
list1 = [1, 2, 3, 4, 5]
list2 = [3, 4, 5, 6, 7]
result = []
for num in list1:
    if num in list2:
        result.append(num)
print(result)
```

Output: `[3, 4, 5]`

## 41. Merge two lists

``` python
list1 = [1, 2, 3]
list2 = [4, 5, 6]
result = list1 + list2
print(result)
```

Output: `[1, 2, 3, 4, 5, 6]`

## 42. Sort a list without using `sort()` (simple comparison sort)

``` python
numbers = [5, 2, 8, 1, 3]
for i in range(len(numbers)):
    for j in range(i + 1, len(numbers)):
        if numbers[i] > numbers[j]:
            numbers[i], numbers[j] = numbers[j], numbers[i]
print(numbers)
```

Output: `[1, 2, 3, 5, 8]`

## 43. Rotate a list right by one position

``` python
numbers = [1, 2, 3, 4, 5]
result = [numbers[-1]] + numbers[:-1]
print(result)
```

Output: `[5, 1, 2, 3, 4]`

## 44. Find pairs whose sum equals a target

``` python
numbers = [2, 7, 11, 15, 3, 6]
target = 9
for i in range(len(numbers)):
    for j in range(i + 1, len(numbers)):
        if numbers[i] + numbers[j] == target:
            print(numbers[i], numbers[j])
```

Output:

``` text
2 7
3 6
```

## 45. Move all zeros to the end

``` python
numbers = [0, 1, 0, 3, 12]
result = [num for num in numbers if num != 0]
result.extend([0] * numbers.count(0))
print(result)
```

Output: `[1, 3, 12, 0, 0]`

------------------------------------------------------------------------

# Part 4: Dictionaries and Sets (46--55)

## 46. Count the frequency of each element in a list

``` python
numbers = [1, 2, 2, 3, 3, 3, 4]
freq = {}
for num in numbers:
    freq[num] = freq.get(num, 0) + 1
print(freq)
```

Output: `{1: 1, 2: 2, 3: 3, 4: 1}`

## 47. Merge two dictionaries

``` python
dict1 = {"name": "Ram", "age": 24}
dict2 = {"city": "Chennai", "salary": 50000}
result = {**dict1, **dict2}
print(result)
```

Output: `{'name': 'Ram', 'age': 24, 'city': 'Chennai', 'salary': 50000}`

## 48. Find the key with the maximum value

``` python
marks = {"Python": 85, "Java": 75, "SQL": 90}
result = max(marks, key=marks.get)
print(result)
```

Output: `SQL`

## 49. Sort a dictionary by values

``` python
marks = {"Python": 85, "Java": 75, "SQL": 90}
result = dict(sorted(marks.items(), key=lambda item: item[1]))
print(result)
```

Output: `{'Java': 75, 'Python': 85, 'SQL': 90}`

## 50. Remove duplicate values from a dictionary

``` python
data = {"a": 10, "b": 20, "c": 10, "d": 30}
result = {}
seen = set()
for key, value in data.items():
    if value not in seen:
        result[key] = value
        seen.add(value)
print(result)
```

Output: `{'a': 10, 'b': 20, 'd': 30}`

## 51. Check whether two dictionaries are equal

``` python
dict1 = {"a": 1, "b": 2}
dict2 = {"b": 2, "a": 1}
print(dict1 == dict2)
```

Output: `True`

## 52. Invert a dictionary (swap keys and values)

``` python
data = {"name": "Ram", "city": "Chennai"}
result = {}
for key, value in data.items():
    result[value] = key
print(result)
```

Output: `{'Ram': 'name', 'Chennai': 'city'}` Note: This simple approach
assumes values are unique.

## 53. Find common keys in two dictionaries

``` python
dict1 = {"a": 10, "b": 20, "c": 30}
dict2 = {"b": 40, "c": 50, "d": 60}
result = dict1.keys() & dict2.keys()
print(result)
```

Output: a set containing `{'b', 'c'}`.

## 54. Find union and intersection of two sets

``` python
set1 = {1, 2, 3, 4}
set2 = {3, 4, 5, 6}
print("Union:", set1 | set2)
print("Intersection:", set1 & set2)
```

Output:

``` text
Union: {1, 2, 3, 4, 5, 6}
Intersection: {3, 4}
```

## 55. Find elements present in one set but not the other

``` python
set1 = {1, 2, 3, 4}
set2 = {3, 4, 5, 6}
print(set1 - set2)
```

Output: `{1, 2}`

------------------------------------------------------------------------

# Part 5: Functions and Recursion (56--65)

## 56. Create a function to add two numbers

``` python
def add_numbers(a, b):
    return a + b

print(add_numbers(10, 20))
```

Output: `30`

## 57. Find factorial using a function

``` python
def factorial(n):
    result = 1
    for i in range(1, n + 1):
        result *= i
    return result

print(factorial(5))
```

Output: `120`

## 58. Use a lambda function to find the square

``` python
square = lambda x: x ** 2
print(square(5))
```

Output: `25`

## 59. Use `*args` to sum multiple numbers

``` python
def total_sum(*args):
    return sum(args)

print(total_sum(10, 20, 30, 40))
```

Output: `100` Note: `args` is a tuple inside the function.

## 60. Use `**kwargs` to accept keyword arguments

``` python
def employee_details(**kwargs):
    for key, value in kwargs.items():
        print(key, ":", value)

employee_details(name="Ram", role="GenAI Engineer", experience="1.5 years")
```

Output:

``` text
name : Ram
role : GenAI Engineer
experience : 1.5 years
```

Note: `kwargs` is a dictionary inside the function.

## 61. Find factorial using recursion

``` python
def factorial(n):
    if n == 0 or n == 1:
        return 1
    return n * factorial(n - 1)

print(factorial(5))
```

Output: `120`

## 62. Generate Fibonacci numbers using recursion

``` python
def fibonacci(n):
    if n <= 1:
        return n
    return fibonacci(n - 1) + fibonacci(n - 2)

for i in range(7):
    print(fibonacci(i), end=" ")
```

Output: `0 1 1 2 3 5 8` Note: This basic recursive implementation is
slow for large n. Memoization or an iterative approach is more
efficient.

## 63. Use `map()` to square numbers

``` python
numbers = [1, 2, 3, 4, 5]
result = list(map(lambda x: x ** 2, numbers))
print(result)
```

Output: `[1, 4, 9, 16, 25]`

## 64. Use `filter()` to find even numbers

``` python
numbers = [1, 2, 3, 4, 5, 6]
result = list(filter(lambda x: x % 2 == 0, numbers))
print(result)
```

Output: `[2, 4, 6]`

## 65. Create a simple Python decorator

``` python
def my_decorator(func):
    def wrapper():
        print("Before function execution")
        func()
        print("After function execution")
    return wrapper

@my_decorator
def greet():
    print("Hello Python")

greet()
```

Output:

``` text
Before function execution
Hello Python
After function execution
```

Note: In production decorators, consider `functools.wraps` and
forwarding `*args, **kwargs`.

------------------------------------------------------------------------

# Part 6: Object-Oriented Programming (66--75)

## 66. Create a class and object

``` python
class Student:
    def display(self):
        print("Hello, Python Interview!")

obj = Student()
obj.display()
```

Output: `Hello, Python Interview!`

## 67. Explain the constructor (`__init__`)

``` python
class Employee:
    def __init__(self, name, salary):
        self.name = name
        self.salary = salary

    def display(self):
        print(self.name, self.salary)

emp = Employee("Ram", 50000)
emp.display()
```

Output: `Ram 50000`

## 68. Implement single inheritance

``` python
class Animal:
    def eat(self):
        print("Animal is eating")

class Dog(Animal):
    def bark(self):
        print("Dog is barking")

obj = Dog()
obj.eat()
obj.bark()
```

Output:

``` text
Animal is eating
Dog is barking
```

## 69. Implement multiple inheritance

``` python
class Father:
    def father_skill(self):
        print("Gardening")

class Mother:
    def mother_skill(self):
        print("Cooking")

class Child(Father, Mother):
    pass

obj = Child()
obj.father_skill()
obj.mother_skill()
```

Output:

``` text
Gardening
Cooking
```

## 70. Implement polymorphism

``` python
class Dog:
    def sound(self):
        print("Bark")

class Cat:
    def sound(self):
        print("Meow")

def animal_sound(animal):
    animal.sound()

animal_sound(Dog())
animal_sound(Cat())
```

Output:

``` text
Bark
Meow
```

## 71. Implement encapsulation

``` python
class BankAccount:
    def __init__(self, balance):
        self.__balance = balance

    def get_balance(self):
        return self.__balance

account = BankAccount(5000)
print(account.get_balance())
```

Output: `5000` Note: Double-underscore attributes use name mangling;
this is not strict security or absolute privacy.

## 72. Implement abstraction

``` python
from abc import ABC, abstractmethod

class Payment(ABC):
    @abstractmethod
    def pay(self, amount):
        pass

class UpiPayment(Payment):
    def pay(self, amount):
        print("Paid:", amount)

obj = UpiPayment()
obj.pay(1000)
```

Output: `Paid: 1000`

## 73. Implement method overriding

``` python
class Parent:
    def display(self):
        print("Parent method")

class Child(Parent):
    def display(self):
        print("Child method")

obj = Child()
obj.display()
```

Output: `Child method`

## 74. Demonstrate class method and static method

``` python
class Employee:
    company = "HCLTech"

    @classmethod
    def company_name(cls):
        print(cls.company)

    @staticmethod
    def greet():
        print("Welcome to Python")

Employee.company_name()
Employee.greet()
```

Output:

``` text
HCLTech
Welcome to Python
```

## 75. Demonstrate instance variables and class variables

``` python
class Employee:
    company = "HCLTech"

    def __init__(self, name):
        self.name = name

emp1 = Employee("Ram")
emp2 = Employee("John")

print(emp1.name)
print(emp2.name)
print(emp1.company)
print(emp2.company)
```

Output:

``` text
Ram
John
HCLTech
HCLTech
```

------------------------------------------------------------------------

# Part 7: Searching and Sorting (76--80)

## 76. Implement linear search

``` python
numbers = [10, 20, 30, 40, 50]
target = 30

for i in range(len(numbers)):
    if numbers[i] == target:
        print("Element found at index:", i)
        break
else:
    print("Element not found")
```

Output: `Element found at index: 2`

Time complexity: O(n).

## 77. Implement binary search

``` python
numbers = [10, 20, 30, 40, 50, 60]
target = 40
left, right = 0, len(numbers) - 1

while left <= right:
    mid = (left + right) // 2
    if numbers[mid] == target:
        print("Found at index:", mid)
        break
    elif numbers[mid] < target:
        left = mid + 1
    else:
        right = mid - 1
else:
    print("Not found")
```

Output: `Found at index: 3`

Time complexity: O(log n). The input must be sorted.

## 78. Implement bubble sort

``` python
numbers = [5, 3, 8, 2, 1]
n = len(numbers)

for i in range(n):
    for j in range(0, n - i - 1):
        if numbers[j] > numbers[j + 1]:
            numbers[j], numbers[j + 1] = numbers[j + 1], numbers[j]

print(numbers)
```

Output: `[1, 2, 3, 5, 8]`

Time complexity: O(n²).

## 79. Implement selection sort

``` python
numbers = [64, 25, 12, 22, 11]
n = len(numbers)

for i in range(n):
    min_index = i
    for j in range(i + 1, n):
        if numbers[j] < numbers[min_index]:
            min_index = j
    numbers[i], numbers[min_index] = numbers[min_index], numbers[i]

print(numbers)
```

Output: `[11, 12, 22, 25, 64]`

Time complexity: O(n²).

## 80. Implement insertion sort

``` python
numbers = [5, 2, 4, 1, 3]

for i in range(1, len(numbers)):
    key = numbers[i]
    j = i - 1
    while j >= 0 and numbers[j] > key:
        numbers[j + 1] = numbers[j]
        j -= 1
    numbers[j + 1] = key

print(numbers)
```

Output: `[1, 2, 3, 4, 5]`

Time complexity: O(n²) worst case; O(n) best case for an already sorted
list.

------------------------------------------------------------------------

# Part 8: Data Structures and Algorithms (81--90)

## 81. Implement a stack using a list

``` python
stack = []
stack.append(10)
stack.append(20)
stack.append(30)
print("Stack:", stack)
stack.pop()
print("After pop:", stack)
```

Output:

``` text
Stack: [10, 20, 30]
After pop: [10, 20]
```

Concept: LIFO (Last In, First Out). Append and pop at the end are O(1)
amortized.

## 82. Implement a queue using `deque`

``` python
from collections import deque

queue = deque()
queue.append(10)
queue.append(20)
queue.append(30)
print("Queue:", queue)
queue.popleft()
print("After removal:", queue)
```

Output:

``` text
Queue: deque([10, 20, 30])
After removal: deque([20, 30])
```

Concept: FIFO (First In, First Out). Append and popleft are O(1).

## 83. Check balanced parentheses

``` python
def is_balanced(s):
    stack = []
    for ch in s:
        if ch == "(":
            stack.append(ch)
        elif ch == ")":
            if not stack:
                return False
            stack.pop()
    return len(stack) == 0

print(is_balanced("(())"))
print(is_balanced("(()"))
```

Output:

``` text
True
False
```

Note: This version checks round parentheses only. For `()[]{}`, use a
mapping of closing to opening brackets.

## 84. Solve the Two Sum problem

``` python
numbers = [2, 7, 11, 15]
target = 9
seen = {}

for i, num in enumerate(numbers):
    complement = target - num
    if complement in seen:
        print(seen[complement], i)
        break
    seen[num] = i
```

Output: `0 1`

Time complexity: O(n) average case.

## 85. Find the maximum subarray sum (Kadane's algorithm)

``` python
numbers = [-2, 1, -3, 4, -1, 2, 1, -5, 4]
current_sum = numbers[0]
max_sum = numbers[0]

for num in numbers[1:]:
    current_sum = max(num, current_sum + num)
    max_sum = max(max_sum, current_sum)

print(max_sum)
```

Output: `6`

Time complexity: O(n). The maximum-sum subarray is `[4, -1, 2, 1]`.

## 86. Find a missing number from 1 to n

``` python
numbers = [1, 2, 3, 5, 6]
n = 6
expected_sum = n * (n + 1) // 2
actual_sum = sum(numbers)
print(expected_sum - actual_sum)
```

Output: `4`

Assumption: The list contains distinct numbers from 1 to n with exactly
one missing.

## 87. Find the intersection of two arrays

``` python
arr1 = [1, 2, 3, 4, 5]
arr2 = [3, 4, 5, 6, 7]
result = list(set(arr1) & set(arr2))
print(sorted(result))
```

Output: `[3, 4, 5]`

Note: This returns distinct common elements, not repeated occurrences.

## 88. Find the majority element

``` python
numbers = [2, 2, 1, 1, 2, 2, 2]
count = 0
candidate = None

for num in numbers:
    if count == 0:
        candidate = num
    if num == candidate:
        count += 1
    else:
        count -= 1

if numbers.count(candidate) > len(numbers) // 2:
    print(candidate)
else:
    print("No majority element")
```

Output: `2`

Concept: Boyer--Moore Voting Algorithm. The final count check verifies
that a majority element actually exists.

## 89. Merge two sorted arrays

``` python
arr1 = [1, 3, 5]
arr2 = [2, 4, 6]
result = []
i = j = 0

while i < len(arr1) and j < len(arr2):
    if arr1[i] < arr2[j]:
        result.append(arr1[i])
        i += 1
    else:
        result.append(arr2[j])
        j += 1

result.extend(arr1[i:])
result.extend(arr2[j:])
print(result)
```

Output: `[1, 2, 3, 4, 5, 6]`

Time complexity: O(n + m).

## 90. Find the kth-largest element

``` python
import heapq

numbers = [3, 2, 1, 5, 6, 4]
k = 2
result = heapq.nlargest(k, numbers)
print(result[-1])
```

Output: `5`

Note: This treats duplicate values as separate elements. If the question
asks for the kth-largest distinct value, remove duplicates first.

------------------------------------------------------------------------

# Part 9: Python for AI/ML and GenAI (91--100)

## 91. Create a NumPy array and perform operations

``` python
import numpy as np

numbers = np.array([10, 20, 30, 40, 50])
print("Mean:", np.mean(numbers))
print("Maximum:", np.max(numbers))
print("Minimum:", np.min(numbers))
print("Sum:", np.sum(numbers))
```

Output:

``` text
Mean: 30.0
Maximum: 50
Minimum: 10
Sum: 150
```

Interview note: Understand Python lists versus NumPy arrays,
vectorization, dimensions, shapes, and broadcasting.

## 92. Create a Pandas DataFrame and calculate average salary

``` python
import pandas as pd

data = {
    "Name": ["Ram", "John", "Sam"],
    "Salary": [30000, 40000, 50000]
}
df = pd.DataFrame(data)
print(df)
print("Average Salary:", df["Salary"].mean())
```

Output:

``` text
   Name  Salary
0   Ram   30000
1  John   40000
2   Sam   50000

Average Salary: 40000.0
```

## 93. Handle missing values using Pandas

``` python
import pandas as pd

data = {
    "Name": ["Ram", "John", "Sam"],
    "Age": [24, None, 26]
}
df = pd.DataFrame(data)
df["Age"] = df["Age"].fillna(df["Age"].mean())
print(df)
```

Output:

``` text
   Name   Age
0   Ram  24.0
1  John  25.0
2   Sam  26.0
```

Interview note: Choose mean, median, mode, or row removal based on the
data and problem. Fit imputation rules on training data only.

## 94. Perform Min-Max normalization

``` python
from sklearn.preprocessing import MinMaxScaler
import numpy as np

data = np.array([[10], [20], [30], [40], [50]])
scaler = MinMaxScaler()
result = scaler.fit_transform(data)
print(result.flatten())
```

Output:

``` text
[0.   0.25 0.5  0.75 1.  ]
```

Formula: `X_scaled = (X - X_min) / (X_max - X_min)`

Interview note: Fit the scaler on training data only, then use the same
fitted scaler to transform validation and test data. This prevents data
leakage.

## 95. Read and process JSON data

``` python
import json

data = """
{
    "name": "Ram",
    "role": "GenAI Engineer",
    "skills": ["Python", "LangChain", "RAG"]
}
"""
result = json.loads(data)
print(result["name"])
print(result["role"])
print(result["skills"])
```

Output:

``` text
Ram
GenAI Engineer
['Python', 'LangChain', 'RAG']
```

Remember: `json.loads()` parses a JSON string; `json.dumps()` serializes
a Python object into a JSON string.

## 96. Make an API request using Python

``` python
import requests

url = "https://jsonplaceholder.typicode.com/users/1"
response = requests.get(url, timeout=10)

if response.status_code == 200:
    data = response.json()
    print("Name:", data["name"])
    print("Email:", data["email"])
else:
    print("API request failed:", response.status_code)
```

Example output:

``` text
Name: Leanne Graham
Email: Sincere@april.biz
```

Interview note: Understand GET, POST, PUT, DELETE, status codes,
headers, authentication, timeouts, and exception handling. The example
requires internet access and the `requests` package.

## 97. Perform basic text preprocessing for NLP

``` python
import re

text = "Hello!!! Welcome to GEN AI. Python is Amazing."
text = text.lower()
text = re.sub(r"[^\w\s]", "", text)
text = re.sub(r"\s+", " ", text).strip()
print(text)
```

Output:

``` text
hello welcome to gen ai python is amazing
```

Interview note: Preprocessing requirements depend on the task. Do not
blindly remove punctuation or normalize text if that information matters
to the model.

## 98. Calculate cosine similarity between two vectors

``` python
import numpy as np
from sklearn.metrics.pairwise import cosine_similarity

vector1 = np.array([[1, 2, 3]])
vector2 = np.array([[1, 2, 3]])
similarity = cosine_similarity(vector1, vector2)
print(similarity[0][0])
```

Output: `1.0`

Formula: `similarity(A, B) = (A · B) / (||A|| ||B||)`

Interpretation: 1 means same direction, 0 means perpendicular, and -1
means opposite direction (for nonzero vectors).

## 99. Generate text embeddings using Sentence Transformers

``` python
from sentence_transformers import SentenceTransformer
from sklearn.metrics.pairwise import cosine_similarity

model = SentenceTransformer("all-MiniLM-L6-v2")

sentences = [
    "Python is a programming language",
    "Python is used for software development",
    "I like eating apples"
]

embeddings = model.encode(sentences)
similarity = cosine_similarity([embeddings[0]], embeddings[1:])
print(similarity)
```

Output: A 1-by-2 similarity matrix. Exact values depend on the model
version and runtime. The first comparison should generally be more
semantically related than the second.

Steps: 1. Load a pretrained embedding model. 2. Convert sentences into
numerical vectors. 3. Calculate cosine similarity. 4. Compare semantic
similarity.

Note: The first run may download model files. Install
`sentence-transformers` and `scikit-learn` first.

## 100. Build a simple RAG retrieval function

``` python
from sentence_transformers import SentenceTransformer
from sklearn.metrics.pairwise import cosine_similarity

model = SentenceTransformer("all-MiniLM-L6-v2")

documents = [
    "Python is used for machine learning.",
    "LangChain helps build LLM applications.",
    "RAG retrieves relevant information from documents.",
    "FastAPI is used to build Python APIs."
]

document_embeddings = model.encode(documents)

def retrieve_documents(query, top_k=2):
    query_embedding = model.encode([query])
    scores = cosine_similarity(
        query_embedding,
        document_embeddings
    )[0]

    top_indices = scores.argsort()[::-1][:top_k]

    results = []
    for index in top_indices:
        results.append({
            "document": documents[index],
            "score": float(scores[index])
        })

    return results

query = "How does RAG find information?"
results = retrieve_documents(query)

for item in results:
    print(item["document"], item["score"])
```

Output: The function returns the two highest-ranked document chunks and
their similarity scores. Exact scores and ranking depend on the
embedding model.

How it works: 1. Convert document chunks into embeddings. 2. Convert the
user's query into an embedding. 3. Calculate cosine similarity. 4. Rank
documents by similarity. 5. Return the top-k chunks.

Important: This is a basic in-memory retrieval demonstration, not a
complete production RAG system. A production application also needs
document ingestion, chunking, persistent vector storage, metadata
filtering, retrieval evaluation, and an LLM to generate an answer using
retrieved context.

------------------------------------------------------------------------

# 15-Day Revision Plan

  Days     Topics
  -------- -------------------------------------------------
  1--3     Questions 1--30: Basic Python and strings
  4--5     Questions 31--55: Lists, dictionaries, and sets
  6--7     Questions 56--75: Functions, recursion, and OOP
  8--9     Questions 76--90: Searching, sorting, and DSA
  10--11   Questions 91--100: AI/ML and GenAI Python
  12--13   Re-solve questions without looking at answers
  14--15   Timed coding practice and mock interviews

# Final Interview Preparation Checklist

-   [ ] Write basic Python programs without looking at solutions.
-   [ ] Practise string and list problems.
-   [ ] Understand dictionaries, sets, and comprehensions.
-   [ ] Explain `*args`, `**kwargs`, decorators, and recursion.
-   [ ] Explain OOP with practical examples.
-   [ ] Understand time and space complexity.
-   [ ] Practise NumPy and Pandas operations.
-   [ ] Read and write JSON; make REST API requests.
-   [ ] Explain embeddings and cosine similarity.
-   [ ] Build and explain a basic RAG retrieval pipeline.

## Suggested focus for GenAI Engineer interviews

Prioritize Python fundamentals, strings, lists, dictionaries, functions,
OOP, exception handling, JSON/API handling, and practical RAG code. Also
prepare SQL, FastAPI, LangChain/LangGraph, vector databases, and LLM
application design; these 100 questions are one part of your overall
interview preparation.

**Goal:** Be able to explain the approach, write working code
independently, test edge cases, and discuss complexity.
