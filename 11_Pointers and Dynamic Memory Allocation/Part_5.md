# **Chapter 11 — Pointers & Dynamic Memory Management (C++)**

## **Part 5: Dynamic Memory Management —&#x20;**`new`**&#x20;and&#x20;**`delete`

Aaj hum pointers ka ek bohat important aur practical concept cover karenge: **Dynamic Memory Allocation**.

Ab tak hum variables aur arrays ki memory mostly pehle se declare karte aaye hain. Lekin kya ho agar humein program run hote waqt decide karna ho ke kitni memory chahiye?

For example:

- User se array ka size input lena hai.
- Runtime par 5, 10 ya 100 elements ki memory chahiye.
- Program ko zaroorat ke mutabiq memory allocate karni hai.

Yahan `new` aur `delete` use hote hain.

Is part mein hum 7 concepts cover karenge.

## **1. Stack Memory vs Heap Memory**

Sab se pehle memory ke do important areas samjho.

### **A. Stack Memory**

Jab hum normal local variables declare karte hain, unki storage generally automatic storage duration ke saath manage hoti hai.

Example:

```cpp
int main() {
    int num = 10;
    double price = 25.5;

    return 0;
}
```

Yahan `num` aur `price` local variables hain. Inki lifetime scope ke saath associated hai.

Jab function complete hota hai, local variables ki lifetime end ho jati hai.

### **B. Heap Memory (Dynamic Storage)**

Heap ko C++ mein dynamic storage area ke taur par samjho.

Is memory ko hum runtime par allocate kar sakte hain.

Example:

```cpp
int* ptr = new int;
```

Yahan:

- `new int` dynamically ek integer ke liye memory allocate karta hai.
- `new int` us memory ka address return karta hai.
- `ptr` us address ko store karta hai.

Conceptually:

```plaintext
Pointer variable (ptr)
       |
       | stores address
       v
Dynamic memory
       |
       v
      int
```

Important distinction:

`ptr` khud ek local pointer variable ho sakta hai, jabke `new int` se allocated integer dynamic storage mein hota hai.

## **2. Using&#x20;**`new`**&#x20;to Allocate Memory**

### **Example 1: Single Integer**

```cpp
#include <iostream>
using namespace std;

int main() {

    int* ptr = new int;

    *ptr = 50;

    cout << *ptr;

    delete ptr;

    return 0;
}
```

**Output:**

```plaintext
50
```

### **Step-by-Step Explanation**

**Step 1:**

```cpp
int* ptr = new int;
```

Ek integer ke liye dynamic memory allocate hui aur uska address `ptr` mein store hua.

**Step 2:**

```cpp
*ptr = 50;
```

Dereferencing se allocated memory mein 50 store kar diya.

**Step 3:**

```cpp
cout << *ptr;
```

Dynamic memory ki value print hui.

**Step 4:**

```cpp
delete ptr;
```

Allocated memory release kar di.

### **Important**

`delete ptr` ke baad pointer variable `ptr` automatically destroy nahi hota. Pointer variable ki apni lifetime alag hai.

Lekin ab woh allocated object ko point nahi karta. Isliye use dobara dereference karna invalid hai.

Achi practice:

```cpp
delete ptr;
ptr = nullptr;
```

## **3. Initializing Dynamic Memory**

Hum `new` ke saath value initialize bhi kar sakte hain.

```cpp
int* ptr = new int(100);
```

Ab dynamically allocated integer ki initial value 100 hai.

Complete example:

```cpp
#include <iostream>
using namespace std;

int main() {

    int* ptr = new int(100);

    cout << *ptr;

    delete ptr;
    ptr = nullptr;

    return 0;
}
```

Output:

```plaintext
100
```

### **More Examples**

```cpp
int* a = new int(10);

double* b = new double(25.5);

char* c = new char('A');
```

Yahan har pointer apne respective data type ki dynamically allocated memory ko point kar raha hai.

## **4. Dynamic Arrays Using&#x20;**`new[]`

Ab sab se important part: Dynamic Arrays.

Suppose user se array ka size input lena hai.

Humein pehle se nahi pata ke user 5 enter karega, 10 ya 100.

Normal fixed-size array:

```cpp
int arr[5];
```

Ismein size declaration ke waqt fixed hai.

Dynamic array:

```cpp
int* arr = new int[5];
```

Yahan runtime par 5 integers ke liye memory allocate hoti hai.

### **Complete Example**

