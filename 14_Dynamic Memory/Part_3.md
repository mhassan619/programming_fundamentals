# **Chapter 14 — Dynamic Memory**

## **Part 3: Memory Leaks, Dangling Pointers & Common Bugs**

Chalo bhai! Ab hum Dynamic Memory ka ek bohat important topic cover karne ja rahe hain.

DSA aur C++ programming mein sirf memory allocate karna enough nahi hota. Humein yeh bhi pata hona chahiye ke memory kab release karni hai, pointers kab invalid ho jate hain aur memory-related bugs kaise identify karne hain.

Is part mein 3 major concepts hain:

1. Memory Leak
2. Dangling Pointer
3. Undefined Behaviour

## **1. What is a Memory Leak?**

Memory leak tab hota hai jab hum dynamically memory allocate karte hain lekin usko properly release nahi karte, aur allocated memory ka access bhi lose kar dete hain.

Example:

```cpp
#include <iostream>
using namespace std;

int main() {

    int* ptr = new int(50);

    ptr = nullptr;

    return 0;
}
```

### **Problem kya hai?**

Pehle:

```cpp
int* ptr = new int(50);
```

Heap par integer allocate hua aur uska address `ptr` mein store hua.

Phir:

```cpp
ptr = nullptr;
```

Ab pointer kisi object ko point nahi kar raha.

Lekin heap par allocated integer abhi bhi exist karta hai. Humne uska address lose kar diya.

Ab us memory ko release karna possible nahi raha.

**Result: Memory Leak**

### **Correct Code**

```cpp
int* ptr = new int(50);

delete ptr;

ptr = nullptr;
```

Pehle memory release ki, phir pointer null kiya.

## **2. Memory Leak Through Pointer Reassignment**

Yeh bhi ek common mistake hai.

```cpp
int* ptr = new int(10);

ptr = new int(20);

delete ptr;
```

Is code ko carefully dry run karte hain.

**Step 1:**

```cpp
int* ptr = new int(10);
```

First allocation hui.

```plaintext
ptr ──────> [10]
```

**Step 2:**

```cpp
ptr = new int(20);
```

Second allocation hui aur uska address `ptr` mein store ho gaya.

```plaintext
Old allocation: [10]  (address lost)

ptr ───────────────> [20]
```

**Step 3:**

```cpp
delete ptr;
```

Sirf second allocation release hui.

Pehli allocation ka address lose ho chuka tha.

**Result: First allocation leaked.**

### **Correct Approach**

Agar pehli allocation ki zaroorat khatam ho gayi hai:

```cpp
int* ptr = new int(10);

delete ptr;

ptr = new int(20);

delete ptr;

ptr = nullptr;
```

## **3. What is a Dangling Pointer?**

Dangling pointer aisa pointer hota hai jo kisi aise object ko point karta hai jiski lifetime already end ho chuki ho, ya jiska storage release ho chuka ho.

Example:

```cpp
int* ptr = new int(100);

delete ptr;

cout << *ptr;
```

Yahan:

```cpp
delete ptr;
```

Heap object ki lifetime end kar deta hai.

Lekin `ptr` mein purana address reh sakta hai.

Ab:

```cpp
cout << *ptr;
```

invalid object ko access karne ki koshish hai.

Isse **Undefined Behaviour** hota hai.

Program crash bhi kar sakta hai, unexpected output bhi de sakta hai, ya seemingly normal behave kar sakta hai. Kisi result ki guarantee nahi hoti.

### **Correct Approach**

```cpp
int* ptr = new int(100);

delete ptr;

ptr = nullptr;

if (ptr != nullptr) {
    cout << *ptr;
}
```

Ab pointer null hai, isliye hum usko dereference nahi kar rahe.

Note: `nullptr` set karna sirf us pointer ko safe state mein rakhta hai. Agar doosre pointers bhi same object ko point kar rahe thay, toh woh automatically null nahi hote.

## **4. Dangling Pointer Through Local Variables**

Yeh case bhi bohat important hai.

```cpp
int* test() {

    int x = 100;

    return &x;
}

int main() {

    int* ptr = test();

    cout << *ptr;

    return 0;
}
```

### **Problem**

Function ke andar:

```cpp
int x = 100;
```

`x` ek local automatic variable hai.

Jab function return hota hai, `x` ki lifetime end ho jati hai.

Lekin humne uska address return kar diya.

Ab returned pointer valid object ko point nahi karta.

Usko dereference karna undefined behaviour hai.

**Golden Rule: Local automatic variable ka address return karke uski lifetime extend nahi hoti.**

## **5. Double Delete**

Example:

```cpp
int* ptr = new int(50);

delete ptr;

delete ptr;
```

Yahan same allocation ko do baar release karne ki koshish ho rahi hai.

Isse undefined behaviour hota hai.

Correct approach:

```cpp
int* ptr = new int(50);

delete ptr;

ptr = nullptr;
```

Ab accidental repeated cleanup:

```cpp
delete ptr;
```

safe hai, kyunke `delete nullptr` ka koi effect nahi hota.

## **6. Multiple Pointers and Dangling Pointers**

Yeh bohat tricky concept hai.

```cpp
#include <iostream>
using namespace std;

int main() {

    int* p = new int(100);

    int* q = p;

    cout << *p << endl;
    cout << *q << endl;

    delete p;

    return 0;
}
```

Output:

```plaintext
100
100
```

Ab memory diagram dekho:

Before deletion:

```plaintext
STACK                       HEAP

p ──────+
         |
         +──────────────> [100]
         |
q ──────+
```

After:

```cpp
delete p;
```

Conceptually:

