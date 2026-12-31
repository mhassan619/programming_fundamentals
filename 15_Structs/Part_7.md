# **Chapter 15 — Structs**

## **Part 7: Final Revision, Advanced Problem Solving & Assessment**

Yeh Chapter 15 ka final part hai. Ismein hum ab tak seekhe hue tamam struct concepts revise karenge aur phir assessment ke through check karenge ke tum independently problems solve kar sakte ho ya nahi.

Is part ka goal sirf syntax yaad karna nahi, balkay structs ko different programming concepts ke saath combine karna hai.

## **1. Complete Struct Syntax Revision**

Ek struct ke andar hum kya kya rakh sakte hain?

```cpp
struct Student {
    // Data members
    int id;
    string name;
    float marks;

    // Constructor
    Student(int i, string n, float m)
        : id(i), name(n), marks(m) {
    }

    // Member function
    void display() {
        cout << id << " " << name << " " << marks << endl;
    }
};
```

Object creation:

```cpp
Student s1(101, "Ali", 85.5);

s1.display();
```

Yahan humne ek hi struct mein data members, constructor aur member function combine kiye.

## **2. Complete Struct Concepts Map**

| Concept                 | Important Syntax              |
| ----------------------- | ----------------------------- |
| Struct declaration      | `struct Student { };`         |
| Object creation         | `Student s1;`                 |
| Member access           | `s1.age`                      |
| Array of structs        | `Student arr[5];`             |
| Pass by value           | `void show(Student s)`        |
| Pass by reference       | `void update(Student& s)`     |
| Pass by const reference | `void show(const Student& s)` |
| Return struct           | `Student createStudent()`     |
| Pointer to struct       | `Student* ptr = &s1;`         |
| Arrow operator          | `ptr->age`                    |
| Dynamic object          | `new Student`                 |
| Dynamic array           | `new Student[n]`              |
| Nested struct           | `s1.dob.day`                  |
| Vector of structs       | `vector<Student>`             |
| Sorting                 | `sort()`                      |
| Searching               | `find_if()`                   |
| Memory size             | `sizeof(Student)`             |
| Member offset           | `offsetof(Student, age)`      |
| Constructor             | `Student()`                   |
| Initializer list        | `Student(int a) : age(a)`     |

## **3. Important Differences**

### **Struct vs Class**

| Feature                    | Struct | Class   |
| -------------------------- | ------ | ------- |
| Default access             | Public | Private |
| Default inheritance access | Public | Private |
| Constructors               | Yes    | Yes     |
| Destructors                | Yes    | Yes     |
| Member functions           | Yes    | Yes     |
| Pointers                   | Yes    | Yes     |
| Inheritance                | Yes    | Yes     |

Dono C++ mein almost same capabilities rakhte hain. Main default difference access aur inheritance ka hai.

### **Dot vs Arrow Operator**

```cpp
Student s1;
Student* ptr = &s1;
```

Direct object:

```cpp
s1.age = 20;
```

Pointer:

```cpp
ptr->age = 20;
```

Equivalent expression:

```cpp
(*ptr).age = 20;
```

### **Pass by Value vs Reference**

```cpp
void update(Student s);
```

Original object ki copy receive hoti hai.

```cpp
void update(Student& s);
```

Original object ka reference milta hai.

```cpp
void display(const Student& s);
```

Original object ka reference milta hai, lekin function usay modify nahi kar sakta.

## **4. Advanced Problem Solving Examples**

Assessment se pehle kuch important patterns samajhte hain.

### **Example 1: Find Student with Highest Marks**

```cpp
#include <iostream>
using namespace std;

struct Student {
    string name;
    float marks;
};

int main() {

    Student arr[5] = {
        {"Ali", 80},
        {"Ahmed", 90},
        {"Sara", 95},
        {"Usman", 75},
        {"Hina", 88}
    };

    int maxIndex = 0;

    for (int i = 1; i < 5; i++) {

        if (arr[i].marks > arr[maxIndex].marks) {
            maxIndex = i;
        }
    }

    cout << "Top Student: " << arr[maxIndex].name << endl;
    cout << "Marks: " << arr[maxIndex].marks;

    return 0;
}
```

**Dry Run:**

Initially:

```cpp
int maxIndex = 0;
```

Ali ke marks 80 hain.