```cpp
#include <iostream>
using namespace std;

int main() {

    int size;

    cout << "Enter array size: ";
    cin >> size;

    int* arr = new int[size];

    for (int i = 0; i < size; i++) {
        cin >> arr[i];
    }

    cout << "Array elements: ";

    for (int i = 0; i < size; i++) {
        cout << arr[i] << " ";
    }

    delete[] arr;
    arr = nullptr;

    return 0;
}
```

### **Example Input**

```plaintext
Enter array size: 4
10 20 30 40
```

Output:

```plaintext
Array elements: 10 20 30 40
```

### **Explanation**

**Step 1:**

```cpp
int size;
cin >> size;
```

User se array ka size liya.

**Step 2:**

```cpp
int* arr = new int[size];
```

Runtime par `size` integers ke liye memory allocate ki.

**Step 3:**

```cpp
arr[i]
```

Dynamic array ko normal array ki tarah indexing se access kiya.

**Step 4:**

```cpp
delete[] arr;
```

Complete dynamically allocated array ki memory release kar di.

### **Important Rule**

Single object aur array ke liye deletion ka syntax different hai.

| Allocation   | Deallocation   |
| ------------ | -------------- |
| `new int`    | `delete ptr`   |
| `new int[5]` | `delete[] ptr` |

**Kabhi bhi&#x20;**`new[]`**&#x20;ke saath normal&#x20;**`delete`**&#x20;use mat karna.**

Aur isi tarah single `new` ke saath `delete[]` use nahi karna.

## **5. Dynamic Array with Initialization**

Dynamic array ko initialize bhi kar sakte hain.

```cpp
int* arr = new int[5]{10, 20, 30, 40, 50};
```

Complete example:

```cpp
#include <iostream>
using namespace std;

int main() {

    int* arr = new int[5]{10, 20, 30, 40, 50};

    for (int i = 0; i < 5; i++) {
        cout << arr[i] << " ";
    }

    delete[] arr;
    arr = nullptr;

    return 0;
}
```

Output:

```plaintext
10 20 30 40 50
```

Agar hum likhein:

```cpp
int* arr = new int[5]{};
```

Toh tamam integer elements zero-initialize honge.

```plaintext
0 0 0 0 0
```

Lekin:

```cpp
int* arr = new int[5];
```

Is case mein integer elements default-initialized hote hain, aur unki values indeterminate hoti hain. Unhein initialize kiye baghair read nahi karna chahiye.

## **6. Memory Leak — Very Important**

Memory leak tab hota hai jab dynamically allocated memory ki zaroorat khatam ho jaye, lekin program usay release na kare aur us tak access bhi kho de.

Example:

```cpp
int main() {

    int* ptr = new int(50);

    ptr = nullptr;

    return 0;
}
```

Yahan kya hua?

1. `new int(50)` ne dynamic memory allocate ki.
2. `ptr` uska address hold kar raha tha.
3. `ptr = nullptr` ne pointer ka address replace kar diya.
4. Ab allocated memory tak pohanchne ka koi pointer nahi raha.
5. Memory release nahi hui.

Ye memory leak hai.

### **Correct Version**

```cpp
int main() {

    int* ptr = new int(50);

    cout << *ptr << endl;

    delete ptr;
    ptr = nullptr;

    return 0;
}
```

Ab memory properly release ho gayi.

### **Memory Leak in Dynamic Arrays**

Incorrect:

```cpp
int* arr = new int[100];

arr = nullptr;
```

Correct:

```cpp
int* arr = new int[100];

delete[] arr;
arr = nullptr;
```

**Golden Rule:** Har successful manual `new` allocation ko matching `delete` aur har `new[]` allocation ko matching `delete[]` chahiye.

Modern C++ mein `std::vector` aur smart pointers aksar manual memory management se safer options hain. Hum inhein baad mein DSA aur modern C++ ke context mein use karenge.

## **7. Dangling Pointer and Double Delete**

Ye dono concepts memory safety ke liye bohat important hain.

### **A. Dangling Pointer**

Jab pointer aisi memory ko point kar raha ho jo release ho chuki ho, toh woh dangling pointer kehlata hai.

Example:

```cpp
int* ptr = new int(50);

delete ptr;

cout << *ptr;  // Invalid
```

`delete ptr` ke baad allocated object ki lifetime end ho gayi.

Pointer mein purana address reh sakta hai, lekin us address ko dereference karna undefined behavior hai.

Correct approach:

