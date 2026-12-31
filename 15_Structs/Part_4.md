# **Chapter 15 — Structs**

## **Part 4: Advanced Struct Concepts, Memory Layout, Padding & Alignment**

Ab tak humne structs create karna, functions ke saath use karna, pointers, dynamic struct objects aur nested structs cover kiye hain.

Ab hum samjhenge ke **struct memory mein actually store kaise hota hai**, compiler extra memory kyun add karta hai aur `sizeof()` humein kya batata hai.

## **1.&#x20;**`sizeof()`**&#x20;with Structs**

C++ mein `sizeof()` operator kisi data type ya object ka memory size bytes mein return karta hai.

Example:

```cpp
#include <iostream>
using namespace std;

struct Student {
    int age;
    float marks;
    char grade;
};

int main() {
    Student s1;

    cout << sizeof(int) << endl;
    cout << sizeof(float) << endl;
    cout << sizeof(char) << endl;

    cout << sizeof(s1) << endl;
}
```

Common systems par output:

```plaintext
4
4
1
12
```

Ab interesting baat:

Individual members ka total size:

```plaintext
int   = 4 bytes
float = 4 bytes
char  = 1 byte
--------------
Total = 9 bytes
```

Lekin `sizeof(s1)` ne 12 bytes return kiye!

**9 bytes ki jagah 12 bytes kyun?**

Iska jawab hai: **Padding**.

## **2. What is Padding?**

Padding woh extra bytes hain jo compiler struct ke members ke darmiyan ya end par add kar sakta hai taake memory alignment requirements satisfy ho sakein.

Example:

```cpp
struct Example {
    char a;
    int b;
    char c;
};
```

Common system par memory layout kuch is tarah ho sakta hai:

```plaintext
Byte:  0   1   2   3   4   5   6   7   8   9   10  11
      [a] [P] [P] [P] [ b ][ b ][ b ][ b ][c] [P] [P] [P]
```

Yahan:

- `a` = 1 byte
- Padding = 3 bytes
- `b` = 4 bytes
- `c` = 1 byte
- End padding = 3 bytes

Total:

```plaintext
1 + 3 + 4 + 1 + 3 = 12 bytes
```

**Important:** Yeh common layout hai, C++ standard har platform par exactly 12 bytes guarantee nahi karta. Actual size compiler, platform aur alignment requirements par depend karta hai.

## **3. What is Memory Alignment?**

Memory alignment ka matlab hai ke data ko memory ke aise address par store kiya jaye jo us data type ki alignment requirement satisfy karta ho.

For example, common systems par:

- `char` ki alignment = 1 byte
- `int` ki alignment = 4 bytes
- `double` ki alignment = 8 bytes

Agar `int` ki alignment 4 bytes hai, toh compiler generally usay aise address par place karega jo 4 se divisible ho.

Example:

```plaintext
Address: 0  1  2  3  4  5  6  7

         a  P  P  P  b  b  b  b
```

- `a` address 0 par hai.
- `b` address 4 par hai.
- `b` ka address 4 se divisible hai.

Isliye `b` ki alignment satisfy ho rahi hai.

Padding ka purpose memory access ko platform ke requirements ke mutabiq arrange karna hai.

## **4. Member Order Can Affect Struct Size**

Yeh bohat important concept hai.

Same members ko different order mein arrange karne se padding aur total struct size change ho sakta hai.

### **Example A: Less Efficient Order**

```cpp
struct A {
    char x;
    int y;
    char z;
};
```

Common layout:

```plaintext
x       = 1 byte
padding = 3 bytes
y       = 4 bytes
z       = 1 byte
padding = 3 bytes

Total = 12 bytes
```

### **Example B: Better Member Order**

```cpp
struct B {
    int y;
    char x;
    char z;
};
```

Common layout:

```plaintext
y       = 4 bytes
x       = 1 byte
z       = 1 byte
padding = 2 bytes

Total = 8 bytes
```

**Comparison**

| Struct | Common size |
| ------ | ----------- |
| `A`    | 12 bytes    |
| `B`    | 8 bytes     |

Dono structs mein same members hain, lekin member order different hai.

**Learning:** Struct design karte waqt larger alignment requirements wale members ko pehle rakhna aksar padding reduce kar sakta hai.

Lekin actual result compiler aur platform par depend karega.

## **5.&#x20;**`offsetof()`**&#x20;— Member ka Memory Offset**

C++ mein `<cstddef>` header ka `offsetof()` macro kisi struct member ka starting offset batata hai.

Example:

```cpp
#include <iostream>
#include <cstddef>
using namespace std;

struct Student {
    char grade;
    int age;
    float marks;
};

int main() {
    cout << offsetof(Student, grade) << endl;
    cout << offsetof(Student, age) << endl;
    cout << offsetof(Student, marks) << endl;

    cout << sizeof(Student) << endl;
}
```

Common layout par output:

```plaintext
0
4
8
12
```

Explanation:

- `grade` offset 0 par hai.
- `age` offset 4 par hai.
- `marks` offset 8 par hai.
- Total struct size 12 bytes hai.

Offset ka matlab hai struct ke starting address se member kitne bytes aage start hota hai.

Note: `offsetof()` standard-layout types ke liye use karna chahiye. Humare simple structs is requirement ko satisfy karte hain.

