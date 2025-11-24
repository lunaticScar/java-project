# Personal Expense Tracker (CLI-Based)

Welcome to the **Personal Expense Tracker** — a simple, command-line Java application to help you monitor and manage your daily expenses without any fancy colors or external libraries like Jansi. Just plain, clean Java.

---

## 🌟 Overview

Managing money can be messy — spreadsheets get overwhelming, apps get bloated with features, and sometimes you just want **a simple tool** that works. This project gives you a minimal, beginner-friendly CLI tracker where you can:

* Add expenses with category, amount, and date
* View all logged expenses
* Filter expenses by category
* Calculate total spend
* Save expenses between runs using a file

All from your terminal.

---

## 🚀 Features

* **Add New Expense** → Quickly log your spending
* **View All Expenses** → See everything you've recorded
* **Search by Category** → Filter expenses like Food, Travel, etc.
* **Total Expense Report** → Know how much you’ve spent
* **Data Persistence** → Uses a text file so your data is not lost
* **Clean CLI Interface** → No colors, no external libraries

---

## 🧱 Project Structure

```
ExpenseTracker/
├── src/
│   ├── Expense.java
│   ├── ExpenseManager.java
│   ├── FileHandler.java
│   └── Main.java
└── expenses.txt
```

---

## 🛠️ How It Works

1. You launch the application.
2. A menu appears (simple numbers-based CLI).
3. You choose an option:

   * Add expense
   * View all
   * Filter
   * Total calculation
   * Exit
4. Data is stored in `expenses.txt`.

---

## 📦 Getting Started

### **1. Clone the Project**

```
git clone https://github.com/your-username/ExpenseTracker.git
```

### **2. Compile the Code**

```
javac src/*.java
```

### **3. Run the Program**

```
java src/Main
```

---

## 📝 Example Usage

```
====== Expense Tracker ======
1. Add Expense
2. View All Expenses
3. Filter by Category
4. View Total Expenses
5. Exit
Choose an option: 1

Enter amount: 120
Enter category: Food
Enter date (YYYY-MM-DD): 2025-01-12
Expense added successfully!
```

---

## 🤝 Contributing

Want to improve this project? Feel free to fork it, submit issues, or make a pull request. Beginners are welcome.

---

## 📘 Future Improvements

* Monthly budget limits
* Graph-based analytics
* CSV export option
* Multi-user profiles

---

## ❤️ Why This Project?

Because managing money shouldn’t feel like a chore. This simple tracker keeps things lightweight, approachable, and functional.
