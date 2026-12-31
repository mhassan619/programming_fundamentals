# **Chapter 13 — Memory: Stack & Heap**

## **Part 5: Stack vs Heap — Deep Comparison & Common Mistakes**

Chalo bhai! Ab tak hum Stack Memory, Stack Frames aur Heap Memory separately samajh chuke hain.

Is part mein dono ko compare karenge, taake tumhein clear ho jaye ke **kab stack use hoti hai, kab heap aur dono ki memory lifetime kaise work karti hai.**

## **1. Stack vs Heap — Basic Difference**

Sabse pehle overall comparison:

| Feature        | Stack                                | Heap                                            |
| -------------- | ------------------------------------ | ----------------------------------------------- |
| Main purpose   | Function calls and automatic storage | Dynamic memory allocation                       |
| Allocation     | Automatically managed                | Explicitly requested or managed by an allocator |
| Lifetime       | Usually scope/function lifetime      | Depends on allocation and deallocation          |
| Management     | Compiler/runtime                     | Programmer or memory-management mechanism       |
| Typical speed  | Allocation is often very fast        | Allocation may involve more overhead            |
| Size           | Usually more limited                 | Often allows larger allocations                 |
| Access         | Direct variable access               | Usually accessed through pointers/references    |
| Common problem | Stack overflow                       | Memory leaks, dangling pointers                 |

**Important:** Stack aur Heap ki exact implementation C++ standard guarantee nahi karta. Yeh common implementation model hai.

## **2. Same Program — Stack and Heap Together**

Ab ek example dekhte hain:

```cpp
#include <iostream>
using namespace std;

void display() {

    int x = 10;

    int* ptr = new int(50);

    cout << x << endl;
    cout << *ptr << endl;

    delete ptr;
}

int main() {

    display();

    return 0;
}
```

### **Memory understanding**

Jab `display()` execute hota hai:

```plaintext
             STACK                     HEAP
       +---------------+         +---------------+
       | x = 10        |         |               |
       +---------------+         |    50         |
       | ptr           | ------> |               |
       +---------------+         +---------------+
```

- `x` automatic local variable hai.
- `ptr` local pointer variable hai.
- `new int(50)` dynamically allocated integer create karta hai.

Notice karo:

**Pointer stack par ho sakta hai, lekin jis object ko woh point kar raha hai woh heap par ho sakta hai.**

Yeh distinction bohat important hai.

## **3. Lifetime Difference — Most Important Concept**

Is example ko carefully understand karo:

```cpp
#include <iostream>
using namespace std;

int* createNumber() {

    int* ptr = new int(100);

    return ptr;
}

int main() {

    int* p = createNumber();

    cout << *p;

    delete p;

    return 0;
}
```

**Output:**

```plaintext
100
```

### **Dry Run**

**Step 1:** `createNumber()` call hota hai.

**Step 2:** Heap par integer allocate hota hai:

```cpp
int* ptr = new int(100);
```

**Step 3:** `ptr` ka address return hota hai.

**Step 4:** Function return hone par local pointer variable `ptr` ki lifetime end ho jati hai.

Lekin heap par allocated integer abhi bhi exist karta hai.

**Step 5:** `main()` mein `p` returned address receive karta hai.

**Step 6:** `*p` se value `100` access hoti hai.

**Step 7:** `delete p` heap memory release kar deta hai.

Yahan ek important lesson:

> Function return hone se dynamically allocated memory automatically release nahi hoti.

### **Important contrast**

Ab is code ko dekho:

```cpp
int* wrongFunction() {

    int x = 100;

    return &x;
}
```

Yeh incorrect approach hai.

`x` local automatic variable hai. Function return hone ke baad uski lifetime end ho jati hai. Uska address return karne se valid object lifetime extend nahi hoti.

Returned pointer ko dereference karna undefined behaviour hai.

## **4. Stack Overflow vs Heap Allocation Failure**

Dono memory areas ke issues different ho sakte hain.

### **Stack Overflow**

Example:

```cpp
void test() {
    test();
}

int main() {
    test();
}
```

Yahan function continuously khud ko call karta rahega.

Har invocation ka apna logical call context hota hai. Eventually available call-stack resources exhaust ho sakte hain.

Is condition ko commonly **Stack Overflow** kehte hain.

### **Heap Allocation Failure**

Example:

```cpp
int* ptr = new int[1000000000000];
```

