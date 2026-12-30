# **Chapter 11 — Pointers & Dynamic Memory Management (C++)**

## **Part 6: Double Pointers, Pointer Pitfalls & Advanced Concepts**

Bhai, ab hum pointers ke advanced concepts ki taraf aa gaye hain. Is part mein kuch aise concepts cover karenge jo output-based questions, debugging aur interviews mein kaafi important hain.

Aaj ke 7 topics:

1. Pointer to Pointer (`int**`)
2. Double Pointer with Functions
3. Changing a Pointer Through a Function
4. `void` Pointers
5. Wild Pointers
6. Null, Dangling and Valid Pointers — Difference
7. Common Pointer Traps and Advanced Practice

## **1. Pointer to Pointer (**`int**`**)**

Ab tak humne single pointer dekha:

```cpp
int num = 10;

int* ptr = &num;
```

Yahan:

- `num` ek integer variable hai.
- `ptr` ek pointer hai jo `num` ko point karta hai.
- `*ptr` se `num` ki value access hoti hai.

Ab suppose hum `ptr` ka address bhi kisi variable mein store karna chahte hain.

Yahan **pointer to pointer** use hota hai.

```cpp
int num = 10;

int* ptr = &num;

int** pptr = &ptr;
```

Ab memory relationship:

```plaintext
       pptr
        |
        | stores address of ptr
        v
       ptr
        |
        | stores address of num
        v
       num = 10
```

### **Dereferencing**

```cpp
cout << num << endl;
cout << *ptr << endl;
cout << **pptr << endl;
```

Output:

```plaintext
10
10
10
```

Teenon expressions same integer value access kar rahe hain.

### **Why&#x20;**`**pptr`**?**

Step by step:

```cpp
*pptr
```

Ye `ptr` ko access karta hai.

Aur:

```cpp
**pptr
```

Ye `ptr` ke through original integer `num` ko access karta hai.

### **Important Table**

| Expression | Meaning                   |
| ---------- | ------------------------- |
| `pptr`     | Address of pointer `ptr`  |
| `*pptr`    | Pointer `ptr`             |
| `**pptr`   | Original integer value    |
| `&pptr`    | Address of double pointer |
| `*ptr`     | Original integer value    |

## **2. Double Pointer with Functions**

Ab double pointer ko function ke saath use karte hain.

```cpp
#include <iostream>
using namespace std;

void changeValue(int** pptr) {

    **pptr = 100;
}

int main() {

    int num = 10;

    int* ptr = &num;

    changeValue(&ptr);

    cout << num;

    return 0;
}
```

### **Output**

```plaintext
100
```

### **Dry Run**

Initially:

```cpp
int num = 10;
int* ptr = &num;
```

Memory relationship:

```plaintext
ptr → num (10)
```

Function call:

```cpp
changeValue(&ptr);
```

Humne `ptr` ka address pass kiya.

Function parameter:

```cpp
void changeValue(int** pptr)
```

Ab `pptr` pointer variable `ptr` ko point kar raha hai.

Function ke andar:

```cpp
**pptr = 100;
```

Iska matlab:

1. `*pptr` se original pointer `ptr` access hua.
2. `**pptr` se original integer `num` access hua.
3. `num` ki value 100 ho gayi.

Final:

```plaintext
num = 100
```

## **3. Changing a Pointer Through a Function**

Ye double pointer ka sab se practical use hai.

Suppose function ke andar hum pointer ko kisi naye address par point karwana chahte hain.

Pehle ye code dekho:

```cpp
#include <iostream>
using namespace std;

void changePointer(int* ptr) {

    int x = 50;

    ptr = &x;
}

int main() {

    int num = 10;

    int* p = &num;

    changePointer(p);

    cout << *p;

    return 0;
}
```

**Output:**

```plaintext
10
```

### **Aisa kyun?**

Function ko pointer ki copy mili thi.

```plaintext
Original pointer p ──→ num

Function pointer ptr ──→ num
```

Jab function mein:

```cpp
ptr = &x;
```

likha, toh sirf local pointer `ptr` change hua. Original pointer `p` par koi effect nahi hua.

