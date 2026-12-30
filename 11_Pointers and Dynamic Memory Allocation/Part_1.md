# **Chapter 11 — Pointers & Dynamic Memory**

Hum is chapter ko exactly **7 parts** mein complete karenge:

| Part | Topics                                                |
| ---- | ----------------------------------------------------- |
| 1    | Memory Basics, Addresses & Pointer Fundamentals       |
| 2    | Pointer Declaration, Initialization & Dereferencing   |
| 3    | Pointers with Arrays & Pointer Arithmetic             |
| 4    | Pointers with Functions, Pass by Address              |
| 5    | Dynamic Memory: `new` and `delete`                    |
| 6    | Double Pointers, Pointer Pitfalls & Advanced Concepts |
| 7    | Final Revision & Master Assessment                    |

Aaj Part 1 start karte hain.

# **Part 1 — Memory Basics, Addresses & Pointer Fundamentals**

## **1. Computer memory actually kaise work karti hai?**

Jab tum C++ mein variable declare karte ho:

```cpp
int age = 20;
```

To computer memory mein us variable ke liye space reserve hoti hai.

Assume karo:

- `int` ka size 4 bytes hai.
- Variable `age` memory address `1000` par store hua.

Conceptually:

**Memory representation**

Variable

**age**

Variable name

Value 

# **20**

Stored value

**Starting address**

# **1000**

Illustrative address only, actual address execution ke waqt different hoga.

Memory ko simple terms mein numbered locations ki tarah imagine karo.

Har memory location ka apna address hota hai.

## **2. Address of a Variable —&#x20;**`&`**&#x20;Operator**

C++ mein kisi variable ka memory address obtain karne ke liye `&` operator use hota hai.

Example:

```cpp
#include <iostream>
using namespace std;

int main()
{
    int age = 20;

    cout << age << endl;
    cout << &age << endl;

    return 0;
}
```

Possible output:

```plaintext
20
0x61ff08
```

Tumhare computer par address different ho sakta hai.

Samjho:

```cpp
age
```

Variable ki value deta hai.

```cpp
&age
```

Variable ka memory address deta hai.

**Important:** `&` ka meaning context par depend karta hai. Yahan ye address-of operator hai. Function parameters mein ye reference declaration bhi ho sakta hai.

## **3. Pointer kya hota hai?**

Core concept

Pointer ek special variable hota hai jo doosre variable ka memory address store karta hai.

Normal variable:

```cpp
int age = 20;
```

Pointer variable:

```cpp
int* ptr = &age;
```

Yahan:

- `age` mein value `20` hai.
- `&age` mein `age` ka address hai.
- `ptr` us address ko store karta hai.

**Pointer relationship**

**Pointer:&#x20;**`ptr`

# **1000**

Address stored inside pointer

Points to address 1000

**Variable:&#x20;**`age`

# **20**

Illustrative address: 1000

Code:

```cpp
#include <iostream>
using namespace std;

int main()
{
    int age = 20;

    int* ptr = &age;

    cout << age << endl;
    cout << &age << endl;
    cout << ptr << endl;

    return 0;
}
```

Possible output:

```plaintext
20
0x61ff08
0x61ff08
```

Notice:

`&age` aur `ptr` same address show kar rahe hain.

Kyun ke pointer ne `age` ka address store kiya hua hai.

## **4. Pointer Declaration ko deeply samjho**

Syntax:

```cpp
int* ptr;
```

Isko break karte hain:

| Part  | Meaning                                      |
| ----- | -------------------------------------------- |
| `int` | Pointer kis type ke variable ko point karega |
| `*`   | Pointer declaration                          |
| `ptr` | Pointer ka naam                              |

Examples:

```cpp
int* p1;
float* p2;
char* p3;
double* p4;
```

Har pointer ka type uske pointed-to data type ke saath compatible hona chahiye.

Example:

```cpp
int age = 20;

int* ptr = &age;     // Correct
```

Lekin:

```cpp
int age = 20;

float* ptr = &age;   // Incorrect
```

Kyun?

Kyun ke `age` integer hai aur pointer `float` object ko point karne ke liye declared hai.

**Ek aur important baat:**

```cpp
int* p;
int *p;
int * p;
```

Teeno declarations equivalent hain.

Lekin:

```cpp
int* p1, p2;
```

Ismein sirf `p1` pointer hai, `p2` normal integer variable hai.

Agar dono pointers chahiye:

```cpp
int *p1, *p2;
```

## **5. Dereferencing — Pointer ke through value access karna**

Ab ek bohat important concept.

Humne dekha:

```cpp
int age = 20;
int* ptr = &age;
```

Ab agar humein pointer ke through `age` ki actual value access karni ho to `*` operator use karenge.

Isay **dereferencing** kehte hain.

```cpp
cout << *ptr;
```

Output:

```plaintext
20
```

Yahan:

