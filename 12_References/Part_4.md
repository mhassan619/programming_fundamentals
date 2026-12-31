# **Chapter 12 — References**

## **Part 4: Reference vs Pointer + Common Mistakes**

Chalo! Ab hum References aur Pointers ka comparison karenge. Yeh topic important hai kyun ke dono concepts similar lagte hain, lekin inke behaviour mein kuch fundamental differences hain.

Chapter 11 mein humne pointers detail se parhe thay. Ab un concepts ko references ke saath connect karte hain.

## **1. Reference vs Pointer — Basic Difference**

Sabse pehle dono ka syntax dekho:

```cpp
int x = 10;

// Reference
int &ref = x;

// Pointer
int *ptr = &x;
```

Yahan:

- `ref` — variable `x` ka doosra naam hai.
- `ptr` — ek pointer variable hai jo `x` ka address store karta hai.

### **Memory Visualization**

**Original variable: x**

# **10**

Memory address: 1000 (illustrative)

**Reference**

## **ref**

Alias of xSame variable

**Pointer**

## **ptr**

Stores address 1000Points to x

Note: Reference ke liye alag pointer-like storage implementation compiler choose kar sakta hai; conceptual level par reference `x` ka alias hai.

## **2. Value Access Karne Ka Difference**

Pointer ke through value access karne ke liye dereference operator `*` use hota hai.

```cpp
int x = 10;

int &ref = x;
int *ptr = &x;

cout << ref << endl;  // 10
cout << *ptr << endl; // 10
```

Yahan:

- `ref` directly value access karta hai.
- `*ptr` pointer ke stored address par maujood value access karta hai.

### **Value Modify Karna**

```cpp
ref = 50;
*ptr = 100;

cout << x;
```

Output:

```plaintext
100
```

Dono ne original variable `x` modify kiya.

## **3. Important Differences**

| Feature            | Reference                             | Pointer                                |
| ------------------ | ------------------------------------- | -------------------------------------- |
| Declaration        | `int &r = x`                          | `int *p = &x`                          |
| Initialization     | Declaration par zaroori               | Initialize karna strongly recommended  |
| Null               | Normal reference null nahi hota       | `nullptr` ho sakta hai                 |
| Reassignment       | Doosre object ka alias nahi ban sakta | Doosre address par point kar sakta hai |
| Access value       | `r`                                   | `*p`                                   |
| Address            | `&r`                                  | `p`                                    |
| Pointer arithmetic | Nahi                                  | Yes, valid cases mein                  |
| Indirection        | Automatic alias                       | Explicit dereferencing                 |

## **4. Kya Reference ko Reassign Kar Sakte Hain?**

Yeh bohat important interview question hai.

```cpp
int a = 10;
int b = 20;

int &ref = a;

ref = b;
```

Kya `ref` ab `b` ka reference ban gaya?

**No!**

`ref = b` ka matlab hai:

```cpp
a = b;
```

Final values:

```plaintext
a = 20
b = 20
ref = 20
```

Reference abhi bhi `a` ka alias hai.

Lekin pointer ke saath:

```cpp
int a = 10;
int b = 20;

int *ptr = &a;

ptr = &b;
```

Ab `ptr` `b` ko point karta hai.

Yahi dono ke darmiyan major difference hai.

## **5. Pointer Null Ho Sakta Hai, Reference Nahi**

Pointer:

```cpp
int *ptr = nullptr;
```

Yeh valid hai. Iska matlab pointer filhaal kisi valid object ko point nahi kar raha.

Lekin normal C++ reference:

```cpp
int &ref = nullptr; // Invalid
```

Yeh allowed nahi hai.

Reference ko valid object ya suitable expression se initialize karna hota hai.

**Important:** Pointer ko dereference karne se pehle ensure karo ke woh valid object ko point kar raha hai.

## **6. References with Arrays**

References arrays ke saath bhi kaam karte hain.

Example:

```cpp
int arr[3] = {10, 20, 30};

int (&ref)[3] = arr;

cout << ref[0] << endl;
cout << ref[1] << endl;
cout << ref[2] << endl;
```

Output:

```plaintext
10
20
30
```

Is declaration ko samjho:

```cpp
int (&ref)[3] = arr;
```

- `int` — array elements ka type.
- `(&ref)` — `ref` ek reference hai.
- `[3]` — reference 3 integers ke array ko refer karta hai.

Yeh normal array reference declaration hai.

## **7. Common Mistakes**

Ab kuch mistakes dekhte hain jo beginners commonly karte hain.

### **Mistake 1: Uninitialized Reference**

```cpp
int &r; // Error
```

Correct:

```cpp
int x = 10;
int &r = x;
```

### **Mistake 2: Reference ko Reassign Samajhna**

```cpp
int a = 10;
int b = 20;

int &r = a;

r = b;
```

Yeh reference reassignment nahi, `a = b` hai.

### **Mistake 3: Local Variable ka Reference Return Karna**

```cpp
int& getNumber() {
    int x = 10;
    return x; // Dangerous!
}
```

Function complete hone par local variable ki lifetime end ho jati hai. Uska reference return karna dangling reference create karta hai.

### **Mistake 4: Const Reference ko Modify Karna**

```cpp
int x = 10;

const int &r = x;

r = 50; // Error
```

Correct approach agar modification required ho:

```cpp
int &r = x;
r = 50;
```

### **Mistake 5: Pointer aur Reference Syntax Mix Karna**

```cpp
int x = 10;

int &r = x;
int *p = &x;

cout << r;  // Correct
cout << *p; // Correct
```

Yaad rakho: `r` ke saath dereference operator nahi lagana.

## **8. Interview-Level Comparison Example**

Is code ka output predict karo:

```cpp
#include <iostream>
using namespace std;

int main() {
    int a = 10;
    int b = 20;

    int &r = a;
    int *p = &a;

    r = 30;

    p = &b;

    *p = 40;

    cout << a << endl;
    cout << b << endl;
    cout << r << endl;

    return 0;
}
```

Dry run khud karne ki koshish karo:

| Operation | a  | b  | Reference r | Pointer p |
| --------- | -- | -- | ----------- | --------- |
| Initial   | 10 | 20 | a           | &a        |
| `r = 30`  | ?  | ?  | a           | &a        |
| `p = &b`  | ?  | ?  | a           | &b        |
| `*p = 40` | ?  | ?  | a           | &b        |

## **9. Practice Questions**

Ab tumhari practice!

### **Q1 — Output Predict Karo**

```cpp
int x = 10;
int y = 20;

int &r = x;
int *p = &y;

r = 50;
*p = 100;

cout << x << " " << y;
```

### **Q2 — Output Predict Karo**

```cpp
int a = 5;
int b = 10;

int &r = a;
int *p = &a;

p = &b;

r = 20;
*p = 30;

cout << a << " " << b;
```

### **Q3 — Find the Error**

```cpp
int x = 10;

int &r = x;

r = nullptr;
```

Error explain karo.

### **Q4 — Conceptual Question**

Pointer ko `nullptr` assign kar sakte hain, lekin normal reference ko kyun nahi?

### **Q5 — Coding Challenge**

Ek function `increment()` banao jo integer ka reference receive kare aur uski value 1 se increase kar de.

Example:

```plaintext
Before: 10
After:  11
```

### **Q6 — Tricky Question**

Kya yeh declaration valid hai?

```cpp
int arr[5] = {1, 2, 3, 4, 5};

int (&ref)[5] = arr;
```

Agar valid hai, to `ref[2] = 100` karne se original array modify hoga?