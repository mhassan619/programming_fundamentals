# **Chapter 11 — Pointers & Dynamic Memory Management (C++)**

## **Part 3: Pointers with Arrays & Pointer Arithmetic**

Aaj hum pointers ko arrays ke saath connect karenge. Ye topic bohat important hai kyun ke aage DSA mein pointers, arrays, linked lists aur dynamic memory samajhne ke liye ye concepts kaam aayenge.

Is part mein hum **7 concepts** cover karenge.

## **1. Array Name and Pointer Relationship**

Sab se pehle ek simple array dekhte hain:

```cpp
int arr[5] = {10, 20, 30, 40, 50};
```

Memory mein array ke elements consecutive locations par store hote hain.

Conceptually:

| Element  | Value | Example address |
| -------- | ----- | --------------- |
| `arr[0]` | 10    | 1000            |
| `arr[1]` | 20    | 1004            |
| `arr[2]` | 30    | 1008            |
| `arr[3]` | 40    | 1012            |
| `arr[4]` | 50    | 1016            |

*Note: Addresses sirf understanding ke liye illustrative hain. Assume kar rahe hain `int` 4 bytes ka hai.*

Ab ye code dekho:

```cpp
int* ptr = arr;
```

Yahan humne array ka naam `arr` pointer ko assign kar diya.

**Lekin aisa kyun?**

Most expressions mein array ka naam automatically uske first element ke address mein convert ho jata hai.

Is liye:

```cpp
int* ptr = arr;
```

Conceptually equivalent hai:

```cpp
int* ptr = &arr[0];
```

Ab `ptr` first element ko point kar raha hai.

```cpp
cout << *ptr;
```

Output:

```plaintext
10
```

Important distinction:

- Array name khud pointer variable nahi hota.
- Lekin most expressions mein array name first element ke pointer mein convert ho jata hai.
- Pointer variable ko hum kisi doosre address par point karwa sakte hain, lekin array name ko reassign nahi kar sakte.

## **2.&#x20;**`arr[i]`**&#x20;and&#x20;**`*(arr + i)`**&#x20;Relationship**

Ye chapter ka bohat important concept hai.

Normally hum array access aise karte hain:

```cpp
int arr[5] = {10, 20, 30, 40, 50};

cout << arr[0] << endl;
cout << arr[1] << endl;
cout << arr[2] << endl;
```

Output:

```plaintext
10
20
30
```

Ab pointer notation dekho:

```cpp
cout << *(arr + 0) << endl;
cout << *(arr + 1) << endl;
cout << *(arr + 2) << endl;
```

Output:

```plaintext
10
20
30
```

Dono ka result same hai.

### **Golden Rule**

\\[ arr[i] = \*(arr+i) \\]

Iska matlab:

| Array notation | Pointer notation |
| -------------- | ---------------- |
| `arr[0]`       | `*(arr + 0)`     |
| `arr[1]`       | `*(arr + 1)`     |
| `arr[2]`       | `*(arr + 2)`     |
| `arr[3]`       | `*(arr + 3)`     |

### **Dry Run**

```cpp
int arr[4] = {5, 10, 15, 20};

cout << *(arr + 2);
```

Step by step:

1. `arr` first element ka address represent karta hai.
2. `arr + 2` second index ke element ka address deta hai.
3. `*` us address par stored value access karta hai.
4. `arr[2]` ki value `15` hai.

Output:

```plaintext
15
```

## **3. Pointer Traversal of an Array**

Ab hum pointer ki help se complete array traverse karenge.

Normal traversal:

```cpp
int arr[5] = {10, 20, 30, 40, 50};

for (int i = 0; i < 5; i++) {
    cout << arr[i] << " ";
}
```

Output:

```plaintext
10 20 30 40 50
```

Pointer traversal:

```cpp
int arr[5] = {10, 20, 30, 40, 50};

int* ptr = arr;

for (int i = 0; i < 5; i++) {
    cout << *(ptr + i) << " ";
}
```

Output:

```plaintext
10 20 30 40 50
```

Yahan:

- `ptr` first element ko point karta hai.
- `ptr + i` next elements ke addresses calculate karta hai.
- `*(ptr + i)` un addresses par stored values access karta hai.

### **Ek aur method: Pointer increment**

```cpp
int arr[5] = {10, 20, 30, 40, 50};

int* ptr = arr;

for (int i = 0; i < 5; i++) {
    cout << *ptr << " ";
    ptr++;
}
```

