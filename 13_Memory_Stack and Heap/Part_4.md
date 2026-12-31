# **Chapter 13 — Memory: Stack & Heap**

## **Part 4: Heap Memory — Dynamic Memory Allocation**

Chalo bhai! Ab hum **Heap Memory** ko detail mein samajhte hain.

Part 1–3 mein humne Stack Memory, Stack Frames aur Function Call Stack cover kiya. Ab samajhte hain ke Heap Memory kya hoti hai, kaise kaam karti hai aur Stack se kaise different hai.

## **1. What is Heap Memory?**

Heap memory woh memory area hai jahan program runtime par dynamically memory allocate kar sakta hai.

Simple words mein:

- **Stack:** Local variables aur function calls ke liye commonly use hoti hai.
- **Heap:** Jab humein runtime par manually memory allocate karni ho, toh heap use karte hain.

C++ mein heap memory allocate karne ke liye `new` operator use hota hai.

Example:

```cpp
int* ptr = new int;
```

Is statement mein do important cheezein ho rahi hain:

1. `new int` heap par ek integer ke liye memory allocate karta hai.
2. `ptr` us allocated memory ka address store karta hai.

Conceptual memory diagram:

```plaintext
          STACK                         HEAP
    +----------------+           +----------------+
    | ptr            | --------> |      25        |
    | (address)      |           |  allocated int |
    +----------------+           +----------------+
```

Yahan `ptr` pointer variable hai, jabke `25` dynamically allocated integer ki example value hai.

## **2. Assigning a Value to Heap Memory**

```cpp
#include <iostream>
using namespace std;

int main() {

    int* ptr = new int;

    *ptr = 25;

    cout << *ptr;

    delete ptr;

    return 0;
}
```

**Output:**

```plaintext
25
```

### **Line-by-line explanation**

**Line 1:**

```cpp
int* ptr = new int;
```

- `int*` means pointer to an integer.
- `new int` heap par integer ke liye memory allocate karta hai.
- Returned address `ptr` mein store hota hai.

**Line 2:**

```cpp
*ptr = 25;
```

`*ptr` ka matlab hai us address par stored value.

Hum allocated memory mein `25` store kar rahe hain.

**Line 3:**

```cpp
cout << *ptr;
```

Heap memory se value read karke print karte hain.

**Line 4:**

```cpp
delete ptr;
```

Allocated memory release kar dete hain.

Important: `delete ptr` pointer variable ko delete nahi karta. Yeh us memory ko release karta hai jiska address `ptr` mein stored tha.

## **3. Heap Memory and Function Calls**

Ab ek important concept dekhte hain.

```cpp
#include <iostream>
using namespace std;

void display() {

    int* ptr = new int(100);

    cout << *ptr << endl;

    delete ptr;
}

int main() {

    display();

    return 0;
}
```

**Output:**

```plaintext
100
```

Jab `display()` execute hota hai:

1. `ptr` pointer variable create hota hai.
2. `new int(100)` heap par integer allocate karta hai aur uski value `100` set karta hai.
3. `ptr` us memory ka address hold karta hai.
4. `delete ptr` heap memory release karta hai.
5. Function return hota hai aur local pointer variable ki lifetime end ho jati hai.

Conceptual diagram:

```plaintext
During display():

STACK                         HEAP
+----------------+           +----------------+
| ptr            | --------> |      100       |
+----------------+           +----------------+

After delete ptr:

STACK                         HEAP
+----------------+           +----------------+
| ptr            |           | Memory freed   |
+----------------+           +----------------+
```

Note: `delete` ke baad `ptr` mein purana address reh sakta hai, lekin woh ab valid allocated object ko point nahi karta. Aise pointer ko dangling pointer kehte hain.

## **4. Heap Memory Lifetime**

Stack aur Heap ka ek major difference memory lifetime ka hai.

Example:

```cpp
void test() {

    int x = 10;

    int* ptr = new int(50);

    cout << x << endl;
    cout << *ptr << endl;

    delete ptr;
}
```

Yahan:

| Variable / Memory | Lifetime                              |
| ----------------- | ------------------------------------- |
| `x`               | Function scope ke end tak             |
| `ptr`             | Function scope ke end tak             |
| `new int(50)`     | Jab tak explicitly release na ki jaye |

Agar hum `delete ptr` na likhein, toh allocated memory release nahi hogi jab tak program terminate nahi hota. Is tarah ki situation memory leak create kar sakti hai.

## **5. Dynamic Allocation at Runtime**

Heap ka powerful use tab samajh aata hai jab humein program run hote waqt pata chale ke kitni memory chahiye.

Example:

```cpp
#include <iostream>
using namespace std;

int main() {

    int n;

    cout << "Enter size: ";
    cin >> n;

    int* arr = new int[n];

    for (int i = 0; i < n; i++) {
        cin >> arr[i];
    }

    for (int i = 0; i < n; i++) {
        cout << arr[i] << " ";
    }

    delete[] arr;

    return 0;
}
```

Agar user `n = 5` enter karta hai, toh runtime par 5 integers ke liye memory allocate hoti hai.

**Important syntax difference:**

```cpp
int* ptr = new int;       // One integer
delete ptr;
```

```cpp
int* arr = new int[5];    // Array of 5 integers
delete[] arr;
```

Array ke liye `delete[]` use karna zaroori hai.

## **6. Important Heap Memory Concepts**

| Concept            | Meaning                                                  |
| ------------------ | -------------------------------------------------------- |
| Dynamic allocation | Runtime par memory allocate karna                        |
| `new`              | Memory allocate karna                                    |
| `delete`           | Single allocated object release karna                    |
| `new[]`            | Dynamic array allocate karna                             |
| `delete[]`         | Dynamic array release karna                              |
| Memory leak        | Allocated memory ko release na karna                     |
| Dangling pointer   | Aisa pointer jo released ya invalid object ko point kare |

**C++ best practice:** Modern C++ mein raw `new` aur `delete` ke bajaye aksar `std::vector`, `std::unique_ptr` aur `std::shared_ptr` prefer kiye jate hain. Inko hum Chapter 14 mein detail se cover karenge.

## **7. Practice Questions**

Pehle khud solve karna. Solutions abhi nahi de raha.

### **Q1. Predict the Output**

```cpp
#include <iostream>
using namespace std;

int main() {

    int* p = new int(20);

    *p = *p + 10;

    cout << *p;

    delete p;

    return 0;
}
```

### **Q2. Understand the Memory**

```cpp
int main() {

    int x = 10;

    int* p = new int(50);

    int* q = p;

    cout << x << endl;
    cout << *p << endl;
    cout << *q << endl;

    delete p;

    return 0;
}
```

Explain:

1. `x`, `p`, `q` aur dynamically allocated integer mein se kaun stack par hai aur kaun heap par?
2. `p` aur `q` kya same memory ko point karte hain?
3. `delete p` ke baad `q` ki situation kya hogi?

### **Q3. Find the Mistake**

```cpp
int* ptr = new int[5];

delete ptr;
```

Is code mein kya mistake hai?

### **Q4. Coding Challenge**

User se array ka size input lo, dynamically array allocate karo, values input lo aur unka sum calculate karke print karo. End par allocated memory properly release karo.