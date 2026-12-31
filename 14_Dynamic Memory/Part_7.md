# **Chapter 14 — Dynamic Memory**

## **Part 7: Final Revision & Master Assessment**

Yeh Chapter 14 ka final part hai. Ismein hum poore chapter ke concepts revise karenge aur phir assessment solve karenge.

Is assessment ka purpose sirf syntax check karna nahi, balkay yeh dekhna hai ke tum dynamic memory ko independently manage kar sakte ho ya nahi.

## **Part 1 — Complete Chapter Revision**

### **1. Dynamic Memory Allocation**

Dynamic memory runtime par allocate hoti hai.

```cpp
int* ptr = new int(100);

cout << *ptr;

delete ptr;
ptr = nullptr;
```

Important points:

- `new` memory allocate karta hai.
- `delete` single object ki memory release karta hai.
- `nullptr` pointer ko empty state mein rakhta hai.
- `delete` ke baad pointer automatically `nullptr` nahi banta.

### **2. Dynamic Arrays**

```cpp
int size = 5;

int* arr = new int[size];

for (int i = 0; i < size; i++)
{
    arr[i] = i + 1;
}

delete[] arr;
arr = nullptr;
```

Important:

- `new int[size]` dynamic array allocate karta hai.
- `delete[]` array release karta hai.
- `sizeof(arr)` pointer ka size deta hai, array ka total size nahi.
- Array ka size separately track karna hota hai.

### **3. Dynamic Array Resizing**

Raw dynamic array directly resize nahi hota.

Manual resizing ka process:

1. New larger array allocate karo.
2. Old elements copy karo.
3. Old array delete karo.
4. Original pointer ko new array se update karo.

```cpp
int* oldArr = new int[3]{10, 20, 30};

int* newArr = new int[5];

for (int i = 0; i < 3; i++)
{
    newArr[i] = oldArr[i];
}

delete[] oldArr;

oldArr = newArr;
newArr = nullptr;
```

Real projects mein generally `vector` prefer kiya jata hai.

### **4. Memory Leaks**

Memory leak tab hota hai jab allocated memory ki ownership/access lose ho jaye aur memory release na ho.

```cpp
int* ptr = new int(50);

ptr = new int(100); // First allocation ka address lost!
```

Pehli allocation leak ho gayi.

### **5. Dangling Pointer**

Jab pointer kisi aise memory location ko point kare jo ab valid object ki lifetime mein nahi hai, toh woh dangling pointer hota hai.

```cpp
int* ptr = new int(50);

delete ptr;

// ptr is now dangling
ptr = nullptr;
```

### **6. Ownership**

Ownership ka matlab hai resource ki lifetime aur cleanup ki responsibility kis ke paas hai.

- Owner resource cleanup ka responsible hota hai.
- Non-owning pointer sirf resource access karta hai.
- Raw pointer automatically ownership transfer nahi karta.
- `unique_ptr` exclusive ownership deta hai.
- `shared_ptr` shared ownership deta hai.

### **7. Dynamic 2D Arrays**

Pointer-to-pointer approach:

```cpp
int** arr = new int*[3];

for (int i = 0; i < 3; i++)
{
    arr[i] = new int[4];
}
```

Cleanup:

```cpp
for (int i = 0; i < 3; i++)
{
    delete[] arr[i];
}

delete[] arr;
```

Remember: `int**` approach mein individual rows separately allocated ho sakti hain.

### **8. Smart Pointers**

```cpp
#include <memory>

unique_ptr<int> ptr = make_unique<int>(100);
```

- `unique_ptr`: exclusive ownership.
- `shared_ptr`: shared ownership.
- `weak_ptr`: non-owning observation.
- RAII: object lifetime ke through resource management.

## **Part 2 — Master Assessment**

Total: **45 Questions**

Assessment ko 5 sections mein divide kiya gaya hai:

