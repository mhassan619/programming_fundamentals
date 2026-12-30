# **Chapter 11 — Pointers & Dynamic Memory Management (C++)**

## **Part 7: Final Revision & Master Assessment**

Bhai, aaj Chapter 11 ka final part hai. Ismein hum pointers ke tamam concepts revise karenge aur phir ek proper assessment hoga.

Is assessment ka purpose sirf syntax yaad karna nahi, balkay ye check karna hai ke tum pointers ka behavior samajh kar unfamiliar problems solve kar sakte ho.

Aaj ke sections:

1. Pointer Fundamentals Revision
2. Pointer Types & Dereferencing
3. Arrays and Pointer Arithmetic
4. Pointers with Functions
5. Dynamic Memory Management
6. Advanced Pointer Concepts
7. Master Assessment

# **Section 1 — Pointer Fundamentals Revision**

### **1. Address-of Operator (**`&`**)**

Kisi variable ka memory address obtain karne ke liye `&` use hota hai.

```cpp
int num = 10;

cout << &num;
```

`&num` variable `num` ka address provide karta hai.

### **2. Pointer Declaration**

```cpp
int num = 10;

int* ptr = &num;
```

- `int*` means pointer to integer.
- `ptr` address store karta hai.
- `&num` num ka address hai.

### **3. Dereferencing (**`*`**)**

```cpp
cout << *ptr;
```

Output:

```plaintext
10
```

`*ptr` ka matlab pointer ke stored address par jo integer object hai, uski value access karna.

### **4. Modifying Through Pointer**

```cpp
*ptr = 100;
```

Ab original variable:

```cpp
cout << num;
```

Output:

```plaintext
100
```

# **Section 2 — Pointer Types & Dereferencing**

## **1. Null Pointer**

```cpp
int* ptr = nullptr;
```

Pointer abhi kisi object ko point nahi karta.

Null pointer ko dereference karna invalid hai.

## **2. Pointer to Pointer**

```cpp
int num = 10;

int* ptr = &num;

int** pptr = &ptr;
```

| Expression | Meaning                |
| ---------- | ---------------------- |
| `num`      | Integer value          |
| `&num`     | Integer ka address     |
| `ptr`      | Integer ka address     |
| `*ptr`     | Integer value          |
| `pptr`     | Pointer ka address     |
| `*pptr`    | Original pointer       |
| `**pptr`   | Original integer value |

## **3. Const Pointers**

| Declaration          | Value modify? | Pointer reassign? |
| -------------------- | ------------- | ----------------- |
| `const int* p`       | No, through p | Yes               |
| `int* const p`       | Yes           | No                |
| `const int* const p` | No            | No                |

Examples:

```cpp
int num = 10;
int other = 20;

const int* p1 = &num;
p1 = &other;     // Allowed
// *p1 = 50;     // Not allowed
```

```cpp
int* const p2 = &num;
*p2 = 50;        // Allowed
// p2 = &other;  // Not allowed
```

# **Section 3 — Arrays and Pointer Arithmetic**

## **1. Array and Pointer Relationship**

```cpp
int arr[4] = {10, 20, 30, 40};

int* ptr = arr;
```

`arr` most expressions mein first element ke pointer mein convert hota hai.

## **2. Array Indexing and Pointer Notation**

Golden rule:

\\[ arr[i] = \*(arr+i) \\]

Examples:

```cpp
arr[0] == *(arr + 0)
arr[1] == *(arr + 1)
arr[2] == *(arr + 2)
```

## **3. Pointer Arithmetic**

```cpp
ptr++;
ptr--;
ptr + 2;
ptr - 2;
```

Pointer apne data type ke size ke according move karta hai.

Agar `int` 4 bytes ka hai, toh `int*` ka `ptr++` next integer element par move karega.

## **4. Pointer Subtraction**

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

Difference elements ki count mein hota hai.

## **5. One-Past-the-End**

```cpp
int arr[3] = {10, 20, 30};

int* end = arr + 3;
```

`end` ko create aur compare karna allowed hai, lekin dereference karna invalid hai.

# **Section 4 — Pointers with Functions**

## **1. Pass by Value**

```cpp
void change(int x) {
    x = 100;
}
```

Original variable modify nahi hota.

## **2. Pass by Reference**

```cpp
void change(int& x) {
    x = 100;
}
```

Original variable modify hota hai.

## **3. Pass by Address**

```cpp
void change(int* ptr) {
    *ptr = 100;
}
```

Function call:

```cpp
int num = 10;

change(&num);
```

Original variable modify hota hai.

## **4. Array with Pointer Parameter**

```cpp
void display(int* ptr, int size) {

    for (int i = 0; i < size; i++) {
        cout << *(ptr + i) << " ";
    }
}
```

