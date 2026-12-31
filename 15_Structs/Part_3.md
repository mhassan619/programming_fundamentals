# **Chapter 15 — Structs**

## **Part 3: Structs with Pointers, Dynamic Struct Objects & Nested Structs**

Part 1 mein humne struct objects aur arrays of structs seekhe. Part 2 mein unhein functions ke saath use kiya.

Ab hum teen important concepts cover karenge:

1. Structs with pointers
2. Dynamic allocation of struct objects
3. Nested structs

### **1. Pointer to a Struct**

Jaise normal variables ka pointer hota hai:

```cpp
int x = 10;
int* ptr = &x;
```

Bilkul isi tarah struct object ka pointer bhi bana sakte hain.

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
    Student s1 = {"Ali", 20, 85.5};

    Student* ptr = &s1;

    cout << s1.name << endl;
    cout << ptr->name << endl;

    return 0;
}
```

Output:

```plaintext
Ali
Ali
```

Yahan:

```cpp
Student* ptr = &s1;
```

`ptr` mein `s1` object ka address store hai.

### **2. Dot Operator vs Arrow Operator**

Yeh difference bohat important hai.

**Dot operator (**`.`**)** object ke members access karta hai.

```cpp
Student s1;

s1.age = 20;
```

**Arrow operator (**`->`**)** pointer ke through object ka member access karta hai.

```cpp
Student* ptr = &s1;

ptr->age = 20;
```

Actually:

```cpp
ptr->age
```

aur

```cpp
(*ptr).age
```

dono equivalent hain.

Arrow operator sirf shorter syntax provide karta hai.

**Dry Run:**

```cpp
Student s1 = {"Ali", 20, 85.5};

Student* ptr = &s1;

ptr->age = 25;

cout << s1.age;
```

Output:

```plaintext
25
```

Kyunke `ptr` original object `s1` ko point kar raha hai. Isliye pointer ke through modification original object mein hoti hai.

### **3. Struct Pointer with Functions**

Ab pointer ko function mein pass karte hain.

```cpp
#include <iostream>
#include <string>
using namespace std;

struct Student
{
    string name;
    int age;
};

void update(Student* ptr)
{
    ptr->age = 25;
}

int main()
{
    Student s1 = {"Ali", 20};

    update(&s1);

    cout << s1.age;

    return 0;
}
```

Output:

```plaintext
25
```

Isko step by step samjho:

1. `s1` object create hua.
2. `update(&s1)` mein object ka address pass hua.
3. Function ne address receive kiya using `Student* ptr`.
4. `ptr->age = 25` ne original object modify kar diya.

Yeh pass by address ka example hai.

**Pointer vs Reference with Structs:**

```cpp
void f1(Student s);        // Copy
void f2(Student &s);       // Reference
void f3(Student* s);       // Pointer
void f4(const Student &s); // Read-only reference
```

In sab ka behaviour hum pehle functions ke chapter aur Part 2 mein cover kar chuke hain.

### **4. Dynamic Struct Objects**

Ab Chapter 14 ke dynamic memory concepts ko structs ke saath combine karte hain.

Normal struct object:

```cpp
Student s1;
```

Dynamic struct object:

```cpp
Student* ptr = new Student;
```

Yahan `new Student` heap par ek `Student` object allocate karta hai aur uska address return karta hai.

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
    Student* ptr = new Student;

    ptr->name = "Ali";
    ptr->age = 20;
    ptr->marks = 85.5;

    cout << ptr->name << endl;
    cout << ptr->age << endl;
    cout << ptr->marks << endl;

    delete ptr;
    ptr = nullptr;

    return 0;
}
```

Output:

```plaintext
Ali
20
85.5
```

Notice:

```cpp
Student* ptr = new Student;
```

Yahan:

- `Student*` pointer ka type hai.
- `new Student` object allocate karta hai.
- `ptr` allocated object ka address store karta hai.

Aur kyunke yeh single object hai, cleanup ke liye `delete` use hoga, `delete[]` nahi.

### **5. Dynamic Struct Object with Initialization**

Object allocate karte waqt initial values bhi de sakte hain.

```cpp
Student* ptr = new Student{"Ali", 20, 85.5};
```

Yeh dynamically allocated object ke members initialize karta hai.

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

int main()
{
    Student* ptr = new Student{"Ali", 20, 85.5};

    cout << ptr->name << endl;
    cout << ptr->age << endl;
    cout << ptr->marks << endl;

    delete ptr;

    return 0;
}
```

### **6. Dynamic Array of Structs**

Ab imagine karo ke humein runtime par students ki quantity maloom hoti hai.

User input dega ke kitne students ka record store karna hai.

Iske liye dynamic array of structs use kar sakte hain.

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
    int n;

    cout << "Enter number of students: ";
    cin >> n;

    Student* students = new Student[n];

    for (int i = 0; i < n; i++)
    {
        cout << "Enter name: ";
        cin >> students[i].name;

        cout << "Enter age: ";
        cin >> students[i].age;

        cout << "Enter marks: ";
        cin >> students[i].marks;
    }

    cout << "\nStudent Records:\n";

    for (int i = 0; i < n; i++)
    {
        cout << students[i].name << " ";
        cout << students[i].age << " ";
        cout << students[i].marks << endl;
    }

    delete[] students;
    students = nullptr;

    return 0;
}
```

Important points:

- `new Student[n]` multiple struct objects allocate karta hai.
- `students[i]` ek complete struct object hai.
- `students[i].name` us object ka member access karta hai.
- `delete[]` poora array release karta hai.

**Memory Structure:**

```plaintext
students
    |
    v
+------------------+
| Student object 0 |
+------------------+
| Student object 1 |
+------------------+
| Student object 2 |
+------------------+
| Student object 3 |
+------------------+
```

