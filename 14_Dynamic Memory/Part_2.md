# **Chapter 14 — Dynamic Memory**

## **Part 2: Dynamic Arrays — Allocation, Access & Resizing**

Chalo bhai! Part 1 mein humne `new`, `delete`, `new[]` aur `delete[]` revise kiye thay.

Ab dynamic arrays ko deeply samajhte hain. Yeh topic important hai kyunke DSA mein arrays, vectors, linked lists aur doosri data structures samajhne ke liye dynamic memory ka concept clear hona chahiye.

## **1. What is a Dynamic Array?**

Dynamic array aisa array hai jiska size runtime par determine kiya ja sakta hai.

Example:

```cpp
int n;

cout << "Enter array size: ";
cin >> n;

int* arr = new int[n];
```

Agar user input deta hai:

```plaintext
5
```

Toh 5 integers ke liye dynamic memory allocate hogi.

Agar user input deta hai:

```plaintext
10
```

Toh 10 integers ke liye memory allocate hogi.

Yani array ka size program execute hote waqt decide ho raha hai.

## **2. How to Access Dynamic Array Elements?**

Dynamic array ko access karne ka tareeqa normal array jaisa hi hota hai.

```cpp
int* arr = new int[5];

arr[0] = 10;
arr[1] = 20;
arr[2] = 30;
arr[3] = 40;
arr[4] = 50;

for (int i = 0; i < 5; i++) {
    cout << arr[i] << " ";
}

delete[] arr;
```

**Output:**

```plaintext
10 20 30 40 50
```

Notice karo:

```cpp
arr[i]
```

Dynamic array ke elements access karne ke liye bilkul normal array ki tarah use hota hai.

### **Important: Array Indexing and Pointers**

C++ mein:

```cpp
arr[i]
```

Conceptually equivalent hai:

```cpp
*(arr + i)
```

Example:

```cpp
int* arr = new int[3];

arr[0] = 10;
arr[1] = 20;
arr[2] = 30;

cout << *(arr + 0) << endl;
cout << *(arr + 1) << endl;
cout << *(arr + 2) << endl;

delete[] arr;
```

Output:

```plaintext
10
20
30
```

Yahan pointer arithmetic use ho rahi hai.

`arr + 1` ka matlab next integer element ka address hai, na ke sirf ek byte aage.

## **3. Complete Dynamic Array Program**

Ab ek complete program dekhte hain:

```cpp
#include <iostream>
using namespace std;

int main() {

    int n;

    cout << "Enter size: ";
    cin >> n;

    int* arr = new int[n];

    cout << "Enter elements: ";

    for (int i = 0; i < n; i++) {
        cin >> arr[i];
    }

    cout << "Array elements: ";

    for (int i = 0; i < n; i++) {
        cout << arr[i] << " ";
    }

    delete[] arr;

    arr = nullptr;

    return 0;
}
```

### **Dry Run**

Suppose input:

```plaintext
5
10 20 30 40 50
```

Execution:

1. `n = 5` input hota hai.
2. `new int[n]` five integers allocate karta hai.
3. First loop elements input karta hai.
4. Second loop elements print karta hai.
5. `delete[] arr` allocated array release karta hai.
6. `arr = nullptr` pointer ko null state mein set karta hai.

Output:

```plaintext
Enter size: 5
Enter elements: 10 20 30 40 50
Array elements: 10 20 30 40 50
```

## **4. Dynamic Array and Its Size**

Ek important difference samjho:

```cpp
int arr[5];
```

Yahan `arr` actual array hai.

Lekin:

```cpp
int* arr = new int[5];
```

Yahan `arr` pointer variable hai jo allocated array ke first element ko point karta hai.

Isliye:

```cpp
sizeof(arr)
```

dynamic array ka total size return nahi karta. Yeh pointer ka size return karta hai.

Example:

```cpp
int* arr = new int[5];

cout << sizeof(arr);

delete[] arr;
```

64-bit system par commonly output `8` ho sakta hai, lekin pointer size platform-dependent hai.

Agar array ka size track karna ho toh separately store karo:

```cpp
int n = 5;

int* arr = new int[n];

cout << n;

delete[] arr;
```