Array ka size separately pass karna zaroori hai, kyun ke function parameter mein array pointer mein adjust ho jata hai.

# **Section 5 — Dynamic Memory Management**

## **1. Single Integer Allocation**

```cpp
int* ptr = new int(50);
```

Memory release:

```cpp
delete ptr;
ptr = nullptr;
```

## **2. Dynamic Array Allocation**

```cpp
int* arr = new int[5];
```

Memory release:

```cpp
delete[] arr;
arr = nullptr;
```

## **3. Initialization**

```cpp
int* arr = new int[5]{10, 20, 30, 40, 50};
```

## **4. Memory Leak**

```cpp
int* ptr = new int(50);

ptr = nullptr;
```

Yahan allocated memory release nahi hui aur uska address lose ho gaya.

Correct:

```cpp
int* ptr = new int(50);

delete ptr;
ptr = nullptr;
```

## **5. Dangling Pointer**

```cpp
int* ptr = new int(50);

delete ptr;
```

`delete` ke baad pointer ko dereference nahi karna.

## **6. Important Matching Rule**

| Allocation   | Correct Deallocation |
| ------------ | -------------------- |
| `new int`    | `delete ptr`         |
| `new int[5]` | `delete[] ptr`       |

# **Section 6 — Advanced Pointer Concepts**

## **1. Void Pointer**

```cpp
int num = 10;

void* ptr = &num;
```

Direct dereference allowed nahi. Correct type mein cast karna hota hai:

```cpp
cout << *static_cast<int*>(ptr);
```

## **2. Wild Pointer**

```cpp
int* ptr;
```

Uninitialized pointer. Isko initialize kiye baghair use nahi karna.

## **3. Pointer Aliasing**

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

Dono pointers same object ko point karte hain.

## **4. Pointer Reassignment**

```cpp
int a = 10;
int b = 20;

int* ptr = &a;

ptr = &b;
```

Ab `ptr` variable `b` ko point karta hai. `a` ki value change nahi hoti.

# **Section 7 — Master Assessment**

Ab actual test start hota hai.

**Instructions:**

- Pehle output prediction questions solve karo.
- Har answer ka dry run zaroor likho.
- Debugging questions mein sirf error identify nahi karna, corrected code bhi likhna.
- Coding questions mein proper functions aur meaningful variable names use karna.
- Jab tak possible ho, khud attempt karna.

## **Part A — Conceptual Questions**

**Q1.** Pointer kya hota hai? Normal variable aur pointer variable mein difference explain karo.

**Q2.** In expressions ka difference explain karo:

```cpp
ptr
*ptr
&ptr
```

**Q3.** Kya pointer ka data type us variable ke data type se match karna zaroori hai jiska address store ho raha hai? Explain with example.

**Q4.** `nullptr` aur uninitialized pointer mein difference kya hai?

**Q5.** `int* ptr` aur `int** ptr` mein kya difference hai?

**Q6.** Pointer arithmetic mein `ptr++` ka matlab address mein exactly 1 byte add karna kyun nahi hota?

**Q7.** `arr[i]` aur `*(arr+i)` equivalent kyun hain?

**Q8.** `sizeof(arr)` aur `sizeof(ptr)` mein difference explain karo.

**Q9.** Pass by reference aur pass by address mein difference kya hai?

**Q10.** Memory leak, dangling pointer aur wild pointer mein difference explain karo.

**Q11.** `new` aur `new[]` mein kya difference hai?

**Q12.** `delete` aur `delete[]` ko interchangeably kyun use nahi kar sakte?

**Q13.** `const int* ptr` aur `int* const ptr` mein difference kya hai?

**Q14.** Function mein `int arr[]` aur `int* arr` parameters ke behavior mein kya relationship hai?

**Q15.** Kya `void*` ko directly dereference kar sakte hain? Reason explain karo.

## **Part B — Output Prediction**

### **Q16**

```cpp
int num = 10;

int* ptr = &num;

*ptr = 30;

cout << num;
```

### **Q17**

```cpp
int a = 10;
int b = 20;

int* ptr = &a;

ptr = &b;

cout << a << " " << b;
```

### **Q18**

```cpp
int arr[5] = {2, 4, 6, 8, 10};

int* ptr = arr;

cout << *ptr << endl;
cout << *(ptr + 2) << endl;

ptr++;

cout << *ptr;
```

### **Q19**

```cpp
int num = 5;

int* ptr = &num;

int** pptr = &ptr;

**pptr = 50;

cout << num;
```

### **Q20**

```cpp
int a = 10;
int b = 20;

int* p1 = &a;
int* p2 = &b;

*p1 = *p2;

cout << a << " " << b;
```

