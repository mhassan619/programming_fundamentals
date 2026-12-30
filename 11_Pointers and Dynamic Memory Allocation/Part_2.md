# **Chapter 11 — Pointers & Dynamic Memory Management**

## **Part 2: Pointer Declaration, Initialization & Dereferencing**

### **1. Quick Revision — Part 1**

Pichle part mein humne seekha:

- Pointer ek variable hai jo memory address store karta hai.
- `&` address-of operator hai.
- `*` dereferencing operator hai.
- `nullptr` kisi object ko point na karne wale pointer ko represent karta hai.

Example:

```cpp
int num = 10;

int* ptr = &num;

cout << num;   // 10
cout << ptr;   // Address of num
cout << *ptr;  // 10
```

Ab pointers ko deeply samajhte hain.

## **2. Multiple Pointer Declaration**

C++ mein multiple pointers ek saath declare kar sakte hain.

```cpp
int a = 10;
int b = 20;

int* ptr1 = &a;
int* ptr2 = &b;

cout << *ptr1 << endl;
cout << *ptr2 << endl;
```

**Output:**

```plaintext
10
20
```

Yahan:

- `ptr1` variable `a` ko point kar raha hai.
- `ptr2` variable `b` ko point kar raha hai.

### **Important Syntax Difference**

```cpp
int* p1, p2;
```

Is declaration mein:

- `p1` pointer hai.
- `p2` normal integer variable hai.

Agar dono pointers chahiye:

```cpp
int *p1, *p2;
```

**Best practice:** Beginners ke liye separate declarations zyada readable hoti hain.

```cpp
int* p1;
int* p2;
```

## **3. Pointer Reassignment**

Pointer ko kisi doosre variable ka address bhi assign kar sakte hain.

Example:

```cpp
int a = 10;
int b = 20;

int* ptr = &a;

cout << *ptr << endl;

ptr = &b;

cout << *ptr << endl;
```

**Output:**

```plaintext
10
20
```

### **Dry Run**

Initially:

```plaintext
a = 10
b = 20
ptr = address of a
```

Therefore:

```cpp
*ptr = 10;
```

Ab:

```cpp
ptr = &b;
```

Pointer ab `b` ko point kar raha hai.

Therefore:

```cpp
*ptr = 20;
```

**Important:** Pointer reassignment se original variables ki values automatically change nahi hotin. Sirf pointer ka destination change hota hai.

### **Visualization**

```plaintext
Before reassignment:

ptr ──────> a (10)


After reassignment:

ptr ──────> b (20)
```

## **4. Changing Value vs Changing Address**

Ye dono concepts different hain.

### **Case A: Pointer ke through value change karna**

```cpp
int x = 10;

int* ptr = &x;

*ptr = 50;

cout << x;
```

Output:

```plaintext
50
```

Yahan pointer same variable ko point kar raha hai, lekin uski value change ho gayi.

### **Case B: Pointer ka address change karna**

```cpp
int x = 10;
int y = 20;

int* ptr = &x;

ptr = &y;

cout << x << endl;
cout << y << endl;
```

Output:

```plaintext
10
20
```

Yahan pointer ab `y` ko point kar raha hai. Dono variables ki values unchanged hain.

**Golden Rule:**

| Statement       | Meaning                                 |
| --------------- | --------------------------------------- |
| `*ptr = 50`     | Pointed variable ki value change        |
| `ptr = &y`      | Pointer ka destination change           |
| `ptr = nullptr` | Pointer kisi object ko point nahi karta |

## **5. Pointer to Pointer — Introduction**

Ab ek interesting concept.

Kya pointer ke address ko bhi kisi doosre pointer mein store kar sakte hain?

**Yes!**

Isay pointer to pointer kehte hain.

Example:

```cpp
int x = 10;

int* ptr = &x;

int** pptr = &ptr;
```

Yahan three levels hain:

1. `x` ek normal integer variable hai.
2. `ptr` ek pointer hai jo `x` ko point karta hai.
3. `pptr` ek pointer hai jo `ptr` ko point karta hai.

### **Visualization**

```plaintext
pptr
  |
  | points to
  v
 ptr
  |
  | points to
  v
  x
  |
  v
 10
```

### **Code**