**Golden Rule:** Dynamic array ke pointer se allocated element count automatically obtain nahi kar sakte.

## **5. Can We Resize a Dynamic Array?**

Ab ek important question:

Agar humne 5 elements ka dynamic array allocate kiya aur baad mein 10 elements ki zaroorat par gayi, toh kya existing array ka size directly change kar sakte hain?

```cpp
int* arr = new int[5];
```

Raw dynamically allocated array ka size directly change nahi hota.

Humein new, larger array allocate karna hota hai aur old array ka data transfer karna hota hai.

Is process ko manually samajhte hain.

## **6. Resizing a Dynamic Array Manually**

Suppose initially:

```cpp
int* arr = new int[3];

arr[0] = 10;
arr[1] = 20;
arr[2] = 30;
```

Ab humein 5 elements ka array chahiye.

### **Step 1: Allocate a New Array**

```cpp
int* newArr = new int[5];
```

Ab new array mein 5 elements ki capacity hai.

### **Step 2: Copy Old Elements**

```cpp
for (int i = 0; i < 3; i++) {
    newArr[i] = arr[i];
}
```

Old array ka data new array mein copy ho gaya.

### **Step 3: Delete Old Array**

```cpp
delete[] arr;
```

Ab old array ki memory release ho gayi.

### **Step 4: Update the Pointer**

```cpp
arr = newArr;
```

Ab `arr` new array ko point kar raha hai.

Complete example:

```cpp
#include <iostream>
using namespace std;

int main() {

    int* arr = new int[3];

    arr[0] = 10;
    arr[1] = 20;
    arr[2] = 30;

    int* newArr = new int[5];

    for (int i = 0; i < 3; i++) {
        newArr[i] = arr[i];
    }

    delete[] arr;

    arr = newArr;

    arr[3] = 40;
    arr[4] = 50;

    for (int i = 0; i < 5; i++) {
        cout << arr[i] << " ";
    }

    delete[] arr;

    return 0;
}
```

Output:

```plaintext
10 20 30 40 50
```

### **Memory Diagram**

Before resizing:

```plaintext
arr
 |
 v
+----+----+----+
| 10 | 20 | 30 |
+----+----+----+
```

New allocation and copying:

```plaintext
arr                         newArr
 |                            |
 v                            v
+----+----+----+          +----+----+----+----+----+
| 10 | 20 | 30 |          | 10 | 20 | 30 |    |    |
+----+----+----+          +----+----+----+----+----+
```

After deleting old array and updating pointer:

```plaintext
arr
 |
 v
+----+----+----+----+----+
| 10 | 20 | 30 | 40 | 50 |
+----+----+----+----+----+
```

Important: `arr = newArr` ke baad `newArr` aur `arr` same allocation ko point karte hain. Is example mein sirf `arr` se cleanup kar rahe hain. Dono pointers se `delete[]` karna double deletion cause karega.

## **7. A Reusable Resize Function**

Ab isi logic ko function mein convert karte hain:

```cpp
#include <iostream>
using namespace std;

int* resizeArray(int* arr, int oldSize, int newSize) {

    int* newArr = new int[newSize];

    int limit = (oldSize < newSize) ? oldSize : newSize;

    for (int i = 0; i < limit; i++) {
        newArr[i] = arr[i];
    }

    delete[] arr;

    return newArr;
}

int main() {

    int size = 3;

    int* arr = new int[size];

    arr[0] = 10;
    arr[1] = 20;
    arr[2] = 30;

    int newSize = 5;

    arr = resizeArray(arr, size, newSize);

    size = newSize;

    arr[3] = 40;
    arr[4] = 50;

    for (int i = 0; i < size; i++) {
        cout << arr[i] << " ";
    }

    delete[] arr;

    return 0;
}
```

Output:

```plaintext
10 20 30 40 50
```

### **Understanding this line**

```cpp
int limit = (oldSize < newSize) ? oldSize : newSize;
```

Yeh ternary operator hai.

Agar old array mein 3 elements hain aur new array mein 5 spaces hain, toh 3 elements copy honge.