| Section | Questions | Focus                         |
| ------- | --------- | ----------------------------- |
| A       | 1–10      | Basic Concepts                |
| B       | 11–20     | Output Prediction             |
| C       | 21–30     | Find the Bug                  |
| D       | 31–40     | Coding Problems               |
| E       | 41–45     | Advanced & Interview Concepts |

Pehle questions khud solve karna. Main answers abhi provide nahi karunga.

## **Section A — Basic Concepts (Q1–Q10)**

**Q1.** Dynamic memory allocation kya hoti hai? Static aur dynamic allocation mein difference explain karo.

**Q2.** `new` aur `delete` ka purpose kya hai?

**Q3.** In dono mein difference explain karo:

```cpp
int* ptr = new int;
int* arr = new int[5];
```

**Q4.** `delete` aur `delete[]` mein kya difference hai?

**Q5.** `nullptr` kya hota hai? `NULL` aur `nullptr` mein basic difference kya hai?

**Q6.** Kya pointer ka size aur dynamically allocated array ka size same hota hai? Explain.

**Q7.** Memory leak kya hota hai? Ek example do.

**Q8.** Dangling pointer kya hota hai? Yeh kab create ho sakta hai?

**Q9.** Kya do raw pointers same dynamically allocated object ko point kar sakte hain? Agar haan, toh kya risk hai?

**Q10.** Raw pointer aur smart pointer mein fundamental difference kya hai?

## **Section B — Output Prediction (Q11–Q20)**

**Q11.**

```cpp
int* ptr = new int(25);

cout << *ptr << endl;

*ptr = 50;

cout << *ptr << endl;

delete ptr;
```

Output?

**Q12.**

```cpp
int* arr = new int[4];

for (int i = 0; i < 4; i++)
{
    arr[i] = (i + 1) * 10;
}

cout << arr[0] << endl;
cout << arr[2] << endl;
cout << arr[3] << endl;

delete[] arr;
```

Output?

**Q13.**

```cpp
int* ptr = new int(10);

int* ptr2 = ptr;

*ptr2 = 99;

cout << *ptr << endl;

delete ptr;
```

Output?

**Q14.**

```cpp
int* arr = new int[3]{2, 4, 6};

int sum = 0;

for (int i = 0; i < 3; i++)
{
    sum += arr[i];
}

cout << sum;

delete[] arr;
```

Output?

**Q15.**

```cpp
int* ptr = new int(100);

delete ptr;

ptr = nullptr;

if (ptr == nullptr)
{
    cout << "Empty";
}
else
{
    cout << *ptr;
}
```

Output?

**Q16.**

```cpp
int rows = 2;
int cols = 2;

int** arr = new int*[rows];

for (int i = 0; i < rows; i++)
{
    arr[i] = new int[cols];
}

arr[0][0] = 10;
arr[0][1] = 20;
arr[1][0] = 30;
arr[1][1] = 40;

cout << arr[0][1] + arr[1][0];

for (int i = 0; i < rows; i++)
    delete[] arr[i];

delete[] arr;
```

Output?

**Q17.**

```cpp
int* ptr = new int(10);

int* temp = ptr;

delete ptr;

ptr = nullptr;

cout << (ptr == nullptr) << endl;
```

Output?

**Q18.**

```cpp
unique_ptr<int> p1 = make_unique<int>(100);

unique_ptr<int> p2 = move(p1);

cout << *p2 << endl;

cout << (p1 == nullptr);
```

Output?

**Q19.**

```cpp
shared_ptr<int> p1 = make_shared<int>(50);

shared_ptr<int> p2 = p1;

shared_ptr<int> p3 = p2;

cout << p1.use_count();
```

Output?

**Q20.**

```cpp
shared_ptr<int> p1 = make_shared<int>(70);

weak_ptr<int> p2 = p1;

cout << p1.use_count();
```

Output?

## **Section C — Find the Bug (Q21–Q30)**

Har question mein issue identify karo aur correct approach explain karo.

