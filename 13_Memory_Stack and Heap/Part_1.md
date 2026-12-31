# **Chapter 13 — Memory: Stack & Heap**

Chalo! Ab hum Chapter 13 start karte hain.

Yeh chapter bohat important hai, especially agar tum C++ mein pointers, references, functions, recursion aur dynamic memory ko deeply understand karna chahte ho.

Chapter 11 mein humne pointers aur dynamic allocation ka introduction liya tha. Chapter 12 mein references parhe. Ab hum samjhenge ke **program ki memory actually work kaise karti hai.**

Is chapter mein unnecessary repetition nahi hogi. Hum memory ke internal behaviour ko detail mein samjhenge.

## **Chapter 13 Roadmap**

| Part   | Topics                                            |
| ------ | ------------------------------------------------- |
| Part 1 | Computer Memory, Memory Addresses & Memory Layout |
| Part 2 | Stack Memory — Local Variables & Function Calls   |
| Part 3 | Stack Frames & Function Call Stack                |
| Part 4 | Heap Memory — Allocation & Lifetime               |
| Part 5 | Stack vs Heap — Deep Comparison & Common Mistakes |
| Part 6 | Advanced Concepts, Dry Runs & Final Assessment    |

# **Part 1 — Computer Memory & Memory Layout**

## **1. Computer Memory kya hoti hai?**

Jab hum koi program execute karte hain, to program ko apna data store karne ke liye memory chahiye hoti hai.

Example:

```cpp
int x = 10;
int y = 20;

int sum = x + y;
```

Ab computer ko kya karna hai?

1. Variable `x` ki value store karni hai.
2. Variable `y` ki value store karni hai.
3. Addition perform karna hai.
4. Result `sum` mein store karna hai.

Yeh tamam variables memory mein store hote hain.

**Simple definition:**

Memory computer ka woh area hai jahan program execution ke dauran data aur instructions store hote hain.

## **2. Memory Address kya hota hai?**

Har memory location ka ek address hota hai.

Bilkul aise samjho:

- House ka address hota hai.
- Us address par koi person rehta hai.
- Computer memory mein bhi locations hoti hain.
- Har location ko identify karne ke liye address use hota hai.

Example:

```cpp
int x = 10;

cout << x << endl;
cout << &x << endl;
```

Possible output:

```plaintext
10
0x61ff08
```

Yahan:

- `x` variable ki value `10` hai.
- `&x` variable ka memory address deta hai.

Address har execution aur environment mein different ho sakta hai.

### **Memory Visualization**

**Illustrative Memory Table**

| **Address** | **Variable** | **Value** |
| ----------- | ------------ | --------- |
| `1000`      | `x`          | **10**    |
| `1004`      | `y`          | **20**    |
| `1008`      | `sum`        | **30**    |

Addresses sirf samjhane ke liye hain; actual addresses different ho sakte hain.

## **3. Memory Address aur Pointer ka Relationship**

Chapter 11 mein humne pointers parhe thay. Ab unko memory ke saath connect karte hain.

```cpp
int x = 10;

int *ptr = &x;
```

Is code mein:

- `x` mein value `10` store hai.
- `&x` se `x` ka address milta hai.
- `ptr` mein woh address store hota hai.
- `*ptr` se us address par stored value access hoti hai.

Example:

```cpp
cout << x << endl;
cout << &x << endl;
cout << ptr << endl;
cout << *ptr << endl;
```

Possible output:

```plaintext
10
0x61ff08
0x61ff08
10
```

Notice karo:

```cpp
&x == ptr
```

Conceptually dono same address represent karte hain.

## **4. Program Memory Layout**

Ab sabse important concept.

Jab C++ program run hota hai, operating system us process ko virtual memory address space provide karta hai.

Is memory space mein different regions hote hain.

Common conceptual memory layout:

## **Process Memory Layout**

**Stack**

Function calls, local automatic variables

**Heap**

Dynamic memory allocation

**Data Segment**

Global and static variables

**Text / Code Segment**

Program instructions

Yeh simplified conceptual diagram hai. Actual memory layout OS, compiler aur architecture ke mutabiq different ho sakta hai.

Ab in regions ko individually samajhte hain.

### **A. Stack Memory**

Stack commonly store karta hai:

- Function ke local automatic variables.
- Function parameters.
- Function execution se related bookkeeping information.
- Return information, depending on implementation.

Example:

```cpp
void test() {
    int x = 10;
    int y = 20;
}

int main() {
    test();
}
```

