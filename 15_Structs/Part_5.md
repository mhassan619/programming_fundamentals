# **Chapter 15 — Structs**

## **Part 5: Structs vs Classes, Constructors & Advanced Initialization**

Ab tak humne structs ko data organize karne, functions, pointers, dynamic memory, nested structures aur memory layout ke saath use karna seekha.

Is part mein hum ek important concept samjhenge: **C++ mein&#x20;**`struct`**&#x20;aur&#x20;**`class`**&#x20;ka relationship kya hai?**

Yeh topic Chapter 16 (OOP Fundamentals) ke liye bhi foundation banega.

## **1. Struct vs Class in C++**

C++ mein `struct` aur `class` dono user-defined data types hain.

Dono ke andar hum ye cheezein rakh sakte hain:

- Variables
- Functions
- Constructors
- Destructors
- Pointers
- Nested types
- Access specifiers

Example:

```cpp
struct Student {
    int age;

    void display() {
        cout << age;
    }
};
```

Bilkul isi tarah class:

```cpp
class Student {
public:
    int age;

    void display() {
        cout << age;
    }
};
```

Dono ka behavior almost same hai.

Lekin in dono mein **ek important default difference** hota hai.

## **2. Default Access Specifier**

`struct` ke members by default `public` hote hain.

`class` ke members by default `private` hote hain.

Example:

```cpp
#include <iostream>
using namespace std;

struct Student {
    int age;
};

class Teacher {
    int age;
};

int main() {
    Student s;
    s.age = 20;

    Teacher t;
    // t.age = 30;  // Error

    cout << s.age;
}
```

**Why error?**

`Student` mein `age` automatically public hai.

Lekin `Teacher` mein `age` automatically private hai, isliye `main()` se directly access nahi kar sakte.

Access specifiers:

```cpp
public:
    // Accessible from outside

private:
    // Accessible only within the class/struct
    // and its friends

protected:
    // Accessible within the class/struct,
    // its friends and derived classes
```

Abhi ke liye `public` aur `private` par focus rakho. `protected` ko OOP chapter mein detail se cover karenge.

## **3. Explicit Access Specifiers**

Hum `struct` ke andar bhi private members bana sakte hain.

Aur `class` ke andar bhi public members bana sakte hain.

Example:

```cpp
struct Student {
private:
    int marks;

public:
    void setMarks(int m) {
        marks = m;
    }

    int getMarks() {
        return marks;
    }
};
```

Usage:

```cpp
int main() {
    Student s;

    s.setMarks(90);

    cout << s.getMarks();
}
```

Output:

```plaintext
90
```

Yahan `marks` private hai, isliye direct access allowed nahi:

```cpp
s.marks = 90; // Error
```

Lekin `setMarks()` aur `getMarks()` public hain, isliye unke through access kar sakte hain.

**Important:** Struct ka matlab sirf public variables nahi hai. Struct mein proper encapsulation bhi implement ki ja sakti hai.

## **4. What is a Constructor?**

Constructor ek special member function hota hai jo object create hone par automatically call hota hai.

Iska main purpose object ko initial state dena hota hai.

Constructor ki kuch properties:

1. Iska naam struct/class ke naam jaisa hota hai.
2. Iski koi return type nahi hoti.
3. Object create hone par automatically call hota hai.
4. Isay manually return nahi karte.

Example:

```cpp
#include <iostream>
using namespace std;

struct Student {
    int age;

    Student() {
        age = 18;
    }
};

int main() {
    Student s1;

    cout << s1.age;
}
```

Output:

```plaintext
18
```

Samjho kya hua:

```cpp
Student s1;
```

Jab yeh statement execute hui:

1. `s1` object create hua.
2. Constructor automatically call hua.
3. Constructor ne `age = 18` assign kiya.
4. Ab `s1.age` ki value 18 hai.

Is constructor ko **Default Constructor** kehte hain kyunki ismein koi parameter nahi hai.

