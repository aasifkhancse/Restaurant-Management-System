
# 🍽️ Restaurant Management System | Java Console Application

A console-based Restaurant Management System developed using Java and Object-Oriented Programming (OOP). This application helps manage essential restaurant operations, including food menu management, customer orders, order tracking, and automatic billing with GST calculation.

---

## 📌 Project Overview

The Restaurant Management System is a Java-based application designed to simplify basic restaurant operations.

It provides an interactive menu-driven interface where users can view available food items, add new food items, place customer orders, manage order quantities, and generate customer bills.

The application automatically calculates the subtotal, applies 5% GST, and generates the final payable amount.

This project demonstrates the practical implementation of Core Java, Object-Oriented Programming, ArrayList, methods, constructors, and user input handling.

---

## 🚀 Features

### 🍕 Food Menu Management
- Display available food items.
- Add new food items.
- Store food ID, food name, and price.
- Prevent duplicate food IDs.
- Manage restaurant food records.

### 🛒 Order Management
- Place customer orders.
- Select food items using Food ID.
- Enter food quantity.
- Calculate individual item amounts.
- Display complete order details.
- Manage multiple food orders.

### 🧾 Billing Management
- Generate customer bills.
- Calculate subtotal automatically.
- Apply automatic 5% GST.
- Calculate final payable amount.
- Display item-wise billing details.
- Clear orders after bill generation.

---

## 🛠️ Technologies Used

| Technology | Description |
|---|---|
| Java | Core Programming Language |
| OOP | Object-Oriented Programming |
| ArrayList | Store food items and customer orders |
| Scanner | Handle user input |
| Switch Case | Handle menu selection |
| Loops | Repeat application operations |
| Conditional Statements | Perform validations and decisions |
| Methods | Organize application functionality |
| Constructors | Initialize objects |

---

## 📚 Java Concepts and Libraries

### 📦 Libraries Used

```java
import java.util.ArrayList;
import java.util.Scanner;
```

### Library Description

- `ArrayList` – Stores food items and customer orders dynamically.
- `Scanner` – Accepts input from users through the console.

---

## 📂 Project Structure

```text
Restaurant-Management-System/
│
├── LICENSE
├── README.md
│
└── RestaurantManagementSystem.java
```

### 📄 File Description

| File | Description |
|---|---|
| `RestaurantManagementSystem.java` | Main Java source code containing restaurant operations |
| `README.md` | Project documentation |
| `LICENSE` | MIT License information |

---

## ⚙️ Installation and Execution

### 📋 Prerequisites

Ensure the following software is installed:

- Java Development Kit (JDK).
- Java compiler (`javac`).
- VS Code, IntelliJ IDEA, or Eclipse.
- Git (optional).

### 1️⃣ Clone Repository

```bash
git clone https://github.com/aasifkhancse/Restaurant-Management-System.git
```

### 2️⃣ Open Project Folder

```bash
cd Restaurant-Management-System
```

### 3️⃣ Compile Java File

```bash
javac RestaurantManagementSystem.java
```

### 4️⃣ Run Application

```bash
java RestaurantManagementSystem
```

---

## 📋 Application Menu

The application provides an interactive console-based menu for managing restaurant operations.

```text
================================
   RESTAURANT MANAGEMENT SYSTEM
================================

1. Food Menu
2. Add Food
3. Place Order
4. Show Orders
5. Generate Bill
6. Exit

================================
Enter Your Choice:
```

---

## 🧾 Sample Billing Output

```text
========== CUSTOMER BILL ==========

Food            Quantity   Amount
Pizza           2          Rs.500.00
Burger          1          Rs.120.00

-----------------------------------
Subtotal:       Rs.620.00
GST (5%):       Rs.31.00
Total Bill:     Rs.651.00

===================================
Bill Generated Successfully!
```

---

## 🧮 Billing Calculation Logic

The system automatically calculates the customer bill based on the selected food items and their quantities.

### 💡 Calculation Example

**Input:**

| Parameter | Value |
|---|---:|
| Pizza Price (2 units) | ₹500 |
| Burger Price (1 unit) | ₹120 |
| GST | 5% |

**Calculation:**

```text
Subtotal = 500 + 120
         = ₹620.00

GST = Subtotal × 5 / 100
    = 620 × 5 / 100
    = ₹31.00

Final Bill = Subtotal + GST
           = 620 + 31
           = ₹651.00
```

### 📐 Mathematical Formulas

```text
Item Amount = Food Price × Quantity

Subtotal = Sum of All Item Amounts

GST Amount = Subtotal × GST Rate / 100

Final Bill = Subtotal + GST Amount
```

---

## 🔄 Application Workflow

```text
          Application Start
                  |
                  v
              Main Menu
                  |
       +----------+----------+
       |          |          |
       v          v          v
    Food Menu  Add Food   Place Order
       |          |          |
       v          v          v
 Display Food  Add New    Select Food
   Items        Item       Using ID
                             |
                             v
                       Enter Quantity
                             |
                             v
                       Calculate Amount
                             |
                             v
                         Show Orders
                             |
                             v
                        Generate Bill
                             |
                             v
                       Calculate GST
                             |
                             v
                       Final Bill
                             |
                             v
                           Exit
```

---

## 🎯 Learning Objectives

This project helps develop practical knowledge of:

- Core Java programming.
- Object-Oriented Programming concepts.
- Classes and Objects.
- Encapsulation.
- Methods and Constructors.
- ArrayList for dynamic data management.
- Scanner for user input.
- Conditional Statements.
- Switch Case.
- Loops and Iterations.
- Mathematical Calculations.
- Menu-Driven Application Development.
- Real-world problem-solving skills.

---

## 🔮 Future Enhancements

The application can be extended with additional features:

- 🗄️ MySQL Database Integration.
- 🔗 JDBC Connectivity.
- 🔐 Admin Login System.
- 👤 Customer Registration.
- 🍱 Food Category Management.
- 📜 Order History Management.
- 💳 Payment Management.
- 📊 Daily and Monthly Sales Reports.
- 🖥️ Java Swing GUI.
- 🧾 PDF Invoice Generation.
- 📦 Food Inventory Management.

---

## 👨‍💻 Author

**Aasif Khan**

B.Tech Graduate | Java Developer

- GitHub Profile: [@aasifkhancse](https://github.com/aasifkhancse)
- Project Repository: [Restaurant Management System](https://github.com/aasifkhancse/Restaurant-Management-System)

---

## 📄 License

This project is available under the **MIT License**.

See the [LICENSE](LICENSE) file for details.

---

## ⭐ Support

If you find this project useful, please consider giving the repository a ⭐ star on GitHub.

Your support is appreciated!

**Thank You for Visiting My Repository!** 🍽️