`test()` execute hota hai to uske local variables ki lifetime start hoti hai.

Function return hone par un local automatic variables ki lifetime end ho jati hai.

Stack ko hum Part 2 aur Part 3 mein deeply study karenge.

### **B. Heap Memory**

Heap dynamic memory allocation ke liye use hota hai.

Example:

```cpp
int *ptr = new int;

*ptr = 100;

cout << *ptr;

delete ptr;
```

Yahan:

- `new int` dynamically allocated integer object create karta hai.
- `ptr` us object ka address hold karta hai.
- `delete ptr` object ki lifetime end karta hai aur allocated storage release karta hai.

Heap ko Part 4 mein detail se samjhenge.

### **C. Data Segment**

Global aur static storage duration wale variables generally data-related memory regions mein hote hain.

Example:

```cpp
int globalVar = 100;

void test() {
    static int count = 0;
}
```

`globalVar` aur `count` ki lifetime program ke execution ke dauran hoti hai.

### **D. Code Segment**

Is region mein program ki executable instructions hoti hain.

Example:

```cpp
int add(int a, int b) {
    return a + b;
}
```

Function ki compiled instructions executable code ka part hoti hain.

## **5. Stack, Heap aur Data Segment ka Example**

Ab ek complete example dekho:

```cpp
#include <iostream>
using namespace std;

int globalVar = 100;

int main() {

    int x = 10;

    static int y = 20;

    int *ptr = new int(50);

    cout << globalVar << endl;
    cout << x << endl;
    cout << y << endl;
    cout << *ptr << endl;

    delete ptr;

    return 0;
}
```

Conceptually:

| Variable / Object    | Storage / Location |
| -------------------- | ------------------ |
| `globalVar`          | Static storage     |
| `x`                  | Usually stack      |
| `y`                  | Static storage     |
| `ptr`                | Usually stack      |
| `new int(50)` object | Heap               |

**Important distinction:** Pointer `ptr` khud aur jis object ko woh point karta hai, dono separate cheezein hain.

`ptr` local variable hai, jabke `new int(50)` se create hone wala object dynamically allocated hai.

## **6. Memory Size aur Data Types**

Har data type memory mein kuch space use karta hai.

Example:

```cpp
cout << sizeof(int) << endl;
cout << sizeof(double) << endl;
cout << sizeof(char) << endl;
cout << sizeof(int*) << endl;
```

Common 64-bit systems par possible output:

```plaintext
4
8
1
8
```

Lekin exact sizes implementation-dependent hain.

**Important:** Pointer ka size uske pointed data type ke size ke equal hona zaroori nahi.

For example, many 64-bit systems par:

```cpp
sizeof(int)   // 4
sizeof(int*)  // 8
```

Pointer address store karta hai, integer value nahi.

# **Section 7 — Practice Questions**

Ab check karte hain ke Part 1 ke concepts samajh aaye hain ya nahi.

### **Q1 — Basic Memory**

```cpp
int a = 10;
int b = 20;

cout << &a << endl;
cout << &b << endl;
```

Kya dono addresses same honge ya different? Reason explain karo.

### **Q2 — Pointer Relationship**

```cpp
int x = 50;
int *p = &x;

cout << x << endl;
cout << *p << endl;
cout << &x << endl;
cout << p << endl;
```

Har statement ka purpose explain karo.

### **Q3 — Memory Classification**

Neeche diye gaye variables/objects ko classify karo:

```cpp
int global = 10;

int main() {
    int local = 20;

    static int count = 30;

    int *ptr = new int(40);

    delete ptr;
}
```

Identify:

- Stack
- Heap
- Static storage

### **Q4 — Conceptual**

Kya pointer variable aur dynamically allocated object same memory location par hote hain?

Example:

```cpp
int *ptr = new int(100);
```

Explain karo.

### **Q5 — Tricky**

```cpp
int x = 10;

int *p = &x;

*p = 50;

cout << x;
```

Output kya hoga aur kyun?

## **Part 1 Complete — Progress**

| Part | Topic                              | Status    |
| ---- | ---------------------------------- | --------- |
| 1    | Memory Basics & Layout             | Completed |
| 2    | Stack Memory                       | Next      |
| 3    | Stack Frames & Function Call Stack | Upcoming  |
| 4    | Heap Memory                        | Upcoming  |
| 5    | Stack vs Heap                      | Upcoming  |
| 6    | Advanced Concepts & Assessment     | Upcoming  |