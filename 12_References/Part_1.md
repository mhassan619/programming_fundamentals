# **Part 1 — Reference Basics**

## **1. Reference kya hota hai?**

C++ mein **reference kisi existing variable ka doosra naam (alias)** hota hai.

Matlab agar hum ek variable banate hain:

```cpp
int x = 10;
```

Aur phir uska reference banate hain:

```cpp
int &ref = x;
```

To ab `ref` aur `x` dono **same variable** ko represent karte hain.

**Memory concept**

**One variable: x**

# **10**

Same memory location

**x**

Original name

**ref**

Reference name

Dono names ek hi variable ko access karte hain.

## **2. Reference declare kaise karte hain?**

Syntax:

```cpp
dataType &referenceName = variableName;
```

Example:

```cpp
int x = 10;

int &ref = x;
```

Is code mein:

- `int` — reference ka data type.
- `&` — reference declare karne ke liye.
- `ref` — reference ka naam.
- `x` — jis existing variable ka reference banana hai.

**Important:** Reference ko declaration ke waqt initialize karna zaroori hai.

Yeh correct hai:

```cpp
int x = 10;
int &ref = x;
```

Yeh incorrect hai:

```cpp
int &ref; // Error
```

Reference ko baad mein kisi variable ke saath attach nahi kar sakte.

## **3. Reference ke through value change karna**

Ab ek important example dekhte hain:

```cpp
#include <iostream>
using namespace std;

int main() {
    int x = 10;

    int &ref = x;

    ref = 50;

    cout << "x = " << x << endl;
    cout << "ref = " << ref << endl;

    return 0;
}
```

**Output:**

```plaintext
x = 50
ref = 50
```

### **Dry Run**

| Step | Statement       | x  | ref |
| ---- | --------------- | -- | --- |
| 1    | `int x = 10;`   | 10 | —   |
| 2    | `int &ref = x;` | 10 | 10  |
| 3    | `ref = 50;`     | 50 | 50  |
| 4    | Print both      | 50 | 50  |

Notice karo: humne `ref` ko 50 assign kiya, lekin `x` bhi 50 ho gaya.

**Why?** Because `ref` koi separate variable nahi hai. Woh `x` ka doosra naam hai.

## **4. Kya reference ko kisi doosre variable se reassign kar sakte hain?**

Yeh concept bohat important hai.

```cpp
int a = 10;
int b = 20;

int &ref = a;

ref = b;
```

Ab kya hoga?

Kuch students sochte hain ke `ref` ab `b` ko refer karega.

**Lekin aisa nahi hota!**

`ref = b` ka matlab hai:

```cpp
a = b;
```

Result:

```plaintext
a = 20
b = 20
ref = 20
```

Reference ab bhi `a` ka hi alias hai.

**Golden Rule:** Reference initialize hone ke baad kisi doosre variable ka reference nahi ban sakta.

## **5. Reference ke important rules**

1. Reference ko declaration ke waqt initialize karna zaroori hai.
2. Reference ka data type original variable ke compatible hona chahiye.
3. Reference aur original variable same memory location ko access karte hain.
4. Reference ko baad mein doosre variable se reassign nahi kar sakte.
5. Reference ko use karne ke liye `*` dereference operator ki zaroorat nahi hoti.

## **6. Practice Questions**

Ab tum khud solve karo. Filhaal solutions nahi de raha.

### **Q1 — Output predict karo**

```cpp
int x = 5;
int &r = x;

r = 15;

cout << x << " " << r;
```

### **Q2 — Output predict karo**

```cpp
int a = 10;
int b = 20;

int &r = a;

r = b;
b = 50;

cout << a << " " << b << " " << r;
```

### **Q3 — Find the error**

```cpp
int x = 10;

int &r;
r = x;
```

Is code mein error kya hai aur kyun?

### **Q4 — Conceptual**

Kya reference aur original variable ka address same hota hai?

Agar haan, to is code ka output kya hoga?

```cpp
int x = 100;
int &r = x;

cout << &x << endl;
cout << &r << endl;
```