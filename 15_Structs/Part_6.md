# **Chapter 15 — Structs**

## **Part 6: Structs with STL, Vectors, Sorting, Searching & Real-World Applications**

Ab hum structs ko STL ke saath combine karenge. Yeh part important hai kyunki real-world programming mein hum aksar multiple records ko store, search, sort aur manage karte hain.

Example: Student Management System, Employee Records, Product Inventory aur Library Management System.

## **1. Structs with&#x20;**`vector`

Ab tak humne array of structs use kiya tha:

```cpp
struct Student {
    string name;
    int age;
    float marks;
};

int main() {
    Student students[3] = {
        {"Ali", 20, 85.5},
        {"Ahmed", 21, 90.0},
        {"Sara", 19, 95.5}
    };
}
```

Lekin normal arrays ka size fixed hota hai.

Agar humein runtime par students add ya remove karne hon, toh `vector` useful hai.

Example:

```cpp
#include <iostream>
#include <vector>
using namespace std;

struct Student {
    string name;
    int age;
    float marks;
};

int main() {
    vector<Student> students;

    students.push_back({"Ali", 20, 85.5});
    students.push_back({"Ahmed", 21, 90.0});
    students.push_back({"Sara", 19, 95.5});

    for (int i = 0; i < students.size(); i++) {
        cout << students[i].name << " "
             << students[i].age << " "
             << students[i].marks << endl;
    }
}
```

Output:

```plaintext
Ali 20 85.5
Ahmed 21 90 95.5
Sara 19 95.5
```

**Samjho:**

```cpp
vector<Student> students;
```

Iska matlab hai ke humne `Student` type ke objects ka vector banaya hai.

```cpp
students.push_back({"Ali", 20, 85.5});
```

Is statement se ek naya `Student` object vector ke end mein add hota hai.

Yahan `push_back()` object ko vector mein add karne ke liye use hota hai.

## **2. Accessing and Updating Structs in Vector**

Vector ke objects ko access aur modify karna simple hai.

```cpp
vector<Student> students = {
    {"Ali", 20, 85.5},
    {"Ahmed", 21, 90.0}
};

students[0].marks = 95.0;

students[1].age = 22;

cout << students[0].marks << endl;
cout << students[1].age << endl;
```

Output:

```plaintext
95
22
```

Yahan:

```cpp
students[0]
```

Pehla `Student` object hai.

```cpp
students[0].marks
```

Pehle student ke marks hain.

Bilkul array of structs ki tarah hi access hota hai.

## **3. Range-Based For Loop with Structs**

C++ mein range-based for loop se vector ke elements easily traverse kar sakte hain.

```cpp
vector<Student> students = {
    {"Ali", 20, 85.5},
    {"Ahmed", 21, 90.0},
    {"Sara", 19, 95.5}
};

for (Student s : students) {
    cout << s.name << " " << s.marks << endl;
}
```

Lekin yahan ek important baat hai:

```cpp
for (Student s : students)
```

Ismein har iteration par object ki copy banti hai.

Agar sirf data read karna hai toh better approach:

```cpp
for (const Student& s : students) {
    cout << s.name << " " << s.marks << endl;
}
```

Ismein:

- `&` ki wajah se object copy nahi hota.
- `const` ki wajah se object modify nahi kar sakte.

Agar objects modify karne hon:

```cpp
for (Student& s : students) {
    s.marks += 5;
}
```

Yahan reference use hone ki wajah se original vector ke objects update honge.

## **4. Sorting Vector of Structs**

Ab interesting part: structs ko sort kaise karte hain?

Suppose humare paas students hain aur humein unhein marks ke according ascending order mein sort karna hai.

C++ STL mein `sort()` function available hai.

Header:

```cpp
#include <algorithm>
```

Example:

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

struct Student {
    string name;
    int age;
    float marks;
};