```cpp
#include <iostream>
using namespace std;

int main()
{
    int x = 10;

    int* ptr = &x;

    int** pptr = &ptr;

    cout << x << endl;
    cout << *ptr << endl;
    cout << **pptr << endl;

    return 0;
}
```

**Output:**

```plaintext
10
10
10
```

### **Why?**

```cpp
x
```

Direct variable ki value.

```cpp
*ptr
```

Pointer ke through `x` ki value.

```cpp
**pptr
```

Pehle `pptr` se `ptr` access hota hai, phir `ptr` ke through `x` ki value.

**Important:** Pointer to pointer ko Part 6 mein detail se cover karenge. Abhi iska basic relationship samajhna enough hai.

## **6.&#x20;**`const`**&#x20;with Pointers**

Ye C++ ka important aur tricky concept hai.

`const` pointer ke saath different positions par use ho sakta hai.

Hum teen forms cover karenge.

### **A. Pointer to Constant**

```cpp
int x = 10;

const int* ptr = &x;
```

Iska matlab:

Pointer ke through `x` ki value modify nahi kar sakte.

```cpp
int x = 10;

const int* ptr = &x;

// *ptr = 50;  // Error

x = 50;        // Allowed

cout << *ptr;
```

Output:

```plaintext
50
```

**Why?**

Pointer ke through modification restricted hai, lekin original variable ko directly modify kar sakte hain.

### **B. Constant Pointer**

```cpp
int x = 10;
int y = 20;

int* const ptr = &x;
```

Iska matlab:

Pointer ka address change nahi kar sakte, lekin pointed variable ki value modify kar sakte hain.

```cpp
int x = 10;
int y = 20;

int* const ptr = &x;

*ptr = 50;    // Allowed

// ptr = &y;  // Error

cout << x;
```

Output:

```plaintext
50
```

### **C. Constant Pointer to Constant**

```cpp
int x = 10;

const int* const ptr = &x;
```

Iska matlab:

- Pointer ka destination change nahi kar sakte.
- Pointer ke through value modify nahi kar sakte.

```cpp
int x = 10;

const int* const ptr = &x;

// *ptr = 50;  // Error
// ptr = nullptr; // Error

cout << *ptr;
```

Output:

```plaintext
10
```

### **Complete Comparison**

| Declaration            | Value through pointer change? | Pointer reassignment? |
| ---------------------- | ----------------------------- | --------------------- |
| `int* ptr`             | Yes                           | Yes                   |
| `const int* ptr`       | No                            | Yes                   |
| `int* const ptr`       | Yes                           | No                    |
| `const int* const ptr` | No                            | No                    |

### **Easy Trick to Remember**

```cpp
const int* ptr;
```

Pointer ke through integer constant hai.

```cpp
int* const ptr;
```

Pointer khud constant hai.

```cpp
const int* const ptr;
```

Dono constant hain.

## **7. Uninitialized Pointer vs Null Pointer**

In dono ka difference bohat important hai.

### **Uninitialized Pointer**

```cpp
int* ptr;
```

Ismein indeterminate value hoti hai.

Is pointer ko dereference nahi karna chahiye.

```cpp
cout << *ptr;  // Undefined behavior
```

### **Null Pointer**

```cpp
int* ptr = nullptr;
```

Ye explicitly initialized pointer hai jo kisi valid object ko point nahi karta.

```cpp
if(ptr == nullptr)
{
    cout << "No valid object";
}
```

Output:

```plaintext
No valid object
```

### **Comparison**

| Feature                         | Uninitialized | Null                |
| ------------------------------- | ------------- | ------------------- |
| Declaration                     | `int* p;`     | `int* p = nullptr;` |
| State                           | Indeterminate | Known null state    |
| Safe to compare with `nullptr`? | Not safely    | Yes                 |
| Safe to dereference?            | No            | No                  |

**Best practice:** Pointer ko declaration ke waqt initialize karo.

## **8. Pointer Assignment and Aliasing**

Aliasing ka matlab hai ke multiple pointers same variable ko point kar rahe hon.

Example:

```cpp
int num = 10;

int* p1 = &num;
int* p2 = &num;

*p1 = 100;

cout << num << endl;
cout << *p2 << endl;
```

**Output:**

```plaintext
100
100
```

### **Why?**

Dono pointers same memory location ko point kar rahe hain.

```plaintext
       p1
        |
        v
      num (100)
        ^
        |
       p2
```

