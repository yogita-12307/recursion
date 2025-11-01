# 🧠 Recursion Example — Name and Age Printer

<div align="center">

[![GitHub stars](https://img.shields.io/github/stars/yogita-12307/recursion?style=for-the-badge)](https://github.com/yogita-12307/recursion/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/yogita-12307/recursion?style=for-the-badge)](https://github.com/yogita-12307/recursion/network)
[![GitHub issues](https://img.shields.io/github/issues/yogita-12307/recursion?style=for-the-badge)](https://github.com/yogita-12307/recursion/issues)

**A simple C++ program demonstrating recursion through repeated name and age printing.**

</div>

---

## 📖 Overview

This program demonstrates **direct recursion** in C++.  
It defines a recursive function `p(string name, int age)` that prints the user’s name and age repeatedly until a specified condition is met.  

It is a beginner-friendly example to help understand how **recursive calls** work, how a **base case** stops recursion, and how the function stack operates.

---

## 🧩 Code Summary

```cpp
#include <iostream>
using namespace std;

void p(string name, int age){
    if (age > 2025){
        return;                 // Base condition to stop recursion
    }
    cout << name << " " << age << endl;
    return p(name, age + 1);    // Recursive call
}

int main(){
    string name;
    int age;
    cout << "enter your name: ";
    cin >> name;
    cout << "enter your age: ";
    cin >> age;
    p(name, age);
    return 0;
}
🔹 How It Works
The user enters their name and age.

The function prints the name and age.

Each recursive call increases the age by 1.

The recursion stops when age > 2025.

💻 Example Output
yaml
Copy code
enter your name: Yogita
enter your age: 2020
Yogita 2020
Yogita 2021
Yogita 2022
Yogita 2023
Yogita 2024
Yogita 2025
🚀 How to Run
Prerequisites
You need a C++ compiler such as g++.

Steps
bash
Copy code
# Clone the repository
git clone https://github.com/yogita-12307/recursion.git
cd recursion

# Compile the program
g++ recursion.cpp -o recursion

# Run the program
./recursion
🧠 Concept Demonstrated
Recursion — function calling itself

Base case — condition to stop recursion (age > 2025)

Recursive call — calling p(name, age + 1)

Stack flow — how recursive calls are managed in memory

🤝 Contributing
Contributions are welcome!
You can add more recursion examples such as:

Factorial function

Fibonacci sequence

Tower of Hanoi

To contribute:

Fork the repository.

Add your recursion example in a new file.

Commit and open a Pull Request.

📄 License
This project is shared publicly for learning purposes.
You may reuse or modify it freely for educational use.

<div align="center">
⭐ If you found this example helpful, star the repository!
Made with ❤️ by yogita-12307

</div> ```