```cpp
int* ptr = new int(50);

delete ptr;
ptr = nullptr;
```

### **B. Double Delete**

Agar same allocation ko do baar delete karne ki koshish karo, toh undefined behavior hota hai.

Incorrect:

```cpp
int* ptr = new int(50);

delete ptr;
delete ptr;  // Undefined behavior
```

Correct:

```cpp
int* ptr = new int(50);

delete ptr;
ptr = nullptr;
```

`delete nullptr` karna safe hai, isliye cleanup ke baad pointer ko `nullptr` set karna useful hai.

# **Complete Example: Dynamic Array + Function**

Ab ek practical program dekhte hain jisme dynamic array allocate karenge, function ko pass karenge aur sum calculate karenge.

```cpp
#include <iostream>
using namespace std;

int calculateSum(const int* arr, int size) {

    int sum = 0;

    for (int i = 0; i < size; i++) {
        sum += arr[i];
    }

    return sum;
}

int main() {

    int size;

    cout << "Enter size: ";
    cin >> size;

    if (size <= 0) {
        cout << "Invalid size";
        return 0;
    }

    int* arr = new int[size];

    cout << "Enter elements: ";

    for (int i = 0; i < size; i++) {
        cin >> arr[i];
    }

    cout << "Sum = " << calculateSum(arr, size);

    delete[] arr;
    arr = nullptr;

    return 0;
}
```

### **Sample Input**

```plaintext
Enter size: 4
Enter elements: 5 10 15 20
```

### **Output**

```plaintext
Sum = 50
```

### **Is Program Mein Important Points**

1. `new int[size]` dynamic array allocate karta hai.
2. `arr` us array ke first element ko access karne ke liye pointer hai.
3. Function mein `const int*` use hua hai, taake function elements modify na kare.
4. `delete[] arr` poori dynamic array release karta hai.

**Note:** Real projects mein allocation failure aur exceptions bhi handle karne hote hain. Is beginner example mein hum basic memory-management flow par focus kar rahe hain.

# **Quick Revision Table**

| Concept          | Meaning                                 |
| ---------------- | --------------------------------------- |
| `new int`        | Single integer allocate                 |
| `new int(50)`    | Single integer with initial value 50    |
| `new int[5]`     | Five integers ka dynamic array          |
| `delete ptr`     | Single object release                   |
| `delete[] ptr`   | Dynamic array release                   |
| Memory leak      | Allocated memory release na karna       |
| Dangling pointer | Released object ko point karta pointer  |
| Double delete    | Same allocation ko dobara release karna |
| `nullptr`        | Null pointer value                      |

# **Practice Questions**

Ab concepts test karte hain. Pehle khud attempt karna.

## **Q1 — Output Prediction**

```cpp
int* ptr = new int(25);

*ptr = *ptr + 15;

cout << *ptr;

delete ptr;
```

Output kya hoga?

## **Q2 — Find the Error**

```cpp
int* arr = new int[5];

for (int i = 0; i < 5; i++) {
    arr[i] = i * 10;
}

delete arr;
```

Is code mein kya problem hai? Correct karo.

## **Q3 — Conceptual Question**

In dono mein exact difference explain karo:

```cpp
int* ptr = new int;
```

```cpp
int* ptr = new int[5];
```

Memory allocation aur deletion dono explain karna.

## **Q4 — Memory Leak**

```cpp
int* p = new int(10);

int* q = new int(20);

p = q;

delete p;
```

Kya is code mein memory leak hai? Agar hai toh explain karo.

## **Q5 — Coding: Dynamic Array**

User se array ka size input lo, dynamic array allocate karo, elements input lo aur unka sum calculate karo.

**Condition:** `new[]` aur `delete[]` correctly use karna.

## **Q6 — Coding: Dynamic Array Maximum**

Dynamic array allocate karke user se elements input lo aur maximum element find karo.

**Condition:** Array ka size runtime par input lena hai.

## **Q7 — Interview Question**

Agar hum ye likhein:

```cpp
int* ptr = new int(100);

delete ptr;

ptr = nullptr;
```

Toh `ptr = nullptr` ki zaroorat kyun hoti hai? Kya `delete` khud pointer ko `nullptr` bana deta hai?

## **Part 5 Complete**

Aaj humne cover kiya:

- Stack vs Heap memory
- `new` and `delete`
- Dynamic arrays using `new[]`
- Initialization
- Memory leaks
- Dangling pointers
- Double delete
- Dynamic arrays with functions