Agar old array mein 5 elements hain aur new array mein 3 spaces hain, toh sirf 3 elements copy honge.

Note: Yeh teaching example hai. Real production code mein allocation failure aur exception safety bhi handle karni chahiye.

## **8. Dynamic Array vs&#x20;**`vector`

C++ STL mein `vector` available hai jo dynamically grow aur shrink kar sakta hai.

Example:

```cpp
#include <iostream>
#include <vector>
using namespace std;

int main() {

    vector<int> arr;

    arr.push_back(10);
    arr.push_back(20);
    arr.push_back(30);

    arr.push_back(40);

    for (int i = 0; i < arr.size(); i++) {
        cout << arr[i] << " ";
    }

    return 0;
}
```

Output:

```plaintext
10 20 30 40
```

`vector` internally memory management handle karta hai.

Hum manually `new` aur `delete` likhe baghair elements add kar sakte hain.

**Important distinction:**

- Raw dynamic array: size directly resize nahi hota.
- `vector`: elements add/remove karne ke liye convenient dynamic container hai.
- `vector` ki capacity aur size different concepts hain. Inko Chapter 17 — STL Fundamentals mein detail se study karenge.

## **9. Common Mistakes**

### **Mistake 1: Accessing Outside Array Bounds**

```cpp
int* arr = new int[3];

arr[3] = 100;
```

Valid indexes:

```plaintext
0, 1, 2
```

`arr[3]` out of bounds hai. Isse undefined behaviour ho sakta hai.

### **Mistake 2: Forgetting&#x20;**`delete[]`

```cpp
int* arr = new int[5];

delete arr;
```

Correct:

```cpp
delete[] arr;
```

### **Mistake 3: Losing the Original Address**

```cpp
int* arr = new int[5];

arr = new int[10];
```

Pehle allocation ka address lose ho gaya aur memory leak ho gayi.

### **Mistake 4: Using Array After Deletion**

```cpp
int* arr = new int[5];

delete[] arr;

cout << arr[0];
```

Deleted array ko access karna undefined behaviour hai.

## **10. Practice Questions**

Ab khud attempt karna.

### **Q1. Predict the Output**

```cpp
#include <iostream>
using namespace std;

int main() {

    int* arr = new int[4];

    for (int i = 0; i < 4; i++) {
        arr[i] = (i + 1) * 10;
    }

    arr[2] = arr[0] + arr[1];

    for (int i = 0; i < 4; i++) {
        cout << arr[i] << " ";
    }

    delete[] arr;

    return 0;
}
```

### **Q2. Find the Mistake**

```cpp
int* arr = new int[3];

arr[0] = 10;
arr[1] = 20;
arr[2] = 30;

arr = new int[5];

delete[] arr;
```

Explain karo:

1. Problem kya hai?
2. Old array ka data kahan gaya?
3. Memory leak kaise avoid kar sakte hain?

### **Q3. Conceptual Questions**

1. Kya dynamic array ka size directly change ho sakta hai?
2. `sizeof(arr)` dynamic array ka total size kyun nahi batata?
3. `arr[i]` aur `*(arr+i)` mein kya relationship hai?
4. Resizing ke waqt old array ko delete karna kyun zaroori hai?

### **Q4. Coding Challenge — Dynamic Array Reverse**

User se array ka size aur elements input lo.

- Dynamic array allocate karo.
- Elements input lo.
- Array ko reverse order mein print karo.
- Allocated memory release karo.

### **Q5. Advanced Coding Challenge — Dynamic Array Resizing**

Ek program banao jo:

1. Initially 3 elements ka dynamic array allocate kare.
2. User se 3 values input le.
3. New size input le.
4. New array allocate karke old elements copy kare.
5. New array ke remaining elements input le, agar space available ho.
6. Final array print kare.
7. Memory properly release kare.

## **Part 2 Summary**

Aaj humne cover kiya:

- Dynamic array allocation.
- Dynamic array indexing.
- Pointer arithmetic with arrays.
- `sizeof()` and dynamic arrays.
- Manual array resizing.
- Data copying between arrays.
- Resizing function.
- Dynamic array vs `vector`.
- Common memory mistakes.