int main() {
    vector<Student> students = {
        {"Ali", 20, 85.5},
        {"Ahmed", 21, 90.0},
        {"Sara", 19, 75.5}
    };

    sort(students.begin(), students.end(),
        [](const Student& a, const Student& b) {
            return a.marks < b.marks;
        }
    );

    for (const Student& s : students) {
        cout << s.name << " " << s.marks << endl;
    }
}
```

Output:

```plaintext
Sara 75.5
Ali 85.5
Ahmed 90
```

Ab is code ko detail mein samajhte hain.

### **What is a Lambda Function?**

Yeh syntax:

```cpp
[](const Student& a, const Student& b) {
    return a.marks < b.marks;
}
```

Ek **lambda function** hai.

Lambda ek chhota anonymous function hota hai, yani aisa function jiska naam define nahi kiya gaya.

`sort()` ko batana hota hai ke do objects mein se kaunsa pehle aana chahiye.

```cpp
return a.marks < b.marks;
```

Iska matlab:

- Agar `a` ke marks `b` se kam hain, toh `a` pehle aayega.
- Warna `b` pehle aayega.

Yeh ascending order hai.

### **Descending Order**

Agar highest marks wala student pehle chahiye:

```cpp
sort(students.begin(), students.end(),
    [](const Student& a, const Student& b) {
        return a.marks > b.marks;
    }
);
```

Ab comparison reverse ho gaya.

**Golden Rule:**

```cpp
a.marks < b.marks
```

Ascending order.

```cpp
a.marks > b.marks
```

Descending order.

## **5. Sorting by Multiple Conditions**

Real-world problems mein kabhi ek se zyada conditions hoti hain.

Suppose:

1. Students ko marks ke descending order mein sort karna hai.
2. Agar do students ke marks equal hon, toh name ke alphabetical order mein sort karna hai.

Code:

```cpp
sort(students.begin(), students.end(),
    [](const Student& a, const Student& b) {

        if (a.marks != b.marks) {
            return a.marks > b.marks;
        }

        return a.name < b.name;
    }
);
```

Explanation:

```cpp
if (a.marks != b.marks)
```

Agar marks different hain toh marks compare honge.

```cpp
return a.marks > b.marks;
```

Higher marks pehle.

Agar marks equal hon toh:

```cpp
return a.name < b.name;
```

Alphabetically pehle aane wala name pehle.

Is tarah hum multiple sorting conditions define kar sakte hain.

## **6. Searching in Vector of Structs**

Ab suppose humein kisi particular student ko ID ke through search karna hai.

Simple linear search use kar sakte hain.

```cpp
#include <iostream>
#include <vector>
using namespace std;

struct Student {
    int id;
    string name;
    float marks;
};

int main() {
    vector<Student> students = {
        {101, "Ali", 85.5},
        {102, "Ahmed", 90.0},
        {103, "Sara", 95.5}
    };

    int target = 102;
    bool found = false;

    for (const Student& s : students) {

        if (s.id == target) {
            cout << "Student Found!" << endl;
            cout << s.name << endl;
            cout << s.marks << endl;

            found = true;
            break;
        }
    }

    if (!found) {
        cout << "Student Not Found!";
    }
}
```

Output:

```plaintext
Student Found!
Ahmed
90
```

### **Dry Run**

Target:

```cpp
int target = 102;
```

| Iteration | Student ID | Comparison         |
| --------- | ---------- | ------------------ |
| 1         | 101        | 101 == 102 → false |
| 2         | 102        | 102 == 102 → true  |

Match milte hi:

```cpp
found = true;
break;
```

Loop terminate ho jata hai.

Time complexity:

- Best case: \\(O(1)\\)
- Worst case: \\(O(n)\\)

## **7. Using&#x20;**`find_if()`**&#x20;with Structs**

STL mein `find_if()` bhi available hai.

Yeh kisi condition ke according element search karta hai.

Header:

```cpp
#include <algorithm>
```

Example:

```cpp
auto it = find_if(
    students.begin(),
    students.end(),
    [](const Student& s) {
        return s.id == 102;
    }
);
```

Explanation:

- `students.begin()` = searching ka starting point.
- `students.end()` = searching ka ending point.
- Lambda = searching condition.

Agar student mil jaye toh iterator us object ko point karega.

Agar na mile toh iterator `students.end()` ke equal hoga.

Complete example:

```cpp
auto it = find_if(
    students.begin(),
    students.end(),
    [](const Student& s) {
        return s.id == 102;
    }
);

