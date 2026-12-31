# **Chapter 12 — References**

## **Part 3: Const References**

Chalo! Part 3 mein hum **const references** ko properly understand karte hain.

Part 2 mein humne dekha tha ke normal reference ke through function original variable ko modify kar sakta hai.

Lekin kabhi aisi situation hoti hai jahan:

- Humein original variable ki value access karni hoti hai.
- Humein uski copy nahi banani hoti.
- Lekin hum original variable ko modify bhi nahi karna chahte.

Yahan **const reference** ka concept use hota hai.

## **1. Const Reference kya hota hai?**

Const reference aisa reference hota hai jiske through hum original variable ki value read kar sakte hain, lekin modify nahi kar sakte.

Syntax:

```cpp
const dataType &referenceName = variableName;
```

Example:

```cpp
int x = 10;

const int &ref = x;
```

Ab hum `ref` ke through `x` ki value read kar sakte hain:

```cpp
cout << ref; // 10
```

Lekin modify nahi kar sakte:

```cpp
ref = 50; // Error
```

**Important:** `const` reference ke through modification rokta hai. Iska matlab yeh nahi ke original variable har possible way se constant ban gaya hai.

## **2. Normal Reference vs Const Reference**

Dono examples dekho:

### **Normal Reference**

```cpp
int x = 10;

int &ref = x;

ref = 50;

cout << x;
```

Output:

```plaintext
50
```

### **Const Reference**

```cpp
int x = 10;

const int &ref = x;

// ref = 50; // Error

cout << ref;
```

Output:

```plaintext
10
```

Comparison:

| Feature                    | Normal Reference | Const Reference |
| -------------------------- | ---------------- | --------------- |
| Value read                 | Yes              | Yes             |
| Reference se value modify  | Yes              | No              |
| Original variable ka alias | Yes              | Yes             |
| Declaration                | `int &r`         | `const int &r`  |

## **3. Important Concept: Original Variable Still Changeable Hai**

Is example ko carefully dekho:

```cpp
int x = 10;

const int &ref = x;

x = 100;

cout << ref;
```

Output:

```plaintext
100
```

Confusion ho sakti hai ke humne reference ko `const` banaya tha, phir value change kaise hui?

Reason:

`const int &ref` ka matlab hai ke **ref ke through modification allowed nahi hai**.

Lekin original variable `x` abhi bhi normal variable hai.

Isliye:

```cpp
x = 100;
```

Allowed hai.

Aur kyun ke `ref` bhi usi variable ko access karta hai, woh updated value read kar sakta hai.

**Remember:** Const reference variable ko constant nahi banata; yeh reference ke through modification restrict karta hai.

## **4. Const Reference with Functions**

Ab iska sabse important use samajhte hain.

Suppose hum ek function banate hain jo number receive karke usko print karta hai.

Normal pass by value:

```cpp
void display(int x) {
    cout << x;
}
```

Ismein function ko value ki copy milti hai.

Ab reference use karte hain:

```cpp
void display(int &x) {
    cout << x;
}
```

Lekin yahan function ke andar `x` modify bhi kiya ja sakta hai.

Agar humein sirf value read karni hai aur modify nahi karni, to best approach:

```cpp
void display(const int &x) {
    cout << x;
}
```

Ab function:

- Original variable ki copy nahi banata.
- Original variable ko read kar sakta hai.
- Reference ke through modify nahi kar sakta.

### **Complete Example**

```cpp
#include <iostream>
using namespace std;

void display(const int &num) {
    cout << "Number: " << num << endl;

    // num = 100; // Error
}

int main() {
    int x = 50;

    display(x);

    cout << "Original: " << x;

    return 0;
}
```

Output:

```plaintext
Number: 50
Original: 50
```

## **5. Const Reference with Large Objects**

Yeh concept real-world C++ programming mein bohat useful hai.

Suppose hum function ko ek large object ya string pass karte hain.

### **Pass by Value**

```cpp
void display(string text) {
    cout << text;
}
```

Yahan string ki copy banegi.

### **Pass by Const Reference**

```cpp
void display(const string &text) {
    cout << text;
}
```

Yahan unnecessary copy nahi banegi.

Isliye const reference commonly use hota hai jab:

- Object ko modify nahi karna.
- Object ki copy avoid karni ho.
- Function ko original object read karne dena ho.

Example:

```cpp
#include <iostream>
#include <string>
using namespace std;

void display(const string &name) {
    cout << name << endl;
}

int main() {
    string student = "Ali";

    display(student);

    return 0;
}
```

Output:

```plaintext
Ali
```

## **6. Const Reference Temporary Values ko Bhi Bind Kar Sakta Hai**

Yeh thora advanced but important concept hai.

Example:

```cpp
const int &ref = 100;

cout << ref;
```

Output:

```plaintext
100
```

Normally reference ko existing variable ke saath initialize karte hain.

Lekin const lvalue reference temporary value ko bhi bind kar sakta hai.

Compiler temporary object ki lifetime ko reference ki lifetime tak extend kar deta hai, jab reference local variable ke taur par initialize hota hai.

Compare karo:

```cpp
int &ref = 100;        // Error
const int &ref = 100;  // Valid
```

Is difference ko yaad rakhna.

## **7. Three Types of Function Parameters**

Ab tak humne teen important approaches dekhi hain:

```cpp
void func1(int x);         // Pass by Value

void func2(int &x);        // Pass by Reference

void func3(const int &x);  // Pass by Const Reference
```

| Type           | Copy? | Original modify?      | Read? |
| -------------- | ----- | --------------------- | ----- |
| `int x`        | Yes   | No                    | Yes   |
| `int &x`       | No    | Yes                   | Yes   |
| `const int &x` | No    | No, through parameter | Yes   |

**Interview tip:** Jab function ko kisi large object ki sirf read-only access chahiye, const reference generally ek useful choice hoti hai.

## **8. Practice Questions**

Ab concepts check karte hain.

### **Q1 — Output predict karo**

```cpp
int main() {
    int x = 10;

    const int &r = x;

    x = 50;

    cout << r;

    return 0;
}
```

### **Q2 — Find the error**

```cpp
void update(const int &x) {
    x = 100;
}

int main() {
    int a = 10;
    update(a);
}
```

Error kahan hai aur kyun?

### **Q3 — Output predict karo**

```cpp
void calculate(const int &a, int &b) {
    b = a * 2;
}

int main() {
    int x = 10;
    int y = 5;

    calculate(x, y);

    cout << x << " " << y;
}
```

### **Q4 — Conceptual**

In dono mein kya difference hai?

```cpp
void display(string s);
```

```cpp
void display(const string &s);
```

Copy aur memory ke perspective se explain karo.

### **Q5 — Coding Practice**

Ek function `findSum()` banao jo do numbers ko `const reference` ke through receive kare aur unka sum return kare.

Example:

```plaintext
Input: 10 20
Output: 30
```