Output:

```plaintext
10 20 30 40 50
```

Yahan `ptr++` pointer ko next array element par move karta hai.

## **4. Pointer Arithmetic**

Pointer arithmetic ka matlab pointer ke address ke saath mathematical operations perform karna.

C++ mein commonly ye operations use hote hain:

```cpp
ptr++;
ptr--;
ptr + 2;
ptr - 2;
```

Lekin ek important baat samjho:

**Pointer increment ka matlab address mein sirf 1 byte add karna nahi hota.**

Pointer apne data type ke according move karta hai.

Suppose:

```cpp
int arr[3] = {10, 20, 30};

int* ptr = arr;
```

Assume `int` 4 bytes ka hai.

| Expression | Address |
| ---------- | ------- |
| `ptr`      | 1000    |
| `ptr + 1`  | 1004    |
| `ptr + 2`  | 1008    |

Kyun?

Because pointer `int` ko point kar raha hai, aur ek `int` 4 bytes ka hai.

Similarly:

```cpp
double* p;
```

Agar `double` 8 bytes ka hai, toh `p++` normally 8 bytes aage move karega.

### **Example**

```cpp
int arr[4] = {10, 20, 30, 40};

int* ptr = arr;

cout << *ptr << endl;

ptr++;

cout << *ptr << endl;

ptr++;

cout << *ptr << endl;
```

Output:

```plaintext
10
20
30
```

Dry run:

| Statement   | Pointer kis element par hai? | `*ptr` |
| ----------- | ---------------------------- | ------ |
| `ptr = arr` | `arr[0]`                     | 10     |
| `ptr++`     | `arr[1]`                     | 20     |
| `ptr++`     | `arr[2]`                     | 30     |

## **5. Pointer Subtraction and Comparison**

Pointers ke darmiyan subtraction bhi possible hai, lekin valid array context mein.

Example:

```cpp
int arr[5] = {10, 20, 30, 40, 50};

int* p1 = &arr[1];
int* p2 = &arr[4];

cout << p2 - p1;
```

Output:

```plaintext
3
```

Kyun?

- `p1` index 1 par hai.
- `p2` index 4 par hai.
- Difference = `4 - 1 = 3` elements.

Notice karo: result bytes mein nahi, **elements ki distance** mein hota hai.

### **Pointer Comparison**

```cpp
int arr[5] = {10, 20, 30, 40, 50};

int* p1 = &arr[1];
int* p2 = &arr[3];

if (p1 < p2) {
    cout << "p1 comes before p2";
}
```

Output:

```plaintext
p1 comes before p2
```

Same array ke elements ke pointers ko compare karna meaningful hai.

Important: Unrelated objects ke pointers ko aise compare karke array ordering assume nahi karni chahiye.

## **6.&#x20;**`sizeof(arr)`**&#x20;vs&#x20;**`sizeof(ptr)`

Ye bohat common interview aur output-based question hai.

```cpp
int arr[5] = {10, 20, 30, 40, 50};

int* ptr = arr;

cout << sizeof(arr) << endl;
cout << sizeof(ptr) << endl;
```

Assume:

- `int` = 4 bytes
- Pointer = 8 bytes (64-bit system)

Output:

```plaintext
20
8
```

**Why?**

`sizeof(arr)` complete array ka total size calculate karta hai.

\\[ 5 \times 4 = 20 \text{ bytes} \\]

Lekin `sizeof(ptr)` sirf pointer variable ka size batata hai. Pointer ko jis array ka address diya gaya hai, us array ka size nahi.

| Expression       | Meaning                  |
| ---------------- | ------------------------ |
| `sizeof(arr)`    | Complete array ka size   |
| `sizeof(ptr)`    | Pointer variable ka size |
| `sizeof(arr[0])` | First element ka size    |

### **Important Function Trap**

```cpp
void display(int arr[]) {
    cout << sizeof(arr);
}
```

Function ke parameter mein `int arr[]` effectively `int* arr` hota hai.

Is liye function ke andar `sizeof(arr)` pointer ka size dega, complete original array ka nahi.

Array ka size function mein separately pass karna hota hai.

## **7. One-Past-the-End Pointer**

Ab ek important safety concept.

```cpp
int arr[3] = {10, 20, 30};

int* ptr = arr;
```

