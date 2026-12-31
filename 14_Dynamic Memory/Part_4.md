# **Chapter 14 — Dynamic Memory**

## **Part 4: Pointer Ownership & Memory Management**

Chalo bhai! Ab hum ek aisa concept study karenge jo C++ mein memory management samajhne ke liye bohat important hai: **Pointer Ownership**.

Part 3 mein humne dekha tha ke multiple pointers same memory ko point kar sakte hain. Lekin jab memory release karni ho, toh confusion create hoti hai:

- Memory release kaun karega?
- Kya har pointer `delete` kar sakta hai?
- Agar pointer function ko pass kar dein toh ownership kiski hogi?
- Agar function pointer return kare toh responsibility kiski hogi?

In sab questions ka answer ownership concept mein hai.

## **1. What is Pointer Ownership?**

Ownership ka simple meaning hai:

**Kisi dynamically allocated object ki memory management aur cleanup ki responsibility kis ke paas hai.**

Example:

```cpp
int* ptr = new int(100);
```

Yahan `ptr` ko hum allocated object ka owner samajh sakte hain.

Iska matlab hai ke currently `ptr` ke paas responsibility hai ke object ki lifetime properly manage ho.

```cpp
delete ptr;
ptr = nullptr;
```

Yahan owner ne memory release kar di.

Important: Raw pointers khud ownership enforce nahi karte. Ownership ek programming convention bhi ho sakti hai. Modern C++ mein smart pointers ownership ko zyada clearly represent karte hain.

## **2. One Pointer — One Owner**

Sabse simple ownership model:

```cpp
#include <iostream>
using namespace std;

int main() {

    int* ptr = new int(50);

    cout << *ptr << endl;

    delete ptr;

    ptr = nullptr;

    return 0;
}
```

Memory diagram:

```plaintext
STACK                    HEAP

ptr ------------------> [50]
```

`ptr` allocated object ko own karta hai.

Jab `delete ptr` execute hota hai:

```plaintext
STACK                    HEAP

ptr ------------------> [Released]
```

Uske baad pointer ko `nullptr` set kar diya.

Yeh simple ownership pattern hai.

## **3. Multiple Pointers — Ownership Confusion**

Ab yeh example dekho:

```cpp
int* p = new int(100);

int* q = p;
int* r = p;
```

Ab kya hua?

```plaintext
        p --------+
                  |
        q --------+------> [100]
                  |
        r --------+
```

Teeno pointers same object ko point kar rahe hain.

Lekin iska matlab yeh nahi ke teeno independent owners hain.

Agar hum:

```cpp
delete p;
```

kar dein, toh allocated object release ho jayega.

Ab `q` aur `r` dangling pointers ban jayenge.

**Important Rule: Multiple pointers ka same object ko point karna ownership share karne ke barabar nahi hota.**

Raw pointers automatically ownership rules manage nahi karte.

## **4. Passing Pointer to a Function**

Ab samajhte hain ke function ko pointer pass karne se ownership automatically transfer hoti hai ya nahi.

Example:

```cpp
#include <iostream>
using namespace std;

void display(int* ptr) {

    cout << *ptr << endl;
}

int main() {

    int* p = new int(100);

    display(p);

    delete p;

    return 0;
}
```

Output:

```plaintext
100
```

### **Dry Run**

1. `main()` mein memory allocate hui.
2. `p` allocated object ko point karta hai.
3. `display(p)` mein address copy hokar parameter `ptr` mein aata hai.
4. `ptr` aur `p` same object ko point karte hain.
5. Function sirf value print karta hai.
6. Function return hota hai.
7. `main()` mein `delete p` memory release karta hai.

Yahan ownership transfer nahi hui.

`display()` ne sirf pointer ki copy receive ki.

## **5. Passing Pointer and Deleting Inside Function**

Ab yeh example dekho:

```cpp
#include <iostream>
using namespace std;

void destroy(int* ptr) {

    delete ptr;
}

int main() {

    int* p = new int(100);

    destroy(p);

    p = nullptr;

    return 0;
}
```

Yahan:

