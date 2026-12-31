# **Chapter 15 — Structs**

## **Part 2: Structs with Functions — Passing & Returning Struct Objects**

Part 1 mein humne seekha tha ke struct define kaise karte hain, objects create kaise hote hain aur members access kaise karte hain.

Ab hum seekhenge ke **struct objects ko functions ke saath kaise use karte hain.**

Yeh topic important hai kyunke real programs mein hum data ko functions ke through process karte hain.

### **1. Struct Object ko Function mein Pass Karna**

Jaise hum normal variables functions mein pass karte hain:

```cpp
void display(int x)
{
    cout << x;
}
```

Bilkul isi tarah struct object bhi function mein pass kar sakte hain.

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

void display(Student s)
{
    cout << "Name: " << s.name << endl;
    cout << "Age: " << s.age << endl;
    cout << "Marks: " << s.marks << endl;
}

int main()
{
    Student s1 = {"Ali", 20, 85.5};

    display(s1);

    return 0;
}
```

Output:

```plaintext
Name: Ali
Age: 20
Marks: 85.5
```

Yahan:

```cpp
display(s1);
```

Humne poora struct object function ko pass kar diya.

Aur function mein:

```cpp
void display(Student s)
```

`Student s` ka matlab hai function ek `Student` type ka object receive karega.

### **2. Pass by Value — Important Concept**

Ab ek important baat samjho.

Jab hum likhte hain:

```cpp
void display(Student s)
```

Toh object **pass by value** hota hai.

Iska matlab original object ki copy function ko milti hai.

Example:

```cpp
void update(Student s)
{
    s.age = 25;
}

int main()
{
    Student s1 = {"Ali", 20, 85.5};

    update(s1);

    cout << s1.age;
}
```

Output:

```plaintext
20
```

Kyun?

Step by step:

1. `s1.age` ki value 20 hai.
2. `update(s1)` call hota hai.
3. Function ko `s1` ki copy milti hai.
4. Function ke andar copy ki age 25 ho jati hai.
5. Original `s1.age` ab bhi 20 hai.

Conceptual diagram:

```plaintext
Original Object:

s1
+-------+
| age   | 20
+-------+

Function Copy:

s
+-------+
| age   | 25
+-------+
```

Dono separate objects hain.

### **3. Pass by Reference**

Agar hum original struct object modify karna chahte hain, toh reference use karenge.

```cpp
void update(Student &s)
{
    s.age = 25;
}
```

Complete example:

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

void update(Student &s)
{
    s.age = 25;
}

int main()
{
    Student s1 = {"Ali", 20, 85.5};

    update(s1);

    cout << s1.age;

    return 0;
}
```

Output:

```plaintext
25
```

Kyun?

`Student &s` original object ka reference hai. Function ke andar changes original object par apply hote hain.

Yeh bilkul usi tarah hai jaise hum pehle pass by reference mein normal variables ke saath kar chuke hain.

### **4. Pass by Const Reference**

Ab ek aur important technique:

```cpp
void display(const Student &s)
{
    cout << s.name << endl;
    cout << s.age << endl;
    cout << s.marks << endl;
}
```

Ismein do concepts hain:

- `&` — object ki copy create nahi hoti; original object reference ke through access hota hai.
- `const` — function object ke members modify nahi kar sakta.

Example:

```cpp
void display(const Student &s)
{
    cout << s.name;

    // s.age = 25; // Error
}
```

**Const reference kyun use karte hain?**

1. Large struct ki unnecessary copying avoid hoti hai.
2. Original object modify nahi hota.
3. Efficient aur safe approach milti hai.

General rule:

| Requirement               | Parameter          |
| ------------------------- | ------------------ |
| Copy chahiye              | `Student s`        |
| Original modify karna hai | `Student &s`       |
| Read-only access chahiye  | `const Student &s` |

### **5. Function se Struct Object Return Karna**

Jaise functions integer return karte hain:

```cpp
int getNumber()
{
    return 10;
}
```

Waise hi function struct object bhi return kar sakta hai.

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

Student createStudent()
{
    Student s;

    s.name = "Ahmed";
    s.age = 21;
    s.marks = 90.5;

    return s;
}

int main()
{
    Student s1 = createStudent();

    cout << s1.name << endl;
    cout << s1.age << endl;
    cout << s1.marks << endl;

    return 0;
}
```

Output:

```plaintext
Ahmed
21
90.5
```

Yahan:

```cpp
Student createStudent()
```

ka matlab function `Student` type ka object return karega.

Aur:

```cpp
return s;
```

poora struct object return karta hai.

Modern C++ mein compiler aksar return value ko efficiently construct karta hai, isliye har situation mein extra copy assume nahi karni chahiye.

### **6. Struct Object ko Function se Create Karna**

Ab ek practical example dekhte hain.

Hum user se student ka data input karwayenge aur function se complete object return karwayenge.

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

Student inputStudent()
{
    Student s;

    cout << "Enter name: ";
    getline(cin, s.name);

    cout << "Enter age: ";
    cin >> s.age;

    cout << "Enter marks: ";
    cin >> s.marks;

    return s;
}

void displayStudent(const Student &s)
{
    cout << "\nStudent Record\n";
    cout << "Name: " << s.name << endl;
    cout << "Age: " << s.age << endl;
    cout << "Marks: " << s.marks << endl;
}

int main()
{
    Student s1 = inputStudent();

    displayStudent(s1);

    return 0;
}
```

