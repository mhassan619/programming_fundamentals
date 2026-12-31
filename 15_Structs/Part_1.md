# **Chapter 15 — Structs (C++)**

Is chapter mein hum seekhenge ke related data ko ek single custom data type ke andar kaise organize karte hain.

## **Part 1 — Introduction to Structs & Basic Syntax**

### **1. Struct ki zaroorat kyun hoti hai?**

Suppose humein ek student ka record store karna hai:

```cpp
string name = "Ali";
int age = 20;
float marks = 85.5;
```

Yeh theek hai, lekin agar humein 100 students ka record store karna ho, toh har student ke liye separate variables manage karna difficult ho jayega.

Hum arrays bana sakte hain:

```cpp
string names[100];
int ages[100];
float marks[100];
```

Lekin yahan bhi ek problem hai:

- Student ka name alag array mein hai.
- Age alag array mein hai.
- Marks alag array mein hain.

Humein khud ensure karna padega ke teeno arrays ka same index same student ko represent kare.

Is problem ka solution hai **Struct**.

### **2. Struct kya hota hai?**

Struct C++ ka user-defined data type hai jo multiple related variables ko ek single unit mein group karta hai.

In variables ko struct ke andar **members** ya **data members** kehte hain.

Example:

```cpp
struct Student
{
    string name;
    int age;
    float marks;
};
```

Yahan humne apna custom data type create kiya hai jiska naam `Student` hai.

Ismein 3 members hain:

1. `name`
2. `age`
3. `marks`

Important: Abhi humne sirf data type define kiya hai. Koi actual student object create nahi hua.

### **3. Struct ka Object Create Karna**

Struct define karne ke baad uska object create karte hain.

```cpp
#include <iostream>
#include <string>
using namespace std;

struct Student
{
    string name;
    int age;
    float marks;
};

int main()
{
    Student s1;

    return 0;
}
```

Yahan:

```cpp
Student s1;
```

- `Student` hamara custom data type hai.
- `s1` us data type ka object hai.

Bilkul isi tarah jaise:

```cpp
int x;
float y;
```

Yahan `int` aur `float` built-in types hain, jabke `Student` hamara user-defined type hai.

### **4. Struct Members Access Karna — Dot Operator (**`.`**)**

Struct object ke members access karne ke liye dot operator use hota hai.

```cpp
Student s1;

s1.name = "Ali";
s1.age = 20;
s1.marks = 85.5;
```

Yahan:

```cpp
s1.name
```

ka matlab hai `s1` object ka `name` member.

Isi tarah:

```cpp
s1.age
s1.marks
```

Example complete program:

```cpp
#include <iostream>
#include <string>
using namespace std;

struct Student
{
    string name;
    int age;
    float marks;
};

int main()
{
    Student s1;

    s1.name = "Ali";
    s1.age = 20;
    s1.marks = 85.5;

    cout << "Name: " << s1.name << endl;
    cout << "Age: " << s1.age << endl;
    cout << "Marks: " << s1.marks << endl;

    return 0;
}
```

Output:

```plaintext
Name: Ali
Age: 20
Marks: 85.5
```

### **5. Multiple Struct Objects**

Ek struct define karne ke baad uske multiple objects create kar sakte hain.

```cpp
Student s1;
Student s2;
Student s3;
```

Har object ke paas apni separate member values hoti hain.

Example:

```cpp
Student s1;
Student s2;

s1.name = "Ali";
s1.age = 20;
s1.marks = 85;

s2.name = "Ahmed";
s2.age = 21;
s2.marks = 90;
```

Conceptual representation:

```plaintext
Student Struct

s1:
    name  = "Ali"
    age   = 20
    marks = 85

s2:
    name  = "Ahmed"
    age   = 21
    marks = 90
```

Dono objects same struct type se belong karte hain, lekin unka data independent hota hai.

### **6. Struct Initialization**

Object create karte waqt bhi values assign kar sakte hain.

**Method 1: Aggregate Initialization**

```cpp
Student s1 = {"Ali", 20, 85.5};
```

Order important hai:

```plaintext
name → age → marks
```

Values struct members ke declaration order ke according assign hoti hain.

**Method 2: Brace Initialization**

```cpp
Student s1{"Ali", 20, 85.5};
```

Yeh bhi valid C++ syntax hai.

**Method 3: Individual Assignment**

```cpp
Student s1;

s1.name = "Ali";
s1.age = 20;
s1.marks = 85.5;
```

### **7. Struct with Array of Objects**

Ab imagine karo humein 3 students ka record store karna hai.

Hum struct objects ka array create kar sakte hain:

```cpp
Student students[3];
```

Ab har index ek complete student object represent karega.

Example:

```cpp
#include <iostream>
#include <string>
using namespace std;

struct Student
{
    string name;
    int age;
    float marks;
};

int main()
{
    Student students[3];

    students[0] = {"Ali", 20, 85.5};
    students[1] = {"Ahmed", 21, 90.0};
    students[2] = {"Usman", 19, 78.5};

    for (int i = 0; i < 3; i++)
    {
        cout << students[i].name << " ";
        cout << students[i].age << " ";
        cout << students[i].marks << endl;
    }

    return 0;
}
```

Output:

```plaintext
Ali 20 85.5
Ahmed 21 90
Usman 19 78.5
```

Yahan:

```cpp
students[i].name
```

ka matlab hai array ke `i` number object ka `name` member.

## **Part 1 — Practice Questions**

Abhi in questions ko khud attempt karna.

**Q1. Basic Struct**

Ek `Book` struct banao jismein:

- `title`
- `author`
- `price`

Teen members hon. Ek object create karo aur uski values display karo.

**Q2. Multiple Objects**

`Employee` struct banao jismein:

- `name`
- `id`
- `salary`

Do employees ke objects create karo aur unka data display karo.

**Q3. Array of Structs**

5 students ka record store karne ke liye `Student` struct ka array banao. Sab students ka data initialize karo aur loop se display karo.

**Q4. Output Prediction**

```cpp
struct Product
{
    int id;
    float price;
};

int main()
{
    Product p1 = {101, 250.5};

    Product p2 = {102, 400.0};

    p1.price = 300.0;

    cout << p1.id << endl;
    cout << p1.price << endl;
    cout << p2.price << endl;
}
```

Output predict karo.

**Q5. Conceptual Question**

Struct define karne aur struct ka object create karne mein kya difference hai?

## **Part 1 Summary**

Aaj humne seekha:

1. Struct ki need aur purpose.
2. Struct define karna.
3. Struct objects create karna.
4. Dot operator (`.`) se members access karna.
5. Multiple objects create karna.
6. Struct initialization.
7. Array of structs.