- `p` aur `ptr` same object ko point karte hain.
- `destroy()` allocated object release kar deta hai.
- Function return hone ke baad `p` dangling pointer hota hai.
- `p = nullptr` karke us pointer ko safe state mein set kar diya.

Notice karo:

```cpp
void destroy(int* ptr)
```

Parameter pointer ki copy receive karta hai. `delete ptr` object ko release karta hai, lekin original pointer `p` automatically null nahi hota.

## **6. Passing Pointer by Reference**

Agar hum chahte hain ke function original pointer ko bhi `nullptr` set kar sake, toh pointer by reference pass kar sakte hain.

Example:

```cpp
#include <iostream>
using namespace std;

void destroy(int*& ptr) {

    delete ptr;

    ptr = nullptr;
}

int main() {

    int* p = new int(100);

    destroy(p);

    if (p == nullptr) {
        cout << "Pointer is null";
    }

    return 0;
}
```

Output:

```plaintext
Pointer is null
```

### **Important Syntax**

```cpp
int*& ptr
```

Iska matlab:

`ptr` is a reference to a pointer to an integer.

Yani function original pointer variable ko modify kar sakta hai.

Comparison:

| Parameter   | Behaviour                                        |
| ----------- | ------------------------------------------------ |
| `int* ptr`  | Pointer ki copy receive hoti hai                 |
| `int*& ptr` | Original pointer variable ka reference milta hai |
| `int** ptr` | Pointer ka address receive hota hai              |

Yeh distinction pointers aur references dono ke liye important hai.

## **7. Returning a Pointer — Ownership Responsibility**

Ab ek function pointer return karta hai:

```cpp
#include <iostream>
using namespace std;

int* create() {

    int* ptr = new int(500);

    return ptr;
}

int main() {

    int* p = create();

    cout << *p << endl;

    delete p;

    p = nullptr;

    return 0;
}
```

Output:

```plaintext
500
```

Yahan function ne allocated object's address return kiya.

Caller `main()` ne address receive kiya aur cleanup ki responsibility le li.

Ownership convention ke according:

```plaintext
create()
   |
   | allocates memory
   |
   v
returns address
   |
   v
main() receives address
   |
   v
main() releases memory
```

**Important:** Function pointer return karne se ownership automatically transfer nahi hoti. Programmer ko clearly define karna hota hai ke cleanup responsibility kiski hai.

## **8. Ownership Transfer with Raw Pointers**

Ab ek practical example:

```cpp
#include <iostream>
using namespace std;

void receive(int* ptr) {

    cout << *ptr << endl;

    delete ptr;
}

int main() {

    int* p = new int(200);

    receive(p);

    p = nullptr;

    return 0;
}
```

Yahan hum conventionally ownership `main()` se `receive()` ko de rahe hain.

Function `receive()`:

1. Pointer receive karta hai.
2. Object access karta hai.
3. Memory release karta hai.

Caller uske baad pointer ko use nahi karta.

**Note:** Raw pointer ownership transfer sirf convention hai. Compiler is rule ko enforce nahi karta. Isi wajah se modern C++ mein smart pointers prefer kiye jate hain.

## **9. Ownership vs Access**

Yeh dono concepts confuse mat karna.

**Ownership:** Memory cleanup ki responsibility.

**Access:** Object ki value read ya modify karne ki permission/capability.

Example:

```cpp
void printValue(const int* ptr) {

    cout << *ptr;
}
```

Yahan function pointer receive karta hai aur value read kar sakta hai.

Lekin function ko ownership nahi di gayi.

`const int*` ki wajah se function pointer ke through integer ki value modify bhi nahi kar sakta.

Example usage:

```cpp
int* p = new int(100);

printValue(p);

delete p;
```

`main()` hi cleanup karta hai.

## **10. Modern C++ Ownership — Smart Pointers Introduction**

Ab modern C++ ka ek important concept introduce karte hain.

Raw pointers ke saath memory management manually karni parti hai.

Agar programmer `delete` bhool jaye, toh memory leak ho sakti hai.

Isi problem ko reduce karne ke liye C++ mein **Smart Pointers** introduce kiye gaye.

