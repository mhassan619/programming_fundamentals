# **Chapter 14 — Dynamic Memory**

Ab Chapter 14 mein hum **Dynamic Memory Management** ko deeply study karenge.

Ek important baat: Chapter 11 mein humne `new` aur `delete` introduce kiye thay, aur Chapter 13 mein Heap Memory samjhi thi. Ab unhi concepts ko advanced practical level par cover karenge.

## **Chapter 14 Roadmap**

Is chapter ko 7 parts mein complete karenge:

1. Dynamic Memory Fundamentals — Revision & Deep Understanding
2. Dynamic Arrays — Allocation, Access & Resizing
3. Memory Leaks, Dangling Pointers & Common Bugs
4. Pointer Ownership & Memory Management
5. Dynamic 2D Arrays
6. Modern C++ Memory Management — Smart Pointers Introduction
7. Final Revision & Master Assessment

# **Part 1 — Dynamic Memory Fundamentals**

## **1. What is Dynamic Memory Allocation?**

Normally jab hum variable declare karte hain:

```cpp
int x = 10;
```

Toh compiler us variable ke liye required storage manage karta hai.

Lekin kabhi humein program run hone ke waqt memory ki requirement determine karni hoti hai.

For example:

- User se array ka size input lena.
- Runtime par objects create karna.
- Aisi data structures banana jinka size program execution ke dauran change ho.

Is requirement ko handle karne ke liye **Dynamic Memory Allocation** use hoti hai.

C++ mein raw dynamic allocation ke liye:

- `new`
- `delete`
- `new[]`
- `delete[]`

use hote hain.

## **2. Static vs Dynamic Allocation**

Dono approaches compare karte hain.

**Static-size local array:**

```cpp
int arr[5];
```

Is array ka size compile time par fixed hai.

**Dynamic array:**

```cpp
int n;

cin >> n;

int* arr = new int[n];
```

Ab array ka size runtime par input ke according determine hoga.

| Feature    | Fixed-size array                        | Dynamic array                      |
| ---------- | --------------------------------------- | ---------------------------------- |
| Size       | Fixed                                   | Runtime par determine ho sakta hai |
| Allocation | Automatic storage in this local example | Dynamic allocation                 |
| Access     | Array indexing                          | Array indexing through pointer     |
| Cleanup    | Automatic lifetime management           | Manual `delete[]` with raw `new[]` |

Note: Modern C++ mein dynamic-size arrays ke liye `vector` generally better choice hota hai. Hum Part 6 mein modern memory management bhi dekhenge.

## **3. Understanding&#x20;**`new`**&#x20;Operator**

`new` dynamically memory allocate karta hai aur allocated object ka address return karta hai.

Example:

```cpp
int* ptr = new int;
```

Is statement ko break karte hain:

```cpp
int* ptr;
```

Ek pointer variable declare hua jo integer ka address store kar sakta hai.

```cpp
new int;
```

Heap par ek integer object allocate hua.

Dono ko combine kiya:

```cpp
int* ptr = new int;
```

Ab pointer allocated integer ko point kar raha hai.

### **Assigning a value**

```cpp
int* ptr = new int;

*ptr = 50;

cout << *ptr;
```

Output:

```plaintext
50
```

Hum `*ptr` ke through allocated object ki value access kar rahe hain.

### **Initialization directly with&#x20;**`new`

Yeh bhi possible hai:

```cpp
int* ptr = new int(50);
```

Iska matlab hai integer object allocate karo aur uski initial value `50` set karo.

Modern initialization syntax:

```cpp
int* ptr = new int{50};
```

Dono examples mein allocated integer ki initial value 50 hogi.

## **4. Understanding&#x20;**`delete`**&#x20;Operator**

Jab dynamically allocated object ki zaroorat khatam ho jaye, toh uski memory release karni chahiye.

```cpp
int* ptr = new int(50);

cout << *ptr;

delete ptr;
```

Yahan:

- `new int(50)` memory allocate karta hai.
- `delete ptr` allocated integer object ki lifetime end karta hai aur uski storage release karta hai.

Important:

```cpp
delete ptr;
```