## **5. Parameterized Constructor**

Constructor parameters bhi receive kar sakta hai.

Example:

```cpp
struct Student {
    int age;
    float marks;

    Student(int a, float m) {
        age = a;
        marks = m;
    }
};
```

Usage:

```cpp
int main() {
    Student s1(20, 85.5);
    Student s2(22, 90.5);

    cout << s1.age << " " << s1.marks << endl;
    cout << s2.age << " " << s2.marks << endl;
}
```

Output:

```plaintext
20 85.5
22 90.5
```

Har object apne constructor arguments ke according initialize hua.

Isay **Parameterized Constructor** kehte hain.

## **6. Member Initializer List**

C++ mein constructor ke andar members initialize karne ka ek better aur important tareeqa hai: **Member Initializer List**.

Example:

```cpp
struct Student {
    int age;
    float marks;

    Student(int a, float m) : age(a), marks(m) {
    }
};
```

Yahan:

```cpp
: age(a), marks(m)
```

Initializer list hai.

Iska matlab:

- `age` ko `a` se initialize karo.
- `marks` ko `m` se initialize karo.

Comparison:

**Assignment inside constructor:**

```cpp
Student(int a, float m) {
    age = a;
    marks = m;
}
```

**Member initializer list:**

```cpp
Student(int a, float m) : age(a), marks(m) {
}
```

Initializer list actual initialization ke liye use hoti hai, jabke constructor body mein assignments initialization ke baad execute hoti hain.

Yeh difference especially `const` members, reference members aur kuch class-type members ke liye important hai.

## **7. Default Member Initialization (C++11)**

C++11 se hum struct ke members ko declaration ke waqt default values de sakte hain.

Example:

```cpp
struct Student {
    int age = 18;
    float marks = 0.0;
    char grade = 'F';
};
```

Ab:

```cpp
int main() {
    Student s1;

    cout << s1.age << endl;
    cout << s1.marks << endl;
    cout << s1.grade << endl;
}
```

Output:

```plaintext
18
0
F
```

Iska benefit yeh hai ke har object ko default values mil jati hain.

Hum constructor ke saath bhi use kar sakte hain:

```cpp
struct Student {
    int age = 18;
    float marks = 0;

    Student(int a) {
        age = a;
    }
};
```

Ab agar:

```cpp
Student s1;
```

likhenge toh error hoga, kyunki humne parameterized constructor define kiya hai aur default constructor automatically available nahi rahega.

Lekin:

```cpp
Student s1(21);
```

valid hai.

Is case mein `age` pehle constructor initializer/default initialization rules ke mutabiq initialize hota hai aur phir constructor body mein `age = a` assignment hoti hai.

## **8. Constructor + Default Member Initialization**

Ek clean example:

```cpp
struct Student {
    int age = 18;
    float marks = 0;

    Student() {
    }

    Student(int a, float m) : age(a), marks(m) {
    }
};
```

Ab dono tarah objects create kar sakte hain:

```cpp
int main() {
    Student s1;
    Student s2(20, 85.5);

    cout << s1.age << " " << s1.marks << endl;
    cout << s2.age << " " << s2.marks << endl;
}
```

Output:

```plaintext
18 0
20 85.5
```

## **9. Aggregate Initialization vs Constructor**

Yeh ek important distinction hai.

Pehle humne yeh syntax use ki thi:

```cpp
struct Student {
    string name;
    int age;
};

Student s1 = {"Ali", 20};
```

Isay aggregate initialization kehte hain.

Lekin jab hum apna constructor define karte hain:

```cpp
struct Student {
    string name;
    int age;

    Student(string n, int a) {
        name = n;
        age = a;
    }
};
```

Toh:

```cpp
Student s1 = {"Ali", 20};
```

C++ mein yeh ab bhi constructor-based list initialization ke through valid ho sakta hai, kyunki arguments matching constructor ko pass ho rahe hain.

Lekin ab yeh aggregate initialization nahi hai.