| i       | Current marks | Maximum marks | maxIndex |
| ------- | ------------- | ------------- | -------- |
| Initial | 80            | 80            | 0        |
| 1       | 90            | 90            | 1        |
| 2       | 95            | 95            | 2        |
| 3       | 75            | 95            | 2        |
| 4       | 88            | 95            | 2        |

Final answer:

```plaintext
Top Student: Sara
Marks: 95
```

Time Complexity: \\(O(n)\\)

Space Complexity: \\(O(1)\\), excluding the input array.

### **Example 2: Return a Struct from Function**

```cpp
#include <iostream>
using namespace std;

struct Rectangle {
    int length;
    int width;
};

Rectangle createRectangle(int l, int w) {

    Rectangle r;

    r.length = l;
    r.width = w;

    return r;
}

int area(Rectangle r) {
    return r.length * r.width;
}

int main() {

    Rectangle box = createRectangle(10, 5);

    cout << "Area: " << area(box);

    return 0;
}
```

Output:

```plaintext
Area: 50
```

Yahan `createRectangle()` ek complete struct object return kar raha hai.

### **Example 3: Update Struct Using Pointer**

```cpp
#include <iostream>
using namespace std;

struct Employee {
    int id;
    double salary;
};

void increaseSalary(Employee* e) {
    e->salary += 5000;
}

int main() {

    Employee emp = {101, 50000};

    increaseSalary(&emp);

    cout << emp.salary;

    return 0;
}
```

Output:

```plaintext
55000
```

Function ko object ka address mila, isliye original object update hua.

### **Example 4: Struct with Dynamic Array**

```cpp
#include <iostream>
using namespace std;

struct Student {
    string name;
    int* marks;
};

int main() {

    Student s;

    s.name = "Ali";
    s.marks = new int[3];

    s.marks[0] = 80;
    s.marks[1] = 90;
    s.marks[2] = 85;

    for (int i = 0; i < 3; i++) {
        cout << s.marks[i] << " ";
    }

    delete[] s.marks;
    s.marks = nullptr;

    return 0;
}
```

Important observation:

- `s` ek struct object hai.
- `s.marks` ek pointer member hai.
- `new int[3]` separate dynamic memory allocate karta hai.
- `delete[]` us memory ko release karta hai.

Real-world modern C++ mein is tarah ke ownership management ke liye aksar `vector<int>` ya smart pointers prefer kiye jate hain.

# **5. Chapter 15 — Final Assessment**

Final Assessment

Total: **45 Questions**

Assessment ko 5 sections mein divide kiya hai:

| Section | Questions | Focus                            |
| ------- | --------- | -------------------------------- |
| A       | 1–10      | Fundamentals & Syntax            |
| B       | 11–20     | Functions, References & Pointers |
| C       | 21–28     | Dynamic Memory & Nested Structs  |
| D       | 29–37     | Constructors, Memory & STL       |
| E       | 38–45     | Advanced Problem Solving         |

**Instructions:**

1. Har question independently solve karne ki koshish karna.
2. Output questions mein sirf output nahi, reasoning bhi likhna.
3. Coding questions mein complete working code likhna.
4. Agar kisi question mein stuck ho jao toh apni attempt share karna.
5. Main answers check karunga aur mistakes ki exact reasoning explain karunga.

## **Section A — Fundamentals & Syntax**

**Q1.** Struct kya hota hai? Iski zaroorat kyun hoti hai? Example do.

**Q2.** Struct declaration aur object creation mein kya difference hai?

**Q3.** Is code ka output batao:

```cpp
struct Student {
    int age;
    float marks;
};

int main() {
    Student s1 = {20, 85.5};

    cout << s1.age << endl;
    cout << s1.marks;
}
```

**Q4.** Array of structs kya hota hai? 3 students ka array create karo.

**Q5.** Dot operator `.` ka purpose kya hai?

**Q6.** Nested struct kya hota hai? `Student` ke andar `Date` struct ka example banao.

**Q7.** Struct ke andar array member declare karke uske elements access karne ka code likho.

**Q8.** Kya struct ke andar functions define kar sakte hain? Example do.

**Q9.** Struct aur class mein do fundamental differences batao.

**Q10.** Kya struct ke andar `private` aur `public` dono use ho sakte hain? Example do.

## **Section B — Functions, References & Pointers**

**Q11.** Struct ko function mein pass by value aur pass by reference karne mein kya difference hai?

**Q12.** Is code ka output batao:

```cpp
struct Student {
    int marks;
};

void update(Student s) {
    s.marks = 100;
}

int main() {
    Student s1 = {50};

    update(s1);

    cout << s1.marks;
}
```