Smart pointers automatically object ki lifetime manage karne mein help karte hain.

C++ mein `<memory>` header provide karta hai:

- `unique_ptr`
- `shared_ptr`
- `weak_ptr`

Inki detailed study Part 6 mein hogi.

### **Example:&#x20;**`unique_ptr`

```cpp
#include <iostream>
#include <memory>
using namespace std;

int main() {

    unique_ptr<int> ptr = make_unique<int>(100);

    cout << *ptr;

    return 0;
}
```

Output:

```plaintext
100
```

Yahan manually `delete` nahi likhna para.

Jab `ptr` ki lifetime end hogi, toh owned object automatically clean up ho jayega.

Isko **RAII (Resource Acquisition Is Initialization)** ke concept se relate karte hain.

RAII ka simple idea:

Resource acquire karna object initialization ke saath associate hota hai, aur object ki lifetime end hone par resource automatically release hota hai.

Is concept ko Part 6 mein detail se cover karenge.

## **11. Common Ownership Mistakes**

### **Mistake 1: Deleting Through Two Pointers**

```cpp
int* p = new int(10);

int* q = p;

delete p;

delete q;
```

Problem: Same object ko do baar delete kar rahe hain.

### **Mistake 2: Assuming Pointer Copy Means Ownership Copy**

```cpp
int* p = new int(10);

int* q = p;
```

`q` ko address ki copy mili hai. Iska matlab yeh nahi ke independent memory create hui.

### **Mistake 3: Forgetting Caller Responsibility**

```cpp
int* create() {
    return new int(50);
}

int main() {

    create();

    return 0;
}
```

Function allocated memory ka address return karta hai, lekin caller us address ko receive/store nahi karta.

Result: Memory leak.

### **Mistake 4: Using Pointer After Ownership Transfer**

Agar function ko ownership transfer kar di aur function ne memory release kar di, toh caller ko old pointer use nahi karna chahiye.

## **12. Practice Questions**

Ab khud attempt karo.

### **Q1. Predict the Output**

```cpp
#include <iostream>
using namespace std;

void display(int* ptr) {

    *ptr = 200;

}

int main() {

    int* p = new int(100);

    display(p);

    cout << *p;

    delete p;

    return 0;
}
```

### **Q2. Understand Pointer Reference**

```cpp
#include <iostream>
using namespace std;

void change(int*& ptr) {

    ptr = nullptr;

}

int main() {

    int x = 10;

    int* p = &x;

    change(p);

    if (p == nullptr) {
        cout << "Null";
    }

    return 0;
}
```

Output kya hoga? `int*&` ka role explain karo.

### **Q3. Find the Ownership Problem**

```cpp
int* create() {

    int* ptr = new int(50);

    return ptr;
}

int main() {

    create();

    return 0;
}
```

Memory leak kyun ho rahi hai?

### **Q4. Conceptual Questions**

1. Ownership aur access mein kya difference hai?
2. Kya pointer copy karne se new heap object create hota hai?
3. Function ko pointer pass karne se ownership automatically transfer hoti hai?
4. `int*` aur `int*&` mein kya difference hai?
5. RAII ka basic concept kya hai?

### **Q5. Coding Challenge**

Ek function banao:

```cpp
void releaseMemory(int*& ptr);
```

Function:

1. Dynamically allocated integer receive kare.
2. Memory release kare.
3. Original pointer ko `nullptr` set kare.

`main()` mein function test karo.

### **Q6. Advanced Challenge**

Ek function:

```cpp
int* createArray(int size);
```

banao jo dynamically allocated array return kare.

`main()` mein:

1. Function call karo.
2. Returned array mein values store karo.
3. Values print karo.
4. Proper cleanup karo.

## **Part 4 Summary**

Aaj humne cover kiya:

1. Pointer Ownership
2. Single Owner Concept
3. Multiple Pointers and Ownership Confusion
4. Passing Pointers to Functions
5. Pointer by Reference (`int*&`)
6. Returning Pointers
7. Ownership Transfer
8. Ownership vs Access
9. RAII Introduction
10. Smart Pointers Introduction