Yeh array of objects hai, pointers ka array nahi.

### **7. Nested Structs**

Ab ek aur useful concept: **Nested Structs**.

Kabhi kabhi ek struct ke andar doosre struct ka object member ke taur par rakhna hota hai.

Example:

Student ka record hai, lekin student ki date of birth bhi store karni hai.

Hum separate `Date` struct bana sakte hain.

```cpp
struct Date
{
    int day;
    int month;
    int year;
};

struct Student
{
    string name;
    int age;
    Date dob;
};
```

Yahan `Student` ke andar `Date` type ka member `dob` hai.

Isko nested struct arrangement kehte hain.

Example:

```cpp
#include <iostream>
#include <string>
using namespace std;

struct Date
{
    int day;
    int month;
    int year;
};

struct Student
{
    string name;
    int age;
    Date dob;
};

int main()
{
    Student s1;

    s1.name = "Ali";
    s1.age = 20;

    s1.dob.day = 15;
    s1.dob.month = 8;
    s1.dob.year = 2006;

    cout << "Name: " << s1.name << endl;
    cout << "Age: " << s1.age << endl;

    cout << "DOB: "
         << s1.dob.day << "/"
         << s1.dob.month << "/"
         << s1.dob.year;

    return 0;
}
```

Output:

```plaintext
Name: Ali
Age: 20
DOB: 15/8/2006
```

### **8. Nested Struct Initialization**

Nested structs ko initialize karne ke liye braces use kar sakte hain.

```cpp
Student s1 = {
    "Ali",
    20,
    {15, 8, 2006}
};
```

Order:

```plaintext
Student:
    name
    age
    dob:
        day
        month
        year
```

Access:

```cpp
s1.dob.day
s1.dob.month
s1.dob.year
```

Yahan do dot operators use ho rahe hain:

- Pehla `s1.dob` ko access karta hai.
- Doosra `day`, `month` ya `year` ko access karta hai.

### **9. Struct ke Andar Array**

Struct ke andar normal array bhi member ho sakta hai.

Example:

```cpp
struct Student
{
    string name;
    int marks[5];
};
```

Ab har student ke paas 5 subjects ke marks honge.

```cpp
Student s1;

s1.name = "Ali";

for (int i = 0; i < 5; i++)
{
    cin >> s1.marks[i];
}
```

Access:

```cpp
s1.marks[0]
s1.marks[1]
```

Complete object initialization:

```cpp
Student s1 = {"Ali", {80, 75, 90, 85, 88}};
```

Is technique se hum complex records organize kar sakte hain.

### **10. Common Mistakes**

**Mistake 1: Pointer ke saath dot operator use karna**

```cpp
Student* ptr = &s1;

cout << ptr.name; // Error
```

Correct:

```cpp
cout << ptr->name;
```

**Mistake 2: Dynamic object ko wrong delete karna**

```cpp
Student* ptr = new Student;

delete[] ptr; // Wrong
```

Correct:

```cpp
delete ptr;
```

**Mistake 3: Uninitialized pointer access karna**

```cpp
Student* ptr;

ptr->age = 20; // Undefined behavior
```

Pointer ko valid object ka address dena zaroori hai.

**Mistake 4: Deleted object access karna**

```cpp
Student* ptr = new Student;

delete ptr;

cout << ptr->age; // Undefined behavior
```

Delete ke baad pointer ko use nahi karna chahiye.

**Mistake 5: Nested member ka wrong access**

```cpp
cout << s1.day; // Error
```

Agar `day` `dob` ke andar hai, toh:

```cpp
cout << s1.dob.day;
```

## **Part 3 — Practice Questions**

Ab khud attempt karo. Solutions abhi nahi de raha.

**Q1. Struct Pointer**

`Employee` struct banao jismein `name`, `id`, aur `salary` hon. Object ka pointer create karo aur arrow operator se saare members display karo.

**Q2. Pointer Function**

Ek `Student` struct banao. Function ko student object ka address pass karo. Function student ke marks update kare.

**Q3. Dynamic Struct Object**

`Book` struct banao. `new` se dynamically object allocate karo, members initialize karo, display karo aur memory release karo.

**Q4. Dynamic Array of Structs**

User se employees ki quantity input lo. Dynamic array of structs create karo aur har employee ka name, ID aur salary input/display karo.

**Q5. Nested Struct**

Do structs banao:

- `Address`: city, street, houseNumber
- `Student`: name, age, address

Ek student object create karo aur complete information display karo.

**Q6. Output Prediction**

```cpp
struct Data
{
    int x;
};

int main()
{
    Data d1 = {10};

    Data* ptr = &d1;

    ptr->x = 50;

    cout << d1.x << endl;
    cout << (*ptr).x << endl;
}
```

Output predict karo aur dono lines ki reasoning explain karo.

**Q7. Find the Mistake**

```cpp
struct Student
{
    string name;
    int age;
};

int main()
{
    Student* ptr = new Student;

    ptr.name = "Ali";
    ptr.age = 20;

    delete ptr;
}
```

Is code mein kya mistake hai?

**Q8. Conceptual Question**

In dono declarations mein difference explain karo:

```cpp
Student* ptr = new Student;

Student* arr = new Student[5];
```

Dono ki memory cleanup kaise hogi?

## **Part 3 Summary**

Aaj humne cover kiya:

1. Pointer to struct.
2. Dot vs arrow operator.
3. Struct pointers with functions.
4. Dynamic struct objects using `new`.
5. Dynamic arrays of structs.
6. Nested structs.
7. Structs containing arrays.
8. Common pointer and memory mistakes.