Pointer variable ko destroy nahi karta. Pointer variable ki apni lifetime hoti hai.

Agar pointer ab use nahi karna, toh:

```cpp
ptr = nullptr;
```

kar sakte ho.

Complete example:

```cpp
int* ptr = new int(50);

delete ptr;

ptr = nullptr;
```

`nullptr` ka matlab hai pointer currently kisi object ko point nahi kar raha.

## **5.&#x20;**`new`**&#x20;vs&#x20;**`new[]`

Yeh difference bohat important hai.

### **Single object allocation**

```cpp
int* ptr = new int(10);

delete ptr;
```

Yahan ek integer allocate hua, isliye `delete` use hoga.

### **Array allocation**

```cpp
int* arr = new int[5];

delete[] arr;
```

Yahan 5 integers ka array allocate hua, isliye `delete[]` use hoga.

**Golden Rule:**

| Allocation   | Deallocation   |
| ------------ | -------------- |
| `new int`    | `delete ptr`   |
| `new int[5]` | `delete[] arr` |

Mismatched allocation/deallocation undefined behaviour cause kar sakti hai.

## **6. What Happens If We Don't Use&#x20;**`delete`**?**

Example:

```cpp
void test() {

    int* ptr = new int(100);

}
```

Function return ho jayega.

Local pointer `ptr` ki lifetime end ho jayegi, lekin allocated integer automatically release nahi hoga.

Ab hum us allocated memory ka address lose kar chuke hain.

Is situation ko **Memory Leak** kehte hain.

Correct approach:

```cpp
void test() {

    int* ptr = new int(100);

    delete ptr;
}
```

Yahan allocated memory properly release ho rahi hai.

## **7. What Happens If&#x20;**`new`**&#x20;Fails?**

Memory allocation hamesha successful nahi hoti.

Example:

```cpp
int* ptr = new int[1000000000000];
```

Agar requested memory allocate nahi ho sakti, toh ordinary `new` generally `std::bad_alloc` exception throw karta hai.

Ek special form bhi hoti hai:

```cpp
int* ptr = new (nothrow) int[1000];
```

Iske liye:

```cpp
#include <new>
```

include karna hota hai.

`nothrow` allocation fail hone par `nullptr` return kar sakta hai.

Example:

```cpp
#include <iostream>
#include <new>
using namespace std;

int main() {

    int* ptr = new (nothrow) int[1000];

    if (ptr == nullptr) {
        cout << "Allocation failed";
    }
    else {
        cout << "Allocation successful";

        delete[] ptr;
    }

    return 0;
}
```

Note: Ordinary `new` aur `new (nothrow)` ka failure behaviour different hai.

## **8. Practice Questions**

Ab tumhari practice. Solutions abhi nahi de raha.

### **Q1. Predict the Output**

```cpp
#include <iostream>
using namespace std;

int main() {

    int* ptr = new int(20);

    *ptr = *ptr + 30;

    cout << *ptr;

    delete ptr;

    return 0;
}
```

### **Q2. Find the Mistake**

```cpp
int* arr = new int[10];

delete arr;
```

Is code mein kya issue hai? Correct version likho.

### **Q3. Conceptual Question**

Agar hum likhein:

```cpp
int* p = new int(100);

int* q = p;

delete p;
```

Toh:

1. Kya `p` aur `q` same object ko point kar rahe thay?
2. `delete p` ke baad `q` ka kya hoga?
3. Kya `q` ko safely dereference kar sakte hain?

### **Q4. Coding Challenge**

User se integer input lo aur dynamically ek integer allocate karo.

- Usmein user ki value store karo.
- Value print karo.
- Memory release karo.
- Pointer ko `nullptr` set karo.

### **Q5. Conceptual Challenge**

Explain karo ke yeh dono statements different kyun hain:

```cpp
int* p = new int;
```

```cpp
int* p = new int[5];
```

## **Part 1 Summary**

Aaj humne revise aur deepen kiya:

1. Dynamic Memory Allocation
2. Fixed-size vs Dynamic Allocation
3. `new` operator
4. `delete` operator
5. `new[]` vs `delete[]`
6. Memory Leaks
7. Allocation Failure and `nothrow`
8. `nullptr`