# **Chapter 11 — Pointers & Dynamic Memory Management (C++)**

## **Part 4: Pointers with Functions & Pass by Address**

Aaj hum samjhenge ke pointers ko functions ke saath kaise use karte hain aur function ke through original variables ko kaise modify kar sakte hain.

Ye topic bohat important hai kyun ke C++ mein **Pass by Value, Pass by Reference aur Pass by Address** teen different concepts hain.

Is part mein hum 6 concepts cover karenge.

## **1. Pass by Value — Quick Revision**

Sab se pehle pass by value revise karte hain.

```cpp
#include <iostream>
using namespace std;

void change(int x) {
    x = 100;
}

int main() {
    int num = 10;

    change(num);

    cout << num;

    return 0;
}
```

**Output:**

```plaintext
10
```

### **Aisa kyun hua?**

Jab humne:

```cpp
change(num);
```

call kiya, toh `num` ki value copy hokar function ke parameter `x` mein gayi.

Conceptually:

```plaintext
num = 10
  |
  | Copy
  v
x = 10
```

Ab function mein:

```cpp
x = 100;
```

Sirf local copy change hui. Original `num` ki value 10 hi rahi.

**Conclusion:** Pass by value mein function ko original variable ki copy milti hai.

## **2. Pass by Address Using Pointers**

Ab pointers ki help se same problem solve karte hain.

```cpp
#include <iostream>
using namespace std;

void change(int* ptr) {
    *ptr = 100;
}

int main() {
    int num = 10;

    change(&num);

    cout << num;

    return 0;
}
```

**Output:**

```plaintext
100
```

Ab samjho kya hua.

### **Step 1: Function call**

```cpp
change(&num);
```

`&num` ka matlab `num` ka address.

Suppose:

```plaintext
num = 10
Address = 1000
```

Toh function ko `1000` address mil gaya.

### **Step 2: Function parameter**

```cpp
void change(int* ptr)
```

`ptr` ek pointer hai jo integer ko point karta hai.

Ab:

```plaintext
ptr = 1000
```

Yani `ptr` original `num` ko point kar raha hai.

### **Step 3: Dereferencing**

```cpp
*ptr = 100;
```

`*ptr` ka matlab hai us address par stored original value.

Is liye `num` ki value change ho gayi.

```plaintext
Before: num = 10
After:  num = 100
```

**Golden Rule:**

```cpp
change(&num);   // Address pass kiya
```

```cpp
void change(int* ptr)   // Pointer receive kiya
```

```cpp
*ptr = 100;   // Original value modify ki
```

## **3. Pass by Reference vs Pass by Address**

Ye dono concepts aksar students confuse kar dete hain.

Dono se original variable modify ho sakta hai, lekin syntax different hai.

### **A. Pass by Reference**

```cpp
#include <iostream>
using namespace std;

void change(int &x) {
    x = 100;
}

int main() {
    int num = 10;

    change(num);

    cout << num;

    return 0;
}
```

Output:

```plaintext
100
```

Yahan:

```cpp
int &x
```

`x` original variable ka reference hai.

Function call mein address explicitly pass nahi kiya. C++ reference syntax use ki.

### **B. Pass by Address**

```cpp
#include <iostream>
using namespace std;

void change(int* ptr) {
    *ptr = 100;
}

int main() {
    int num = 10;

    change(&num);

    cout << num;

    return 0;
}
```

Output:

```plaintext
100
```

Yahan pointer receive hota hai aur dereferencing ke through original value modify hoti hai.

### **Difference Table**

| Feature          | Pass by Value | Pass by Reference     | Pass by Address               |
| ---------------- | ------------- | --------------------- | ----------------------------- |
| Parameter        | `int x`       | `int &x`              | `int* ptr`                    |
| Function call    | `fun(num)`    | `fun(num)`            | `fun(&num)`                   |
| Original modify? | No            | Yes                   | Yes, if dereferenced          |
| Copy of value?   | Yes           | No separate object    | Pointer value is copied       |
| Null possibility | No            | No nullable reference | Yes, pointer can be `nullptr` |

**Important interview point:**

Pass by address mein pointer khud bhi copy hota hai. Lekin copied pointer original variable ke address ko point karta hai, is liye dereferencing se original variable modify ho sakta hai.

## **4. Swap Function Using Pointers**

Ab ek practical example.

Hum do variables ki values swap karenge.

### **Code**

```cpp
#include <iostream>
using namespace std;

void swapNumbers(int* a, int* b) {

    int temp = *a;

    *a = *b;

    *b = temp;
}

int main() {

    int x = 10;
    int y = 20;

    swapNumbers(&x, &y);

    cout << "x = " << x << endl;
    cout << "y = " << y << endl;

    return 0;
}
```

### **Output**

```plaintext
x = 20
y = 10
```

### **Step-by-Step Dry Run**

Initially:

```plaintext
x = 10
y = 20
```

Function call:

```cpp
swapNumbers(&x, &y);
```

Function ke andar:

```cpp
void swapNumbers(int* a, int* b)
```

Ab:

```plaintext
a → x
b → y
```

**Statement 1:**

```cpp
int temp = *a;
```

`*a` ki value 10 hai.

```plaintext
temp = 10
```

**Statement 2:**

```cpp
*a = *b;
```

`*b` ki value 20 hai.

Ab:

```plaintext
x = 20
y = 20
temp = 10
```