if (it != students.end()) {
    cout << it->name << endl;
    cout << it->marks << endl;
}
else {
    cout << "Not Found";
}
```

Yahan:

```cpp
it->name
```

Iterator ke through struct member access kar raha hai.

`it->name` ko conceptually `(*it).name` bhi likh sakte hain.

## **8. Sorting and Searching Complexity**

| Operation              | Time Complexity      |
| ---------------------- | -------------------- |
| Vector indexing `v[i]` | \\(O(1)\\)           |
| `push_back()`          | Amortized \\(O(1)\\) |
| Linear search          | \\(O(n)\\)           |
| `find_if()`            | \\(O(n)\\)           |
| `sort()`               | \\(O(n\log n)\\)     |
| Vector traversal       | \\(O(n)\\)           |

Note: `push_back()` kabhi vector ki capacity grow hone par \\(O(n)\\) work kar sakta hai, lekin multiple insertions par iska amortized cost \\(O(1)\\) hota hai.

## **9. Real-World Example: Student Management System**

Ab hum previous concepts combine karte hain.

Requirements:

1. Student ka ID, name aur marks store karna.
2. Multiple students ka data vector mein rakhna.
3. Students display karna.
4. Highest marks wale student ko find karna.
5. Marks ke according students sort karna.

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

struct Student {
    int id;
    string name;
    float marks;
};

void displayStudents(const vector<Student>& students) {

    for (const Student& s : students) {
        cout << "ID: " << s.id << endl;
        cout << "Name: " << s.name << endl;
        cout << "Marks: " << s.marks << endl;
        cout << "----------------" << endl;
    }
}

int main() {

    vector<Student> students = {
        {101, "Ali", 85.5},
        {102, "Ahmed", 90.0},
        {103, "Sara", 95.5},
        {104, "Usman", 80.0}
    };

    cout << "Original Records:\n";
    displayStudents(students);

    sort(students.begin(), students.end(),
        [](const Student& a, const Student& b) {
            return a.marks > b.marks;
        }
    );

    cout << "\nSorted Records:\n";
    displayStudents(students);

    cout << "\nTop Student:\n";

    if (!students.empty()) {
        cout << students[0].name << endl;
        cout << students[0].marks << endl;
    }

    return 0;
}
```

### **Is program mein kya use hua?**

| Concept         | Usage                                |
| --------------- | ------------------------------------ |
| Struct          | Student data organize karna          |
| Vector          | Multiple student objects store karna |
| Function        | Records display karna                |
| Const reference | Unnecessary copying avoid karna      |
| Lambda          | Sorting condition define karna       |
| Sort            | Marks ke according ordering          |
| Vector indexing | Top student access karna             |

Ek important observation:

Humne vector ko descending order mein sort kiya hai. Isliye sorting ke baad `students[0]` highest marks wala student hai.

Agar vector empty ho toh `[0]` access nahi karna chahiye. Isi liye `empty()` check kiya hai.

## **10. Common Mistakes**

**Mistake 1: Vector mein wrong type**

```cpp
vector<int> students;
students.push_back({"Ali", 20, 90});
```

Error kyunki vector `int` objects store kar raha hai, `Student` objects nahi.

Correct:

```cpp
vector<Student> students;
```

**Mistake 2: Range-based loop mein copy**

```cpp
for (Student s : students) {
    s.marks = 100;
}
```

Yahan `s` copy hai. Original vector modify nahi hoga.

Correct:

```cpp
for (Student& s : students) {
    s.marks = 100;
}
```

**Mistake 3:&#x20;**`find_if()`**&#x20;result check na karna**

```cpp
auto it = find_if(...);

cout << it->name;
```

Agar element nahi mila toh `it` end iterator hoga. Usay dereference karna invalid hai.

Correct:

```cpp
if (it != students.end()) {
    cout << it->name;
}
```

**Mistake 4: Sorting condition incorrect hona**

```cpp
return a.marks <= b.marks;
```

Comparator mein `<=` use nahi karna chahiye. Sorting comparator ko strict weak ordering satisfy karni hoti hai.

Correct:

```cpp
return a.marks < b.marks;
```

## **11. Practice Questions**

Pehle khud solve karna. Solutions abhi nahi de raha.

### **Q1. Vector of Structs**

`Product` struct banao:

- `int id`
- `string name`
- `float price`

5 products ka vector banao aur unki information display karo.

### **Q2. Updating Records**

Q1 ke program mein:

- Third product ki price update karo.
- Fifth product ka name change karo.
- Updated records display karo.

### **Q3. Sorting**

Students ke vector ko:

1. Marks ascending order mein sort karo.
2. Marks descending order mein sort karo.
3. Equal marks ki situation mein names alphabetically sort karo.

### **Q4. Searching**

Student ID input lo aur vector mein us student ko search karo.

Agar mil jaye toh complete information display karo, warna `Not Found`.

### **Q5. Highest and Lowest**

Vector mein highest aur lowest marks wale students find karo.

Try karo ke unnecessary sorting ke baghair solution likho.

### **Q6. Frequency of Department**

`Employee` struct banao:

```cpp
struct Employee {
    int id;
    string name;
    string department;
};
```

Employees ka vector banao aur kisi given department mein kitne employees hain, count karo.

### **Q7. Mini Project — Product Inventory**

Ek simple inventory system banao jismein:

1. Product add kar sako.
2. All products display kar sako.
3. Product ID se search kar sako.
4. Product ki price update kar sako.
5. Price ke according products sort kar sako.

## **12. Part 6 Revision**

Aaj humne seekha:

- `vector<StructName>`
- `push_back()`
- Struct objects with range-based loops
- Reference vs const reference
- `sort()` with lambda
- Multiple sorting conditions
- Linear search
- `find_if()`
- Iterators
- Struct-based real-world management system