### **Q21**

```cpp
int arr[4] = {5, 10, 15, 20};

int* ptr = &arr[1];

cout << *ptr << endl;

ptr += 2;

cout << *ptr;
```

### **Q22**

```cpp
int num = 10;

int* ptr = &num;

void* vp = ptr;

cout << *static_cast<int*>(vp);
```

### **Q23**

```cpp
void update(int* ptr) {

    int x = 100;

    ptr = &x;
}

int main() {

    int num = 10;

    int* p = &num;

    update(p);

    cout << *p;
}
```

### **Q24**

```cpp
int arr[5] = {1, 2, 3, 4, 5};

int* ptr = arr;

cout << ptr[3];
```

### **Q25**

```cpp
int arr[5] = {10, 20, 30, 40, 50};

int* p1 = &arr[0];
int* p2 = &arr[4];

cout << p2 - p1;
```

## **Part C — Find and Fix the Errors**

### **Q26**

```cpp
int num = 10;

int* ptr;

*ptr = num;

cout << *ptr;
```

Problem identify karo aur correct code likho.

### **Q27**

```cpp
int* ptr = new int(50);

delete[] ptr;
```

Is code mein kya issue hai?

### **Q28**

```cpp
int* arr = new int[5];

for (int i = 0; i <= 5; i++) {
    arr[i] = i * 10;
}

delete[] arr;
```

Problem identify karo.

### **Q29**

```cpp
int* ptr = new int(100);

ptr = nullptr;
```

Memory-related issue identify karo aur fix karo.

### **Q30**

```cpp
void change(int* ptr) {
    ptr = new int(100);
}

int main() {
    int num = 10;

    int* p = &num;

    change(p);

    cout << num;
}
```

Is program mein kya problem hai? Pointer parameter aur memory management dono explain karo.

## **Part D — Coding Challenges**

### **Q31. Swap Using Pointers**

Function banao:

```cpp
void swapNumbers(int* a, int* b);
```

Do integers ko swap karo.

**Condition:** Reference parameters use nahi karne.

### **Q32. Array Sum Using Pointers**

Function banao jo pointer aur size receive kare aur array ka sum return kare.

**Condition:** `arr[i]` use nahi karna.

### **Q33. Find Maximum Using Pointers**

Array ka maximum element pointer traversal se find karo.

**Condition:** Array indexing use nahi karni.

### **Q34. Dynamic Array**

User se size input lo aur:

1. Dynamic array allocate karo.
2. Elements input lo.
3. Elements print karo.
4. Maximum aur minimum find karo.
5. Memory properly release karo.

### **Q35. Dynamic Array Reverse**

Runtime par dynamic array allocate karo aur pointer-based approach se uske elements reverse karo.

Example:

```plaintext
Original:
10 20 30 40 50

Reversed:
50 40 30 20 10
```

### **Q36. Double Pointer Challenge**

Ek function banao jo `int**` receive kare aur original pointer ko kisi doosre existing integer variable par point karwa de.

Example:

```plaintext
Before:
num1 = 10
num2 = 50
pointer → num1

After:
pointer → num2
```

### **Q37. Dynamic Memory with Function**

Ek function banao jo dynamic integer array allocate kare aur uska address return kare. `main()` mein elements initialize aur print karo, phir memory release karo.

**Hint:** Function return type `int*` hogi. Function ke local ordinary array ka address return mat karna.

## **Part E — Advanced Thinking Questions**

Ye questions tumhari conceptual understanding test karenge.

**Q38.** Agar do pointers same variable ko point karte hain aur ek pointer se value modify hoti hai, toh doosre pointer se kya value access hogi? Explain.

**Q39.** Agar pointer ko `nullptr` assign kar diya jaye, toh kya original dynamically allocated memory automatically release ho jati hai?

**Q40.** Kya hum pointer ko array ke last element se one-past-the-end position tak move kar sakte hain? Kya us position ko dereference kar sakte hain?

**Q41.** Agar function ko pointer ki copy milti hai, toh function original variable ko modify kaise kar sakta hai?

**Q42.** Agar `int* ptr` ko `double*` mein cast kar dein, kya iska matlab hai ke pointer ab safely double object ko point kar raha hai? Explain.

**Q43.** Agar pointer ko delete karne ke baad `nullptr` set na kiya jaye, toh kya pointer automatically null ban jata hai?

**Q44.** Dynamic array ke liye `sizeof(arr)` se elements ki total count kyun nahi milti jab `arr` function parameter ho?

**Q45.** Kya `const int* ptr` ka matlab hai ke original integer variable duniya mein kahin se bhi modify nahi ho sakta? Explain.