**Statement 3:**

```cpp
*b = temp;
```

Ab:

```plaintext
x = 20
y = 10
```

Swap complete!

## **5. Pointers with Arrays in Functions**

Ab arrays ko pointer parameters ke through functions mein pass karte hain.

Yaad hai Part 3 mein humne padha tha ke function parameter mein array effectively pointer ban jata hai.

Example:

```cpp
#include <iostream>
using namespace std;

void display(int* ptr, int size) {

    for (int i = 0; i < size; i++) {
        cout << *(ptr + i) << " ";
    }
}

int main() {

    int arr[5] = {10, 20, 30, 40, 50};

    display(arr, 5);

    return 0;
}
```

Output:

```plaintext
10 20 30 40 50
```

### **Explanation**

Function call:

```cpp
display(arr, 5);
```

Yahan:

- `arr` first element ka address provide karta hai.
- `5` array ke elements ki count batata hai.

Function:

```cpp
void display(int* ptr, int size)
```

`ptr` array ke first element ko point karta hai.

Ab:

```cpp
*(ptr + i)
```

har element access karta hai.

### **Original Array Modify Karna**

Ab array ke elements modify karte hain.

```cpp
#include <iostream>
using namespace std;

void doubleValues(int* ptr, int size) {

    for (int i = 0; i < size; i++) {
        *(ptr + i) *= 2;
    }
}

int main() {

    int arr[4] = {2, 4, 6, 8};

    doubleValues(arr, 4);

    for (int i = 0; i < 4; i++) {
        cout << arr[i] << " ";
    }

    return 0;
}
```

Output:

```plaintext
4 8 12 16
```

**Aisa kyun?**

Kyun ke pointer original array ke elements ko access kar raha tha. Function ke andar modifications original array par apply hui hain.

## **6.&#x20;**`const`**&#x20;Pointers in Function Parameters**

Ab ek useful concept: agar hum chahte hain ke function array ko read kare lekin modify na kar sake, toh `const` use kar sakte hain.

```cpp
#include <iostream>
using namespace std;

void display(const int* ptr, int size) {

    for (int i = 0; i < size; i++) {
        cout << *(ptr + i) << " ";
    }
}

int main() {

    int arr[4] = {10, 20, 30, 40};

    display(arr, 4);

    return 0;
}
```

Output:

```plaintext
10 20 30 40
```

Yahan:

```cpp
const int* ptr
```

ka matlab hai ke function pointer ke through values modify nahi kar sakta.

Agar hum ye likhein:

```cpp
*ptr = 100;
```

Toh compilation error aayega.

Lekin pointer ko kisi doosre valid address par point karwana allowed hai:

```cpp
ptr++;
```

Kyun ke `const int*` mein pointer constant nahi, balkay pointed value ko pointer ke through modify karna restricted hai.

# **Important Comparison — Ek Hi Problem, 3 Methods**

Suppose humein `num` ki value 50 karni hai.

| Method            | Function              | Call           |
| ----------------- | --------------------- | -------------- |
| Pass by Value     | `void change(int x)`  | `change(num)`  |
| Pass by Reference | `void change(int &x)` | `change(num)`  |
| Pass by Address   | `void change(int* x)` | `change(&num)` |

Yaad rakho:

- Value: copy modify hoti hai.
- Reference: original variable ka reference use hota hai.
- Address: pointer ke through original variable access hota hai.

# **Practice Questions**

Ab tumhari practice. Inhein khud solve karna.

## **Q1 — Output Prediction**

```cpp
#include <iostream>
using namespace std;

void update(int* p) {
    *p = *p + 10;
}

int main() {

    int x = 20;

    update(&x);

    cout << x;

    return 0;
}
```

Output kya hoga? Dry run bhi karna.

## **Q2 — Output Prediction**

```cpp
#include <iostream>
using namespace std;

void test(int* p) {

    int x = 50;

    p = &x;

    *p = 100;
}

int main() {

    int num = 10;

    test(&num);

    cout << num;

    return 0;
}
```

Kya output 10 hoga ya 100? Reason explain karna.

## **Q3 — Find the Error**

```cpp
void update(int* ptr) {
    ptr = 100;
}

int main() {
    int num = 10;

    update(&num);

    cout << num;
}
```

Error identify karo aur function correct karo.

## **Q4 — Coding: Swap**

Do integers ko pointer parameters use karke swap karo.

**Condition:** Function ke andar temporary variable use kar sakte ho, lekin reference parameters use nahi karne.

## **Q5 — Coding: Array Sum**

Ek function banao jo pointer aur size receive kare aur array ka sum return kare.

**Condition:** `arr[i]` use nahi karna.

## **Q6 — Coding: Array Modification**

Ek function banao jo pointer receive kare aur array ke har element mein 5 add kare.

Example:

```plaintext
Original:  2 4 6 8
Modified:  7 9 11 13
```

## **Q7 — Conceptual Interview Question**

Agar function parameter ye hai:

```cpp
void display(const int* ptr, int size)
```

Toh kya hum:

1. `*ptr = 50;`
2. `ptr++;`
3. `ptr = nullptr;`

kar sakte hain? Har statement ka reason batao.

## **Part 4 Complete**

Aaj humne cover kiya:

- Pass by value
- Pass by address
- Pass by reference vs pass by address
- Pointer-based swap
- Arrays with pointer parameters
- `const int*` in functions