Is program mein:

- `inputStudent()` object create karke return karta hai.
- `displayStudent()` const reference se object receive karta hai.
- `main()` dono functions ko connect karta hai.

### **7. Array of Structs with Functions**

Ab multiple students ka record functions ke through manage karte hain.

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

void inputStudents(Student students[], int size)
{
    for (int i = 0; i < size; i++)
    {
        cout << "Enter name: ";
        cin >> students[i].name;

        cout << "Enter age: ";
        cin >> students[i].age;

        cout << "Enter marks: ";
        cin >> students[i].marks;
    }
}

void displayStudents(const Student students[], int size)
{
    for (int i = 0; i < size; i++)
    {
        cout << students[i].name << " ";
        cout << students[i].age << " ";
        cout << students[i].marks << endl;
    }
}

int main()
{
    Student students[3];

    inputStudents(students, 3);

    cout << "\nAll Students:\n";

    displayStudents(students, 3);

    return 0;
}
```

**Important observation:**

```cpp
void inputStudents(Student students[], int size)
```

Yahan array function ko pass ho raha hai. Function array ke original elements modify kar sakta hai.

Isliye input function ke changes `main()` wale array mein bhi reflect honge.

### **8. Struct Pointer ka Introduction**

Struct objects ko pointers ke through bhi access kar sakte hain.

Example:

```cpp
Student s1 = {"Ali", 20, 85.5};

Student* ptr = &s1;
```

Ab pointer `s1` object ka address store karta hai.

Member access ke do methods hain:

**Method 1: Dereference + Dot**

```cpp
cout << (*ptr).name;
```

**Method 2: Arrow Operator**

```cpp
cout << ptr->name;
```

Dono equivalent hain.

Arrow operator:

```cpp
ptr->name
```

actually yeh represent karta hai:

```cpp
(*ptr).name
```

Arrow operator struct pointers ke saath bohat commonly use hota hai.

Iska detailed use hum next part mein cover karenge.

## **Part 2 — Common Mistakes**

**Mistake 1: Pass by Value mein original modify hone ki expectation**

```cpp
void update(Student s)
{
    s.age = 30;
}
```

Original object modify nahi hoga.

**Mistake 2: Const reference ko modify karna**

```cpp
void update(const Student &s)
{
    s.age = 30; // Error
}
```

**Mistake 3: Function ka return type galat rakhna**

```cpp
int createStudent()
{
    Student s;
    return s; // Error
}
```

Correct:

```cpp
Student createStudent()
{
    Student s;
    return s;
}
```

**Mistake 4: Struct pointer par dot operator use karna**

```cpp
Student* ptr = &s1;

cout << ptr.name; // Error
```

Correct:

```cpp
cout << ptr->name;
```

## **Part 2 — Practice Questions**

Ab tumhari practice.

**Q1. Pass by Value**

Ek `Employee` struct banao jismein `name` aur `salary` hon. Function mein salary update karo using pass by value. Check karo original salary change hoti hai ya nahi.

**Q2. Pass by Reference**

Q1 wala program modify karo aur salary ko pass by reference se update karo.

**Q3. Const Reference**

Ek `Book` struct banao aur function likho jo `const reference` receive karke book ki details display kare.

**Q4. Return Struct**

Ek function `createProduct()` banao jo `Product` object create karke return kare. Product mein `id`, `name`, aur `price` hon.

**Q5. Output Prediction**

```cpp
struct Test
{
    int x;
};

void change(Test t)
{
    t.x = 50;
}

void update(Test &t)
{
    t.x = 100;
}

int main()
{
    Test obj = {10};

    change(obj);
    cout << obj.x << endl;

    update(obj);
    cout << obj.x << endl;
}
```

Output predict karo aur reason explain karo.

**Q6. Conceptual**

In teeno parameter types ka difference apne words mein explain karo:

```cpp
void f1(Student s);

void f2(Student &s);

void f3(const Student &s);
```

## **Part 2 Summary**

Aaj humne cover kiya:

1. Struct objects ko functions mein pass karna.
2. Pass by value.
3. Pass by reference.
4. Pass by const reference.
5. Functions se struct objects return karna.
6. Arrays of structs with functions.
7. Struct pointers ka basic introduction.
8. Dot aur arrow operator ka difference.