```plaintext
STACK                       HEAP

p ──────+
         |
         +──────────────> [Released]
         |
q ──────+
```

Ab `p` aur `q` dono dangling pointers hain.

Agar hum:

```cpp
p = nullptr;
```

karen, toh sirf `p` null hoga.

`q` ab bhi dangling pointer rahega.

Yeh bohat important point hai:

> Ek pointer ko nullptr karne se doosre pointers automatically update nahi hote.

## **7. Use After Free**

Use after free tab hota hai jab allocated memory release karne ke baad usko dobara access karne ki koshish ki jaye.

Example:

```cpp
int* ptr = new int(50);

delete ptr;

*ptr = 100;
```

`delete` ke baad object ki lifetime end ho chuki hai.

Ab us memory mein value assign karna invalid hai.

Isko avoid karne ke liye ownership aur object lifetime ka proper management zaroori hai.

## **8. Returning the Same Pointer and Ownership Confusion**

Example:

```cpp
int* create() {

    int* ptr = new int(100);

    return ptr;
}

int main() {

    int* p = create();

    int* q = p;

    delete p;

    delete q;

    return 0;
}
```

Problem:

- `p` aur `q` same allocation ko point karte hain.
- `delete p` allocation release karta hai.
- `delete q` usi allocation ko dobara release karne ki koshish karta hai.

Yeh double delete hai.

Abhi ke liye ek simple ownership rule follow karo:

**Har raw dynamic allocation ka cleanup clearly manage hona chahiye.**

Agar multiple pointers same object ko point kar rahe hain, toh decide karo ke cleanup ki responsibility kis pointer ya owner ki hai.

Part 4 mein isi concept ko detail se cover karenge.

## **9. Common Memory Bugs — Quick Comparison**

| Bug              | Meaning                                                     | Example                          |
| ---------------- | ----------------------------------------------------------- | -------------------------------- |
| Memory Leak      | Allocated memory ka address lose ho jana ya cleanup na hona | `ptr = nullptr` before delete    |
| Dangling Pointer | Pointer invalid object ko point kare                        | `delete ptr` ke baad old pointer |
| Double Delete    | Same allocation ko twice release karna                      | `delete p; delete p;`            |
| Use After Free   | Released object ko access karna                             | `delete p; cout << *p;`          |
| Out of Bounds    | Array ki valid range se bahar access                        | `arr[5]` in size 5 array         |
| Invalid Delete   | Invalid address ko delete karna                             | `delete` on non-owned pointer    |

Note: Yeh bugs different hain, lekin kuch situations mein ek se zyada problems simultaneously ho sakti hain.

## **10. Advanced Concept — Memory Leak in Loops**

Ab ek interesting example:

```cpp
#include <iostream>
using namespace std;

int main() {

    for (int i = 0; i < 5; i++) {

        int* ptr = new int(i);

    }

    return 0;
}
```

Kya yeh code correct hai?

Nahi.

Har iteration mein new memory allocate ho rahi hai, lekin `delete` nahi ho raha.

Loop complete hone par local pointer variables ki lifetimes end ho jati hain, magar allocated objects release nahi hote.

**Correct Version:**

```cpp
#include <iostream>
using namespace std;

int main() {

    for (int i = 0; i < 5; i++) {

        int* ptr = new int(i);

        cout << *ptr << endl;

        delete ptr;
    }

    return 0;
}
```

Ab har iteration mein allocation ke baad memory release ho rahi hai.

## **11. Practice Questions**

Ab khud attempt karo. Is part mein output questions ke saath bug identification bhi important hai.

### **Q1. Find the Memory Leak**

```cpp
int* p = new int(10);

p = new int(20);

delete p;
```

Explain karo:

1. Kitni allocations hui?
2. Kitni release hui?
3. Memory leak kahan hui?

### **Q2. Predict the Output**

```cpp
#include <iostream>
using namespace std;

int main() {

    int* p = new int(10);

    int* q = p;

    *q = 50;

    cout << *p << endl;

    *p = 100;

    cout << *q << endl;

    delete p;

    return 0;
}
```

### **Q3. Identify the Bug**

```cpp
int* ptr = new int(50);

delete ptr;

ptr = nullptr;

cout << *ptr;
```

Kya issue hai?

### **Q4. Multiple Pointer Challenge**

```cpp
int* p = new int(10);

int* q = p;

int* r = q;

delete q;

p = nullptr;
```

Explain:

1. `p`, `q`, `r` ki conditions kya hain?
2. Kya `r` valid object ko point karta hai?
3. Kya `delete q` ke baad `p = nullptr` karne se `r` bhi null ho jayega?

### **Q5. Coding Challenge**

Ek program banao jo:

1. Dynamically 5 integers allocate kare.
2. User se values input le.
3. Maximum value find kare.
4. Array properly release kare.
5. Pointer ko `nullptr` set kare.

### **Q6. Advanced Bug-Finding Challenge**

```cpp
#include <iostream>
using namespace std;

int main() {

    int* arr = new int[3];

    arr[0] = 10;
    arr[1] = 20;
    arr[2] = 30;

    int* ptr = arr;

    delete[] arr;

    arr = nullptr;

    cout << *ptr;

    return 0;
}
```

Is program mein kya problem hai? Kya `arr = nullptr` karne se `ptr` bhi safe ho gaya?

## **Part 3 Summary**

Aaj humne cover kiya:

1. Memory Leak
2. Dangling Pointers
3. Double Delete
4. Use After Free
5. Invalid Pointer Access
6. Multiple Pointers and Shared Addresses
7. Memory Leaks in Loops
8. Pointer Reassignment Problems