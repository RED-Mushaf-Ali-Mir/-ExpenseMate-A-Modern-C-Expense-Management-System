# ExpenseMate++

A console expense manager for Windows, written in object-oriented C++. Each user logs in, adds and spends money from a wallet, and can look back at their history.

![C++](https://img.shields.io/badge/C++-00599C?logo=cplusplus&logoColor=white)
![Windows](https://img.shields.io/badge/platform-Windows_console-0078D6)

> [!WARNING]
> **Do not use a real password here.** This is a course project: passwords are saved as plain text files.

## Features

- Sign up and log in, with a separate set of files for each user
- Menus controlled with the arrow keys, with coloured output
- Add money to the wallet, or record an expense with a reason
- A running balance that is saved between sessions
- Transaction history and login history

## Run it

You need Windows and a C++ compiler such as MinGW `g++`. The program uses `conio.h` and `windows.h`, so it does not build on Linux or macOS.

```bash
git clone https://github.com/RED-Mushaf-Ali-Mir/-ExpenseMate-A-Modern-C-Expense-Management-System.git ExpenseMate
cd ExpenseMate
g++ src/Expense_Management_system.cpp -o ExpenseMate.exe
.\ExpenseMate.exe
```

Compile only `src/Expense_Management_system.cpp`. It includes the other source file itself. Run the program from the main project folder, because it looks for `Cred/`, `Users/` and `User_Information/` next to it.

## Controls

| Key | Action |
|---|---|
| `1` / `2` / `3` | Log in, sign up, exit |
| `↑` / `↓` | Move in a menu |
| `Enter` | Select |
| `Esc` | Go back from a history screen |

## Project structure

```
src/
  Expense_Management_system.cpp  main(), Login and Signup
  MoneyRecordSystem.cpp          menus, wallet, balance and history
  rang.hpp                       third-party library for terminal colours
Cred/                            one login file per user (git-ignored)
Users/Usercount.txt              must exist, or the program will not start
User_Information/                git-ignored
  User_Expense_Record/           transactions
  User_Login_Record/             login times
  User_Total_Expenses/           current balance
```

## How the classes fit together

| Class | Job |
|---|---|
| `Login`, `Signup` | Check or create an account |
| `Menu` | Draw the menus and read the arrow keys |
| `Add_Drop` | Ask for the amount and the reason |
| `Files` | Read and write the user's records |
| `balance` | Inherits from `Files` and keeps the total up to date |
| `Welcome` | Record each login |

It practises classes, inheritance, encapsulation, friend functions and file handling.

## Ideas for later

- [ ] Hash passwords instead of saving them as text
- [ ] Edit and delete transactions
- [ ] Categories, budgets and a monthly summary
- [ ] Support Linux and macOS

## Author

**Mushaf Ali Mir** · [GitHub](https://github.com/RED-Mushaf-Ali-Mir) · [Portfolio](https://red-mushaf-ali-mir.github.io)
