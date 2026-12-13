# Multilevel Inheritance Example in Python

This Python project demonstrates the concept of **Multilevel Inheritance** to collect and display the **name**, **age**, and **location** of a person.

## 🎯 Aim

To write a Python program that uses multilevel inheritance to get and display a person’s name, age, and location.

## 🧠 Algorithm

1. **Parent Class**  
   - `__init__(name)` initializes the `name` attribute.  
   - `getName()` returns the `name`.

2. **Child Class (inherits Parent)**  
   - `__init__(name, age)` initializes `name` using `super()` and adds `age`.  
   - `getAge()` returns the `age`.

3. **Grandchild Class (inherits Child)**  
   - `__init__(name, age, location)` initializes `name` and `age` using `super()` and adds `location`.  
   - `getLocation()` returns the `location`.

4. **Input & Output**  
   - Take user input for name, age, and location.  
   - Create an instance of `Grandchild`.  
   - Print all details using class methods.

## Program
<img width="760" height="637" alt="image" src="https://github.com/user-attachments/assets/ccbd25e0-b482-49d8-b898-5538cd818a28" />


## Sample Output
<img width="707" height="230" alt="image" src="https://github.com/user-attachments/assets/f4d37723-7708-4c5d-9afc-c965cdc06c70" />

Result
Thus the program that uses multilevel inheritance to get and display a person’s name, age, and location executed successfully.