Agar requested allocation available resources se zyada ho, toh ordinary throwing `new` allocation failure par `std::bad_alloc` throw kar sakta hai.

Yeh stack overflow se different issue hai.

## **5. Common Memory Mistakes**

Yeh concepts interviews aur programming problems dono mein important hain.

### **Mistake 1: Memory Leak**

```cpp
int* ptr = new int(50);

ptr = new int(100);

delete ptr;
```

Problem kya hai?

Pehli allocation ka address overwrite ho gaya. Ab us memory ko release karne ka address humare paas nahi raha.

Is situation mein pehli allocation leak ho gayi.

### **Mistake 2: Dangling Pointer**

```cpp
int* ptr = new int(50);

delete ptr;

cout << *ptr;
```

`delete` ke baad pointer ab valid allocated object ko point nahi karta.

Usko dereference karna undefined behaviour hai.

### **Mistake 3: Double Delete**

```cpp
int* ptr = new int(50);

delete ptr;

delete ptr;
```

Same allocation ko dobara release karna undefined behaviour hai.

### **Mistake 4: Wrong Delete Operator**

```cpp
int* arr = new int[5];

delete arr;
```

Array allocation ke saath matching deallocation operator use hona chahiye:

```cpp
delete[] arr;
```

### **Mistake 5: Assuming Heap Means Unlimited Memory**

Heap bhi unlimited nahi hoti.

Available memory aur system resources limited hote hain. Large allocation fail ho sakti hai.

## **6. Stack vs Heap — Conceptual Dry Run**

Is code ko dekho:

```cpp
#include <iostream>
using namespace std;

int main() {

    int a = 10;

    int* p = new int(20);

    int b = 30;

    *p = 40;

    cout << a << endl;
    cout << *p << endl;
    cout << b << endl;

    delete p;

    return 0;
}
```

### **Memory representation**

Before `delete p`:

```plaintext
STACK                         HEAP
+----------------+           +----------------+
| a = 10         |           |                |
+----------------+           |    40          |
| p = address    | --------> |                |
+----------------+           +----------------+
| b = 30         |
+----------------+
```

Output:

```plaintext
10
40
30
```

`*p = 40` ne heap par allocated integer ki value update ki. Pointer variable `p` ka address change nahi hua.

## **7. Quick Revision — Interview Questions**

In questions ko conceptually understand karo:

1. Kya pointer hamesha stack par hota hai?
2. Kya heap memory automatically function return par release hoti hai?
3. Stack frame aur stack memory mein kya difference hai?
4. Memory leak aur dangling pointer mein kya difference hai?
5. Stack overflow aur heap allocation failure mein kya difference hai?
6. Kya local variable ka address safely function se return kar sakte hain?
7. `new[]` ke saath `delete` use karna correct hai?
8. Kya do pointers same heap object ko point kar sakte hain?

## **8. Practice Questions**

Ab tumhari turn. Pehle khud attempt karna.

### **Q1. Predict the Output**

```cpp
#include <iostream>
using namespace std;

int main() {

    int x = 5;

    int* p = new int(10);

    int* q = p;

    *q = 25;

    cout << x << endl;
    cout << *p << endl;
    cout << *q << endl;

    delete p;

    return 0;
}
```

### **Q2. Memory Classification**

```cpp
int globalVar = 100;

int main() {

    int localVar = 20;

    static int count = 5;

    int* ptr = new int(50);

    delete ptr;

    return 0;
}
```

Identify:

- Global/static storage duration objects.
- Automatic local variables.
- Dynamically allocated object.
- Pointer variable.

### **Q3. Find the Bugs**

```cpp
int* getValue() {

    int x = 20;

    int* p = new int(30);

    return &x;
}
```

Is code mein kya problems hain? Kya `p` ka allocated object bhi properly manage ho raha hai?

### **Q4. Conceptual Question**

Agar function ke andar:

```cpp
int* ptr = new int(100);
```

likha ho aur function return ho jaye, toh:

1. `ptr` ka kya hoga?
2. Heap object ka kya hoga?
3. Kya memory automatically release hogi?

### **Q5. Coding Challenge**

Ek function `createArray(int n)` banao jo:

1. Heap par `n` integers ka array allocate kare.
2. Array ko initialize kare.
3. Array ka pointer return kare.
4. `main()` mein returned array use karke values print karo.
5. Aakhir mein allocated memory release karo.

## **Part 5 Complete