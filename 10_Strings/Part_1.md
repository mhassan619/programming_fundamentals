# **Chapter 10 — Strings: Complete Roadmap**

Is chapter ko bhi unnecessarily lengthy nahi banayenge. **Exactly 6 parts** mein complete karenge.

| Part | Topics                                                         |
| ---- | -------------------------------------------------------------- |
| 1    | String Fundamentals, Declaration, Initialization, Input/Output |
| 2    | String Indexing, Traversal, Length, Modification               |
| 3    | Important String Functions & Operations                        |
| 4    | Character Arrays vs `string`, Memory & Common Bugs             |
| 5    | String Problem-Solving Patterns & Interview Problems           |
| 6    | Final Revision & Master Assessment                             |

# **Part 1 — String Fundamentals**

## **1. String hoti kya hai?**

Suppose tumhein kisi student ka name store karna hai.

Agar hum normal `char` variable use karein:

```
char ch = 'A';
```

Ye sirf ek character store karega.

Lekin agar poora naam store karna ho:

```
Hassan
```

To humein multiple characters store karne honge.

C++ mein iske liye `string` use hoti hai.

```
#include <iostream>
#include <string>
using namespace std;

int main()
{
    string name = "Hassan";

    cout << name;
}
```

Output:

```
Hassan
```

**Important distinction:**

| Data Type | Stores                 |
| --------- | ---------------------- |
| `char`    | Single character       |
| `string`  | Sequence of characters |
| `int`     | Integer                |
| `double`  | Decimal number         |

Notice:

```
char grade = 'A';
string name = "Hassan";
```

- `char` ke liye single quotes `' '` use hote hain.
- `string` ke liye double quotes `" "` use hote hain.

## **2. String declaration aur initialization**

Different ways:

**Method 1: Direct initialization**

```
string name = "Hassan";
```

**Method 2: Direct syntax**

```
string name("Hassan");
```

**Method 3: Empty string**

```
string name = "";
```

**Method 4: Declaration, then assignment**

```
string name;

name = "Hassan";
```

**Method 5: Copy initialization**

```
string first = "Hello";

string second = first;
```

Ab `second` mein bhi `"Hello"` hoga.

Unlike built-in arrays, `std::string` ko assignment ke through modify aur resize kiya ja sakta hai.

## **3. String input —&#x20;**`cin`

Suppose user se name lena hai:

```
string name;

cin >> name;

cout << name;
```

Input:

```
Hassan
```

Output:

```
Hassan
```

Lekin yahan ek important limitation hai.

Agar input ho:

```
Muhammad Hassan
```

To `cin` sirf:

```
Muhammad
```

read karega.

**Why?**

`cin >>` whitespace par input reading stop kar deta hai.

Whitespace mein spaces, tabs aur newlines shamil hain.

## **4. Full line input —&#x20;**`getline()`

Agar complete sentence ya full name read karna ho, to `getline()` use karte hain.

```
string name;

getline(cin, name);

cout << name;
```

Input:

```
Muhammad Hassan
```

Output:

```
Muhammad Hassan
```

Yahan `getline()` newline tak poori line read karta hai.

`cin`**&#x20;vs&#x20;**`getline()`

`cin >> name`

## **Muhammad**

First whitespace tak read karega.

`getline(cin, name)`

## **Muhammad Hassan**

Complete line read karega.

## **5. Important:&#x20;**`cin`**&#x20;ke baad&#x20;**`getline()`**&#x20;ka problem**

Ye beginner-level C++ ka bohat common issue hai.

Code:

```
int age;
string name;

cin >> age;

getline(cin, name);

cout << name;
```

Input:

```
20
Hassan
```

Expected output:

```
Hassan
```

Lekin aksar `name` empty read hota hai.

**Why?**

Jab tum `cin >> age` karte ho, to integer `20` read ho jata hai, lekin Enter press karne se jo newline `'\n'` input buffer mein aata hai, woh wahin reh jata hai.

Agla `getline()` usi newline ko read karke stop kar deta hai.

### **Solution:&#x20;**`cin.ignore()`

```
int age;
string name;

cin >> age;

cin.ignore();

getline(cin, name);

cout << age << endl;
cout << name;
```

Ab input:

```
20
Hassan
```

Output:

```
20
Hassan
```

**More robust version:**

Agar stream mein additional characters bhi ho sakte hain, to:

```
#include <limits>

cin.ignore(numeric_limits<streamsize>::max(), '\n');
```

Ye current line ke remaining characters ko newline tak discard karta hai.

## **6. String concatenation**

Do strings ko combine karna concatenation kehlata hai.

```
string first = "Muhammad";
string last = "Hassan";

string fullName = first + " " + last;

cout << fullName;
```

Output:

```
Muhammad Hassan
```

Yahan `+` operator strings ko join kar raha hai.

Aur `+=` bhi use kar sakte hain:

```
string name = "Muhammad";

name += " Hassan";

cout << name;
```

Output:

```
Muhammad Hassan
```

## **7. String comparison**

Strings ko compare bhi kar sakte hain.

```
string a = "Apple";
string b = "Apple";

if(a == b)
{
    cout << "Equal";
}
```

Output:

```
Equal
```

Different strings:

```
string a = "Apple";
string b = "Banana";

cout << (a == b);
```

Output:

```
0
```

C++ `string` comparison lexicographical order use karti hai, yani characters ke order ke mutabiq comparison hota hai.

Example:

```
string a = "Apple";
string b = "Banana";

if(a < b)
{
    cout << "Apple comes first";
}
```

Ye comparison case-sensitive hota hai.

For example, uppercase aur lowercase letters different characters hain.

# **8. First Dry Run Challenge**

Is code ko khud trace karo:

```
string first = "Hello";
string second = "World";

string result = first + " " + second;

result = result + "!";

cout << result;
```

Output kya hoga?

# **9. Practice Questions**

Ab ye questions independently attempt karo.

**Q1.** Ek string variable declare karo aur apna full name store karo.

**Q2.** User se ek single word input lo using `cin`.

**Q3.** User se complete sentence input lo using `getline()`.

**Q4.** Do strings input lo aur unko concatenate karke print karo.

**Q5.** Do strings compare karo aur check karo ke dono equal hain ya nahi.

**Q6. Tricky:** Is code ka output kya hoga?

```
string s = "Hello";

s = s + " World";

s += "!";

cout << s;
```

**Q7. Conceptual:** `cin >> name` aur `getline(cin, name)` mein actual difference kya hai? Aur `cin.ignore()` kyun use hota hai?

Part 1 — Complete

## **Aaj ke important takeaways**

1. `string` characters ki sequence store karti hai.
2. `cin` whitespace par reading stop karta hai.
3. `getline()` complete line read karta hai.
4. `cin.ignore()` pending newline ka issue solve karta hai.
5. `+` aur `+=` concatenation ke liye use hote hain.
6. `==` strings compare karne ke liye use hota hai.