**Q21.**

```cpp
int* ptr = new int(10);
```

Program mein memory release nahi ki ja rahi. Ismein kya issue hai?

**Q22.**

```cpp
int* arr = new int[5];

delete arr;
```

**Q23.**

```cpp
int* ptr = new int(10);

ptr = new int(20);

delete ptr;
```

**Q24.**

```cpp
int* ptr = new int(50);

delete ptr;

cout << *ptr;
```

**Q25.**

```cpp
int** arr = new int*[3];

arr[0][0] = 10;
```

**Q26.**

```cpp
int** arr = new int*[2];

arr[0] = new int[3];
arr[1] = new int[3];

delete[] arr[0];

delete[] arr[0];

delete[] arr;
```

**Q27.**

```cpp
int* createArray()
{
    int arr[5] = {1, 2, 3, 4, 5};

    return arr;
}
```

**Q28.**

```cpp
int* ptr = new int[5];

delete[] ptr;

delete[] ptr;
```

**Q29.**

```cpp
unique_ptr<int> p1 = make_unique<int>(10);

unique_ptr<int> p2 = p1;
```

**Q30.**

```cpp
int** arr = new int*[3];

for (int i = 0; i < 3; i++)
{
    arr[i] = new int[4];
}

delete[] arr;
```

## **Section D — Coding Problems (Q31–Q40)**

In questions ko C++ mein independently implement karna hai.

**Q31. Dynamic Integer**

User se ek integer input lo, uske liye dynamically memory allocate karo, value store aur display karo. End par memory release karo.

**Q32. Dynamic Array Input/Output**

User se array ka size input lo. Dynamic array allocate karo, elements input lo aur reverse order mein display karo.

**Q33. Sum and Average**

Dynamic array mein `n` integers input lo. Sum aur average calculate karo.

**Q34. Maximum and Minimum**

Dynamic array mein maximum aur minimum element find karo.

**Q35. Manual Resizing**

Ek dynamic array of size 3 create karo. Uske elements ko new array of size 5 mein copy karo. New array ke last 2 elements input lo. Proper cleanup karo.

**Q36. Dynamic 2D Matrix**

User se rows aur columns input lo. Dynamic 2D array create karo aur matrix input/output implement karo.

**Q37. Row and Column Sum**

Dynamic 2D matrix mein har row aur har column ka sum calculate karo.

**Q38. Matrix Transpose**

Dynamic 2D matrix ka transpose create karo. Original aur transposed matrices display karo. Dono ki memory release karo.

**Q39. Unique Pointer Array**

`unique_ptr<int[]>` use karke dynamic array create karo. Elements input lo aur unka sum calculate karo.

**Q40. Smart Pointer Ownership**

`unique_ptr<int>` create karo, uski ownership doosre `unique_ptr` ko transfer karo using `move()`. Dono pointers ki states aur value display karo.

## **Section E — Advanced & Interview Concepts (Q41–Q45)**

**Q41.** Stack aur Heap mein difference explain karo. Kya `new` se allocate hone wali memory automatically function return par release hoti hai?

**Q42.** Agar do raw pointers same dynamically allocated memory ko point karte hain aur dono `delete` karne ki koshish karte hain, toh kya problem ho sakti hai?

**Q43.** `int**` se allocated 2D array aur single contiguous block se allocated 2D array mein difference explain karo.

**Q44.** `unique_ptr`, `shared_ptr` aur `weak_ptr` ko practical situations ke saath compare karo.

**Q45.** RAII kya hai? Explain karo ke modern C++ mein RAII manual memory management se safer kyun hai.

## **Assessment Submission Strategy**

45 questions ek saath solve karne ki zaroorat nahi. Hum 5 batches mein check karenge:

- Batch 1: Q1–Q10
- Batch 2: Q11–Q20
- Batch 3: Q21–Q30
- Batch 4: Q31–Q40
- Batch 5: Q41–Q45