- `ptr` → address
- `*ptr` → us address par stored value

Example:

```cpp
#include <iostream>
using namespace std;

int main()
{
    int age = 20;

    int* ptr = &age;

    cout << "Value: " << age << endl;
    cout << "Address: " << &age << endl;
    cout << "Pointer: " << ptr << endl;
    cout << "Dereferenced: " << *ptr << endl;

    return 0;
}
```

Possible output:

```plaintext
Value: 20
Address: 0x61ff08
Pointer: 0x61ff08
Dereferenced: 20
```

### `*`**&#x20;operator ke two different uses**

Ye confusion beginners ko bohat hoti hai.

```cpp
int* ptr;
```

Yahan `*` pointer declaration ka part hai.

```cpp
cout << *ptr;
```

Yahan `*` dereferencing operator hai.

Meaning context se determine hota hai.

## **6. Pointer ke through original variable modify karna**

Ye pointers ka bohat powerful feature hai.

```cpp
#include <iostream>
using namespace std;

int main()
{
    int num = 10;

    int* ptr = &num;

    *ptr = 50;

    cout << num;

    return 0;
}
```

Output:

```plaintext
50
```

**Question:** Humne `num = 50` nahi likha. Phir `num` ki value 50 kaise ho gayi?

Samjho:

1. `ptr` mein `num` ka address hai.
2. `*ptr` us address par stored original value access karta hai.
3. `*ptr = 50` usi memory location par 50 write karta hai.
4. Isliye `num` ki value bhi 50 ho jati hai.

**Before modification**

`num`

# **10**

**After&#x20;**`*ptr = 50`

`num`

# **50**

Pointer ne original variable ki memory modify ki.

# **7. Null Pointer —&#x20;**`nullptr`

Suppose tum pointer declare karte ho:

```cpp
int* ptr;
```

Is pointer mein initially garbage/indeterminate value ho sakti hai.

Aise pointer ko bina initialize kiye dereference karna dangerous hai.

Better:

```cpp
int* ptr = nullptr;
```

`nullptr` ka matlab:

**Pointer currently kisi valid object ko point nahi kar raha.**

Example:

```cpp
int* ptr = nullptr;

if(ptr == nullptr)
{
    cout << "Pointer is empty";
}
```

Output:

```plaintext
Pointer is empty
```

Important:

```cpp
int* ptr = nullptr;

cout << *ptr;  // Invalid: do not do this
```

Null pointer dereference undefined behavior hai. Isliye dereference se pehle valid object ka address ensure karo.

# **8. Complete Dry Run**

Ab ek code dekhte hain jisme almost saare concepts combine hain.

```cpp
#include <iostream>
using namespace std;

int main()
{
    int x = 10;

    int* ptr = &x;

    cout << x << endl;

    cout << ptr << endl;

    cout << *ptr << endl;

    *ptr = 25;

    cout << x << endl;

    cout << *ptr << endl;

    return 0;
}
```

Dry run:

| Statement       | `x` | `ptr`        | `*ptr` |
| --------------- | --- | ------------ | ------ |
| `int x = 10`    | 10  | —            | —      |
| `int* ptr = &x` | 10  | Address of x | 10     |
| `cout << x`     | 10  | Address of x | 10     |
| `*ptr = 25`     | 25  | Address of x | 25     |

Output:

```plaintext
10
(address of x)
10
25
25
```

# **9. Part 1 Practice Questions**

Ab tumhari turn. Pehle khud solve karna.

### **Q1 — Basic Concept**

Pointer kya hota hai? Normal variable aur pointer mein difference explain karo.

### **Q2 — Output Prediction**

```cpp
int x = 15;

int* ptr = &x;

cout << x << endl;
cout << *ptr << endl;
```

Output kya hoga?

### **Q3 — Output Prediction**

```cpp
int x = 10;

int* ptr = &x;

*ptr = 100;

cout << x;
```

### **Q4 — Find the Error**

```cpp
int x = 20;

float* ptr = &x;

cout << *ptr;
```

Error identify karo.

### **Q5 — Dry Run**

```cpp
int a = 5;

int* p = &a;

*p = *p + 10;

cout << a << endl;

a = 30;

cout << *p;
```

Dono outputs calculate karo.

### **Q6 — Coding**

Ek integer variable banao aur pointer ke through uski value modify karo.

Example:

```plaintext
Original value: 10
Modified value: 100
```

### **Q7 — Conceptual**

`ptr` aur `*ptr` mein fundamental difference kya hai?

### **Q8 — Tricky**

```cpp
int x = 10;
int y = 20;

int* ptr = &x;

ptr = &y;

cout << *ptr;
```

Output kya hoga aur kyun?

Part 1 Complete

**Aaj ke core concepts:**

- Memory address
- Address-of operator `&`
- Pointer declaration
- Dereferencing `*`
- Pointer se original variable modify karna
- Null pointer `nullptr`