**Q13.** Q12 ke code ko modify karo taake original object update ho.

**Q14.** `const Student&` kyun use karte hain?

**Q15.** Ek function banao jo `Student` object return kare.

**Q16.** Is code ka output batao:

```cpp
struct Test {
    int x;
};

int main() {
    Test t = {10};

    Test* ptr = &t;

    ptr->x = 50;

    cout << t.x;
}
```

**Q17.** `ptr->x` aur `(*ptr).x` mein kya relationship hai?

**Q18.** Ek function likho jo struct pointer receive kare aur employee ki salary increase kare.

**Q19.** Struct ke pointer ko function mein pass karte waqt `&object` kyun use karte hain?

**Q20.** Struct pointer aur struct reference mein difference explain karo.

## **Section C — Dynamic Memory & Nested Structs**

**Q21.** Dynamic struct object create karne ka syntax likho.

**Q22.** Is code ka output batao:

```cpp
struct Student {
    int age;
};

int main() {
    Student* s = new Student;

    s->age = 21;

    cout << s->age;

    delete s;
}
```

**Q23.** Dynamic array of structs create karne aur delete karne ka code likho.

**Q24.** `delete` aur `delete[]` mein difference kya hai?

**Q25.** Struct ke andar pointer member ho toh kya `sizeof(struct)` dynamically allocated memory ko include karta hai? Explain.

**Q26.** Memory leak kya hota hai? Struct ke pointer member ke through example explain karo.

**Q27.** Nested struct ka object access karne ke liye kaunsa syntax use hota hai?

**Q28.** Dynamic array of structs aur vector of structs mein difference explain karo.

## **Section D — Constructors, Memory & STL**

**Q29.** Constructor kya hota hai? Iski 3 important properties batao.

**Q30.** Default constructor aur parameterized constructor mein difference batao.

**Q31.** Member initializer list kya hoti hai? Example do.

**Q32.** Is code ka output batao:

```cpp
struct Box {
    int length = 10;

    Box(int l) : length(l) {
    }
};

int main() {
    Box b(25);

    cout << b.length;
}
```

**Q33.** `const` member ko constructor body mein assign kyun nahi kar sakte?

**Q34.** Padding aur alignment kya hain?

**Q35.** Is struct ka common system par expected size calculate karo. Assume `int` = 4 bytes aur `char` = 1 byte, with typical 4-byte `int` alignment.

```cpp
struct Example {
    char a;
    int b;
    char c;
};
```

**Q36.** `sizeof()` aur `offsetof()` mein difference kya hai?

**Q37.** `vector<Student>` ka kya matlab hai? Ismein object add karne ke liye kaunsa function use hota hai?

## **Section E — Advanced Problem Solving**

**Q38.** `Student` struct banao aur 5 students ke array mein highest marks wale student ko find karo.

**Q39.** `Employee` struct banao aur function ke through employee ki salary update karo. Function pass by reference use kare.

**Q40.** `Product` struct ka vector banao aur products ko price ke ascending order mein sort karo.

**Q41.** Student ID ke through vector of structs mein student search karo. `find_if()` use karo.

**Q42.** Ek `Book` struct banao:

- ID
- Title
- Author
- Price

5 books ka vector create karo. Highest price wali book display karo.

**Q43.** Ek `Employee` struct banao jismein `Date` nested struct ho. Employee ki joining date display karo.

**Q44.** Mini Student Management System banao:

- Student add karna
- Students display karna
- ID se search karna
- Marks update karna
- Marks ke according sorting

`vector` aur functions use karna.

**Q45.** Ek `BankAccount` struct banao jismein:

- Account number
- Account holder name
- Balance

Functions implement karo:

1. `deposit()`
2. `withdraw()`
3. `displayBalance()`

Conditions:

- Deposit amount positive hona chahiye.
- Withdrawal amount positive hona chahiye.
- Balance se zyada withdrawal allow nahi hona chahiye.

## **6. Chapter 15 Completion Criteria**

Chapter tab complete consider karenge jab tum:

- Structs independently declare aur use kar sako.
- Structs ko functions mein pass aur return kar sako.
- Pointers aur dynamic memory ke saath structs manage kar sako.
- Nested structs aur arrays handle kar sako.
- Constructors aur initializer lists samajh sako.
- Memory padding aur alignment explain kar sako.
- STL vector, sorting aur searching ke saath structs use kar sako.
- Real-world record management problems solve kar sako.