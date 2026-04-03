 
# 📌 Project: Simple Calculator (CLI)

A basic calculator program that performs:

* Addition
* Subtraction
* Multiplication
* Division

---

# 💻 `main.py`

```python id="calc001"
# Simple Calculator CLI Application

def add(x, y):
    return x + y

def subtract(x, y):
    return x - y

def multiply(x, y):
    return x * y

def divide(x, y):
    if y == 0:
        return "Error: Cannot divide by zero"
    return x / y

def menu():
    while True:
        print("\n===== SIMPLE CALCULATOR =====")
        print("1. Addition")
        print("2. Subtraction")
        print("3. Multiplication")
        print("4. Division")
        print("5. Exit")

        choice = input("Enter choice: ")

        if choice == "5":
            print("Exiting calculator. Goodbye!")
            break

        if choice in ["1", "2", "3", "4"]:
            try:
                num1 = float(input("Enter first number: "))
                num2 = float(input("Enter second number: "))
            except ValueError:
                print("Invalid input! Please enter numbers only.")
                continue

            if choice == "1":
                print("Result:", add(num1, num2))
            elif choice == "2":
                print("Result:", subtract(num1, num2))
            elif choice == "3":
                print("Result:", multiply(num1, num2))
            elif choice == "4":
                print("Result:", divide(num1, num2))
        else:
            print("Invalid choice, try again!")

menu()
```

---

# 📄 `README.md`

```markdown id="calc002"
# 🧮 Simple Calculator CLI Application

## 📌 Overview
This is a beginner-friendly **Python calculator project** that runs in the command line. It performs basic arithmetic operations such as addition, subtraction, multiplication, and division.

---

## 🚀 Features
- ➕ Addition  
- ➖ Subtraction  
- ✖ Multiplication  
- ➗ Division (with zero-check)  
- Interactive menu system  

---

## 🛠️ Technologies Used
- Python 3.x  

---

## 📂 Project Structure
```

calculator/
│
├── main.py       # Calculator program
└── README.md     # Documentation

````id="calc003"

---

## ▶️ How to Run

### 1. Clone the project
```bash
git clone https://github.com/your-username/calculator.git
````

### 2. Navigate to folder

```bash id="calc004"
cd calculator
```

### 3. Run program

```bash id="calc005"
python main.py
```

---

## 💡 Example Usage

```id="calc006"
===== SIMPLE CALCULATOR =====
1. Addition
2. Subtraction
3. Multiplication
4. Division
5. Exit
```

---

## 🧠 Concepts Used

* Functions
* Loops
* Conditional statements
* Error handling (try/except)
* User input

---

## 📈 Future Improvements

* Add scientific calculator functions (sin, cos, log)
* GUI version using Tkinter
* Store calculation history
* Add keyboard shortcuts

---

 