Valid element addresses:

```plaintext
arr[0]
arr[1]
arr[2]
```

Hum pointer ko array ke last element ke just baad wali position tak move kar sakte hain:

```cpp
int* end = arr + 3;
```

Is pointer ko **one-past-the-end pointer** kehte hain.

Ye pointer banana aur compare karna allowed hai, lekin isko dereference karna allowed nahi.

```cpp
cout << *end;  // INVALID: undefined behavior
```

Array ke bahar memory access karna undefined behavior cause kar sakta hai.

### **Correct traversal using end pointer**

```cpp
int arr[3] = {10, 20, 30};

int* ptr = arr;
int* end = arr + 3;

while (ptr < end) {
    cout << *ptr << " ";
    ptr++;
}
```

Output:

```plaintext
10 20 30
```

Yahan `ptr` jab `end` tak pohanchta hai, loop stop ho jata hai. Hum `end` ko dereference nahi karte.

# **Complete Dry Run**

Ab ek combined example dekhte hain:

```cpp
#include <iostream>
using namespace std;

int main() {

    int arr[5] = {10, 20, 30, 40, 50};

    int* ptr = arr;

    cout << *ptr << endl;

    ptr++;

    cout << *ptr << endl;

    cout << *(ptr + 2) << endl;

    cout << arr[4] << endl;

    return 0;
}
```

### **Dry Run**

| Statement            | Explanation    | Output |
| -------------------- | -------------- | ------ |
| `int* ptr = arr`     | ptr → arr[0]   | —      |
| `cout << *ptr`       | First element  | 10     |
| `ptr++`              | ptr → arr[1]   | —      |
| `cout << *ptr`       | Second element | 20     |
| `cout << *(ptr + 2)` | arr[3]         | 40     |
| `cout << arr[4]`     | Fifth element  | 50     |

Final output:

```plaintext
10
20
40
50
```

# **Common Mistakes**

| Mistake                                   | Problem                                     |
| ----------------------------------------- | ------------------------------------------- |
| `int* ptr; cout << *ptr;`                 | Uninitialized pointer dereference           |
| `int* ptr = nullptr; cout << *ptr;`       | Null pointer dereference                    |
| `cout << *(arr + 5);` for array of size 5 | Out-of-bounds access                        |
| `ptr++` beyond one-past-end               | Invalid pointer arithmetic                  |
| Dereferencing `arr + size`                | One-past-end pointer cannot be dereferenced |
| Assuming `sizeof(ptr)` gives array size   | It gives pointer size                       |

# **Practice Questions**

Pehle khud solve karna. Answers abhi nahi de raha.

## **Q1 — Output Prediction**

```cpp
int arr[5] = {2, 4, 6, 8, 10};

int* ptr = arr;

cout << *ptr << endl;
cout << *(ptr + 3) << endl;

ptr++;

cout << *ptr << endl;
cout << *(ptr + 2) << endl;
```

Har output explain karna.

## **Q2 — Output Prediction**

```cpp
int arr[4] = {5, 10, 15, 20};

int* ptr = &arr[2];

cout << *ptr << endl;

ptr--;

cout << *ptr << endl;

ptr += 2;

cout << *ptr << endl;
```

## **Q3 — Find the Error**

```cpp
int arr[5] = {1, 2, 3, 4, 5};

int* ptr = arr;

for (int i = 0; i <= 5; i++) {
    cout << *(ptr + i) << " ";
}
```

Is code mein problem identify karo aur correct karo.

## **Q4 — Coding**

Pointer ki help se array ke tamam elements ka sum calculate karo.

**Condition:** Array indexing `arr[i]` use nahi karni.

## **Q5 — Coding**

Pointer ki help se array ka maximum element find karo.

**Condition:** `arr[i]` use nahi karna.

## **Q6 — Conceptual**

In expressions ka difference explain karo:

```cpp
ptr + 1
(*ptr) + 1
*(ptr + 1)
```

## **Q7 — Interview Question**

Agar:

```cpp
int arr[10];
int* ptr = arr;
```

Toh kya ye dono same hain?

```cpp
sizeof(arr)
sizeof(ptr)
```

Reason ke saath answer do.

## **Part 3 Complete**

Aaj humne arrays aur pointers ka relationship, pointer arithmetic, traversal, subtraction, comparison aur memory-size differences cover kar liye.