Isliye `p1` ke through change karne par `p2` ko bhi updated value nazar aati hai.

## **9. Common Pointer Mistakes**

### **Mistake 1: Uninitialized pointer dereference**

```cpp
int* ptr;

*ptr = 10;  // Undefined behavior
```

Correct:

```cpp
int x = 10;

int* ptr = &x;
```

### **Mistake 2: Wrong pointer type**

```cpp
int x = 10;

double* ptr = &x;  // Compilation error
```

Correct:

```cpp
int* ptr = &x;
```

### **Mistake 3: Confusing&#x20;**`ptr`**&#x20;and&#x20;**`*ptr`

```cpp
int x = 10;

int* ptr = &x;

cout << ptr << endl;
cout << *ptr << endl;
```

- `ptr`: Address.
- `*ptr`: Value.

### **Mistake 4: Null pointer dereference**

```cpp
int* ptr = nullptr;

*ptr = 20;  // Undefined behavior
```

Pehle ensure karo pointer valid object ko point karta hai.

### **Mistake 5: Wrong reassignment assumption**

```cpp
int a = 10;
int b = 20;

int* ptr = &a;

ptr = &b;

cout << a;
```

Output:

```plaintext
10
```

Pointer change karne se `a` ki value change nahi hui.

# **10. Master Dry Run**

Ab ek combined example solve karte hain.

```cpp
#include <iostream>
using namespace std;

int main()
{
    int a = 5;
    int b = 15;

    int* ptr = &a;

    int** pptr = &ptr;

    *ptr = 10;

    ptr = &b;

    *ptr = 25;

    cout << a << endl;
    cout << b << endl;
    cout << **pptr << endl;

    return 0;
}
```

### **Dry Run Table**

| Step        | `a` | `b` | `ptr` points to | `**pptr` |
| ----------- | --- | --- | --------------- | -------- |
| Initial     | 5   | 15  | a               | 5        |
| `*ptr = 10` | 10  | 15  | a               | 10       |
| `ptr = &b`  | 10  | 15  | b               | 15       |
| `*ptr = 25` | 10  | 25  | b               | 25       |

**Final Output:**

```plaintext
10
25
25
```

Notice: `pptr` ab bhi `ptr` ko point kar raha hai. Jab `ptr` ka destination change hua, `pptr` ke through bhi updated destination access hua.

# **11. Practice Questions**

Ab khud attempt karo.

### **Q1 — Basic Pointer**

```cpp
int x = 100;
int* ptr = &x;
```

In expressions ka meaning batao:

1. `x`
2. `&x`
3. `ptr`
4. `*ptr`

### **Q2 — Output Prediction**

```cpp
int a = 10;
int b = 20;

int* ptr = &a;

ptr = &b;

*ptr = 50;

cout << a << endl;
cout << b;
```

### **Q3 — Pointer Aliasing**

```cpp
int x = 5;

int* p1 = &x;
int* p2 = &x;

*p1 = 30;
*p2 = 40;

cout << x;
```

### **Q4 — Const Pointer**

Identify karo kaun si statements valid hain:

```cpp
int a = 10;
int b = 20;

const int* ptr = &a;
```

- `*ptr = 50;`
- `ptr = &b;`
- `a = 100;`

### **Q5 — Tricky Dry Run**

```cpp
int x = 10;

int* ptr = &x;

int** pptr = &ptr;

**pptr = 50;

cout << x;
```

### **Q6 — Debugging**

```cpp
int x = 10;

int* ptr = nullptr;

ptr = &x;

*ptr = 100;

cout << x;
```

Kya ye code correct hai? Output batao.

### **Q7 — Coding Challenge**

Do integer variables banao aur pointers ki madad se unki values swap karo.

Expected:

```plaintext
Before:
a = 10
b = 20

After:
a = 20
b = 10
```

### **Q8 — Conceptual Interview Question**

`const int* ptr` aur `int* const ptr` mein actual difference explain karo, example ke saath.

## **Part 2 Completion Summary**

Is part mein humne cover kiya:

- Multiple pointer declarations
- Pointer reassignment
- Value modification vs address modification
- Pointer to pointer introduction
- Pointer to constant
- Constant pointer
- Constant pointer to constant
- Null vs uninitialized pointer
- Pointer aliasing
- Common pointer mistakes