## **6. Structs Containing Arrays**

Struct ke andar array bhi ho sakta hai.

```cpp
struct Student {
    int id;
    int marks[5];
};
```

Common system par:

```plaintext
id        = 4 bytes
marks[5]  = 5 × 4 = 20 bytes

Total = 24 bytes
```

Check:

```cpp
cout << sizeof(Student);
```

Expected common output:

```plaintext
24
```

Yahan array ke elements struct object ke andar hi store hote hain.

Important distinction:

```cpp
struct Student {
    int id;
    int marks[5];
};
```

Ismein array ka storage struct ka part hai.

Lekin:

```cpp
struct Student {
    int id;
    int* marks;
};
```

Ismein sirf pointer ka storage struct ka part hai. Agar pointer dynamically allocated memory ko point kar raha ho, toh woh allocated memory struct ke `sizeof()` mein include nahi hoti.

## **7. Structs Containing Other Structs**

Nested structs mein bhi `sizeof()` ka concept apply hota hai.

```cpp
struct Date {
    int day;
    int month;
    int year;
};

struct Student {
    int id;
    Date dob;
};
```

Common system par:

```plaintext
Date:
int + int + int
4 + 4 + 4 = 12 bytes

Student:
id  = 4 bytes
dob = 12 bytes

Total = 16 bytes
```

Code:

```cpp
cout << sizeof(Date) << endl;
cout << sizeof(Student) << endl;
```

Common output:

```plaintext
12
16
```

Yaad rakho: Nested struct ka complete object parent struct ke andar store hota hai, aur uske apne alignment requirements bhi apply hote hain.

## **8. Struct Size vs Dynamic Memory**

Yeh concept Chapter 14 ke dynamic memory se connect hota hai.

```cpp
struct Student {
    int id;
    int* marks;
};

int main() {
    Student s1;

    s1.marks = new int[5];

    cout << sizeof(s1) << endl;

    delete[] s1.marks;
}
```

Agar pointer 8 bytes ka hai aur `int` 4 bytes ka hai, toh common system par:

```plaintext
id      = 4 bytes
padding = 4 bytes
marks   = 8 bytes

Total   = 16 bytes
```

`sizeof(s1)` sirf struct object ka size batata hai.

Yeh dynamically allocated 5 integers ke 20 bytes ko include nahi karta.

```plaintext
Struct object:
+----------------+
| id             |
| padding        |
| marks pointer  |
+----------------+

Dynamic memory:
+-----+-----+-----+-----+-----+
|  10 |  20 |  30 |  40 |  50 |
+-----+-----+-----+-----+-----+
```

Dono separate memory allocations hain.

## **9. Important: Struct Memory Layout Is Not File Layout**

Ek common misunderstanding:

Agar struct ka size 12 bytes hai, toh kya usay directly file mein write karke har system par same result expect kar sakte hain?

Nahi!

Struct ka memory layout platform, compiler, padding, alignment aur data representation par depend kar sakta hai.

Agar data ko files ya network par reliably transfer karna ho, toh serialization techniques use ki jati hain.

Is concept ko abhi bas yaad rakho; advanced details baad mein relevant hongi.

## **10. Quick Revision**

| Concept         | Meaning                                                  |
| --------------- | -------------------------------------------------------- |
| `sizeof()`      | Object/type ka size bytes mein                           |
| Padding         | Compiler-added extra bytes                               |
| Alignment       | Data ki memory placement requirement                     |
| `offsetof()`    | Struct start se member ka offset                         |
| Member ordering | Padding aur size affect kar sakti hai                    |
| Nested struct   | Ek struct ke andar doosra struct                         |
| Pointer member  | Pointer ka size include hota hai, pointed memory ka nahi |

**Golden Rule:** `sizeof(struct)` hamesha members ke individual sizes ke simple sum ke equal nahi hota.

## **11. Practice Questions**

Pehle khud solve karna. Jahan platform-dependent result ho, wahan apni assumptions bhi mention karna.

**Q1.** Is struct ka members ka total size aur common expected `sizeof()` calculate karo:

```cpp
struct Test {
    char a;
    int b;
    char c;
};
```

**Q2.** Is struct ka common expected size calculate karo:

```cpp
struct Test {
    int a;
    char b;
    char c;
};
```

**Q3.** Kya dono structs ka data same hai? Agar haan, toh unka memory size different kyun ho sakta hai?

```cpp
struct A {
    char x;
    double y;
    int z;
};

struct B {
    double y;
    int z;
    char x;
};
```

**Q4.** Is code mein `sizeof(s1)` kya count karega?

```cpp
struct Student {
    int id;
    int* marks;
};

int main() {
    Student s1;
    s1.marks = new int[10];

    cout << sizeof(s1);

    delete[] s1.marks;
}
```

**Q5.** `sizeof()` aur `offsetof()` mein kya difference hai? Example ke saath explain karo.

**Q6. Coding Challenge:** Ek `Employee` struct banao jismein:

- `int id`
- `char grade`
- `double salary`
- `char department`

Phir:

1. Struct ka size print karo.
2. Har member ka offset print karo.
3. Members ko reorder karke ek second struct banao.
4. Dono sizes compare karo.