### **Correct Method: Double Pointer**

```cpp
#include <iostream>
using namespace std;

void changePointer(int** ptr) {

    static int x = 50;

    *ptr = &x;
}

int main() {

    int num = 10;

    int* p = &num;

    changePointer(&p);

    cout << *p;

    return 0;
}
```

Output:

```plaintext
50
```

### **Important:&#x20;**`static int x`

Yahan `static` isliye use kiya hai kyun ke function return hone ke baad bhi `x` ki lifetime continue karti hai.

Agar hum simple local variable use karte:

```cpp
void changePointer(int** ptr) {
    int x = 50;
    *ptr = &x;
}
```

Toh function return hone ke baad `x` ki lifetime end ho jati. Original pointer invalid memory ko point karta — yani dangling pointer.

**Golden Rule:** Function ke local non-static variable ka address return karke ya pointer mein save karke function ke bahar use nahi karna chahiye.

## **4. Void Pointer (**`void*`**)**

Ab ek special pointer type dekhte hain.

Normal pointer specific data type ko point karta hai:

```cpp
int* p1;
double* p2;
char* p3;
```

Lekin `void*` ek generic object pointer hai.

```cpp
int num = 10;

void* ptr = &num;
```

Yahan `ptr` integer ka address store kar sakta hai, lekin directly dereference nahi kar sakte.

Incorrect:

```cpp
cout << *ptr;
```

Ye compile nahi hoga, kyun ke compiler ko nahi pata ke `void*` kis type ke object ko point kar raha hai.

### **Correct Method: Type Casting**

```cpp
#include <iostream>
using namespace std;

int main() {

    int num = 10;

    void* ptr = &num;

    cout << *(static_cast<int*>(ptr));

    return 0;
}
```

Output:

```plaintext
10
```

Yahan:

```cpp
static_cast<int*>(ptr)
```

`void*` ko `int*` mein convert karta hai.

Phir:

```cpp
*(static_cast<int*>(ptr))
```

integer ki value access karta hai.

**Important:** Casting tabhi safe hai jab pointer asal mein compatible type ke valid object ko point kar raha ho.

## **5. Wild Pointers**

Wild pointer woh pointer hota hai jo declare toh ho gaya ho lekin initialize na kiya gaya ho.

Example:

```cpp
int* ptr;

cout << *ptr;
```

Yahan `ptr` ke andar indeterminate value hai.

Hum nahi jaante ke woh kis address ko point kar raha hai.

Isliye dereference karna undefined behavior hai.

### **Correct Initialization**

Agar abhi kisi object ka address available nahi:

```cpp
int* ptr = nullptr;
```

Baad mein:

```cpp
int num = 50;

ptr = &num;

cout << *ptr;
```

Output:

```plaintext
50
```

### **Difference**

```cpp
int* p1;
int* p2 = nullptr;
```

- `p1`: uninitialized pointer; uski value indeterminate hai.
- `p2`: initialized null pointer; abhi kisi object ko point nahi karta.

Uninitialized pointer ko use karna avoid karo.

## **6. Null, Dangling and Valid Pointers**

In teen concepts ka difference clearly samjho.

### **A. Valid Pointer**

```cpp
int num = 10;

int* ptr = &num;

cout << *ptr;
```

`ptr` ek live integer object ko point kar raha hai.

Dereferencing valid hai.

### **B. Null Pointer**

```cpp
int* ptr = nullptr;
```

Ye kisi object ko point nahi karta.

```cpp
cout << *ptr;
```

Invalid — null pointer dereference.

### **C. Dangling Pointer**

```cpp
int* ptr = new int(50);

delete ptr;
```

Ab allocated integer ki lifetime end ho chuki hai, lekin `ptr` mein purana address reh sakta hai.

```cpp
cout << *ptr;
```

Invalid — dangling pointer dereference.

### **Comparison Table**

| Pointer Type     | Meaning                         | Dereference |
| ---------------- | ------------------------------- | ----------- |
| Valid pointer    | Live object ko point karta hai  | Allowed     |
| Null pointer     | Koi object point nahi karta     | Not allowed |
| Dangling pointer | Object ki lifetime end ho chuki | Not allowed |
| Wild pointer     | Initialize nahi hua             | Not allowed |

