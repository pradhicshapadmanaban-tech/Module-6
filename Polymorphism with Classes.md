# # 🐍 Python OOP: Polymorphism with Classes

## 🎯 AIM

To create two specific classes — `Beans` and `Mango`. Then, create a **generic function** that can accept any object and determine its **type** (Fruit or Vegetable) and **color**, using polymorphism.

---

## 🧠 ALGORITHM

1. **Create Class `Beans`**:
   - Define `type()` method that prints `"Vegetable"`.
   - Define `color()` method that prints `"Green"`.

2. **Create Class `Mango`**:
   - Define `type()` method that prints `"Fruit"`.
   - Define `color()` method that prints `"Yellow"`.

3. **Define Generic Function `func(obj)`**:
   - Call `obj.type()` and `obj.color()` — this works with both `Beans` and `Mango` objects, showcasing **polymorphism**.

4. **Create Objects**:
   - Instantiate `Beans` and `Mango`.
   - Pass them to `func()` and execute the program.

---

## 💻 Program
```
# Create Beans class
class Beans:

    def type(self):
        return "Vegetable"

    def color(self):
        return "Green"


# Create Mango class
class Mango:

    def type(self):
        return "Fruit"

    def color(self):
        return "Yellow"


# Generic function to display type and color
def display(obj):
    print("Type:", obj.type())
    print("Color:", obj.color())


# Create objects
b = Beans()
m = Mango()

# Display details
print("Beans Details:")
display(b)

print("\nMango Details:")
display(m)
```
## Output
```
Beans Details:
Type: Vegetable
Color: Green

Mango Details:
Type: Fruit
Color: Yellow
```
## Result
Thus, the Python program to demonstrate polymorphism using Beans and Mango classes and a generic function to determine their type and color was executed successfully.