**Difference:**

- Aggregate initialization: members ko directly initialize karti hai.
- Constructor initialization: matching constructor execute karti hai.

C++20 mein kuch conditions ke under user-declared constructors aggregate status ko affect karte hain. Isliye dono concepts ko mix mat karna.

## **10. Struct with&#x20;**`const`**&#x20;Members**

Ab ek important case dekho:

```cpp
struct Student {
    const int id;

    Student(int i) : id(i) {
    }
};
```

Usage:

```cpp
int main() {
    Student s1(101);

    cout << s1.id;
}
```

Output:

```plaintext
101
```

Yahan `id` ek `const` member hai.

Isay constructor body mein assign nahi kar sakte:

```cpp
Student(int i) {
    id = i; // Error
}
```

Kyun?

`const` member ko initialize karna hota hai. Constructor body mein aane tak member initialize ho chuka hota hai.

Isliye initializer list zaroori hai.

## **11. Struct with Reference Members**

Reference member ko bhi initializer list se initialize karna hota hai.

Example:

```cpp
struct Student {
    int& marks;

    Student(int& m) : marks(m) {
    }
};
```

Usage:

```cpp
int main() {
    int value = 90;

    Student s1(value);

    cout << s1.marks << endl;

    value = 95;

    cout << s1.marks << endl;
}
```

Output:

```plaintext
90
95
```

`marks` reference hai jo original `value` ko refer kar raha hai.

Reference member ko constructor body mein initialize nahi kar sakte.

## **12. When Should We Use Struct or Class?**

C++ mein dono technically bohat similar hain. Lekin common programming convention yeh hai:

**Struct use karo jab:**

- Data ko simple group ki form mein organize karna ho.
- Members generally public rakhne hon.
- Type ka purpose primarily data representation ho.

**Class use karo jab:**

- Data hiding important ho.
- Private state aur controlled access chahiye.
- Object ke behavior aur rules ko encapsulate karna ho.

Yeh strict language rule nahi, balkay common design convention hai.

## **13. Quick Revision**

| Concept                       | Explanation                                         |
| ----------------------------- | --------------------------------------------------- |
| `struct`                      | Default access public                               |
| `class`                       | Default access private                              |
| Constructor                   | Object create hone par automatically call hota hai  |
| Default constructor           | Constructor without parameters                      |
| Parameterized constructor     | Constructor with parameters                         |
| Initializer list              | Members ko directly initialize karti hai            |
| Default member initialization | Declaration par default value dena                  |
| `const` member                | Initialize once, then cannot modify                 |
| Reference member              | Initialization ke waqt kisi object se bind hota hai |

## **14. Practice Questions**

Pehle khud attempt karna.

**Q1. Output predict karo:**

```cpp
#include <iostream>
using namespace std;

struct Student {
    int age;

    Student() {
        age = 20;
    }
};

int main() {
    Student s1;
    Student s2;

    s2.age = 25;

    cout << s1.age << endl;
    cout << s2.age << endl;
}
```

**Q2. Is code mein error kyun aayega?**

```cpp
struct Student {
    int age;

    Student(int a) {
        age = a;
    }
};

int main() {
    Student s1;
}
```

**Q3. Is code ka output predict karo:**

```cpp
struct Box {
    int length = 10;
    int width = 5;

    Box(int l) : length(l) {
    }
};

int main() {
    Box b(20);

    cout << b.length << " " << b.width;
}
```

**Q4. Assignment aur initializer list mein fundamental difference kya hai?**

**Q5. Kya struct mein private members aur public functions ho sakte hain? Example do.**

**Q6. Coding Challenge:**

Ek `Employee` struct banao:

- `int id`
- `string name`
- `double salary`

Requirements:

1. Default member initialization use karo.
2. Default constructor banao.
3. Parameterized constructor banao.
4. Initializer list use karo.
5. `display()` function banao.
6. Do employees ke objects create karke information display karo.