## **7. Common Pointer Traps and Advanced Concepts**

Ab kuch important tricky examples dekhte hain.

### **Trap 1: Changing Pointer vs Changing Value**

```cpp
int a = 10;
int b = 20;

int* ptr = &a;

*ptr = 50;

cout << a << endl;
cout << b << endl;
```

Output:

```plaintext
50
20
```

Kyun?

`*ptr = 50` ne original `a` ki value modify ki.

Ab ye dekho:

```cpp
int a = 10;
int b = 20;

int* ptr = &a;

ptr = &b;

*ptr = 50;

cout << a << endl;
cout << b << endl;
```

Output:

```plaintext
10
50
```

Yahan pointer ka destination change hua aur phir `b` ki value modify hui.

### **Trap 2: Pointer Copy**

```cpp
int num = 10;

int* p1 = &num;
int* p2 = p1;

*p2 = 100;

cout << num;
```

Output:

```plaintext
100
```

Kyun?

`p2` mein `p1` ka address copy hua. Dono pointers same variable ko point karte hain.

### **Trap 3: Const Pointer Revision**

```cpp
int num = 10;
int other = 20;

const int* ptr = &num;
```

Allowed:

```cpp
ptr = &other;
```

Not allowed:

```cpp
*ptr = 50;
```

Ab:

```cpp
int* const ptr2 = &num;
```

Allowed:

```cpp
*ptr2 = 50;
```

Not allowed:

```cpp
ptr2 = &other;
```

Ye distinction yaad rakhna.

### **Trap 4: Pointer and Array Access**

```cpp
int arr[4] = {10, 20, 30, 40};

int* ptr = arr;

cout << ptr[2];
```

Output:

```plaintext
30
```

Interesting baat: Pointer par bhi indexing syntax use ho sakta hai.

```cpp
ptr[2]
```

Equivalent hai:

```cpp
*(ptr + 2)
```

# **Practice Questions**

Ab advanced practice. In questions ko solve karne se pehle pointer diagrams draw karne ki koshish karna.

## **Q1 — Output Prediction**

```cpp
int num = 10;

int* ptr = &num;

int** pptr = &ptr;

**pptr = 50;

cout << num << endl;
cout << *ptr << endl;
cout << **pptr << endl;
```

Teenon outputs kya honge?

## **Q2 — Output Prediction**

```cpp
int a = 5;
int b = 15;

int* ptr = &a;

int** pptr = &ptr;

*pptr = &b;

**pptr = 100;

cout << a << endl;
cout << b << endl;
```

Har statement ka effect explain karo.

## **Q3 — Find the Error**

```cpp
void update(int** ptr) {

    int num = 100;

    *ptr = &num;
}

int main() {

    int x = 10;

    int* p = &x;

    update(&p);

    cout << *p;
}
```

Is code mein kya problem hai? Correct approach batao.

## **Q4 — Output Prediction**

```cpp
int num = 10;

int* p1 = &num;
int* p2 = p1;

*p1 = 20;
*p2 = 30;

cout << num;
```

Output aur reason.

## **Q5 — Conceptual**

In pointers mein difference explain karo:

```cpp
int* p1;
int* p2 = nullptr;
int num = 10;
int* p3 = &num;
```

Kaunsa pointer safe hai to dereference, aur kyun?

## **Q6 — Coding: Double Pointer**

Ek function banao jo `int**` receive kare aur original integer ki value 500 kar de.

Example:

```plaintext
Before: 10
After:  500
```

## **Q7 — Coding: Pointer Reassignment**

Ek function banao jo double pointer receive kare aur original pointer ko kisi doosre existing integer variable par point karwa de.

**Condition:** Function ke local non-static variable ka address use nahi karna.

## **Part 6 Complete**

Aaj humne cover kiya:

- Pointer to Pointer (`int**`)
- Double pointer with functions
- Pointer reassignment through functions
- Void pointers
- Wild pointers
- Null, dangling and valid pointers
- Pointer aliasing and const-pointer revision