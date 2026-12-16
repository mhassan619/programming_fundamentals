# **Part 3 — Important String Functions**

## **1.&#x20;**`append()`**&#x20;— String ke end mein add karna**

Suppose:

```
string str = "Hello";
```

Ab humein `" World"` add karna hai.

```
str.append(" World");

cout << str;
```

Output:

```
Hello World
```

`append()` original string ko modify karta hai.

Iska alternative:

```
str += " World";
```

Dono ka basic purpose same hai.

**Example:**

```
string name = "Muhammad";

name.append(" Hassan");
name.append(" Khan");

cout << name;
```

Output:

```
Muhammad Hassan Khan
```

## **2.&#x20;**`push_back()`**&#x20;— Single character add karna**

Agar sirf ek character end mein add karna ho:

```
string str = "Hell";

str.push_back('o');

cout << str;
```

Output:

```
Hello
```

Notice:

- `append()` string ya character sequence add karta hai.
- `push_back()` ek character add karta hai.

Similarly, `pop_back()` last character remove karta hai:

```
string str = "Hello";

str.pop_back();

cout << str;
```

Output:

```
Hell
```

## **3.&#x20;**`substr()`**&#x20;— String ka portion extract karna**

Very important

`substr()` kisi string ka specific portion return karta hai.

Syntax:

```
str.substr(startIndex, length);
```

Example:

```
string str = "Programming";

string result = str.substr(0, 4);

cout << result;
```

Output:

```
Prog
```

Samjho:

- Starting index = 0
- Length = 4
- Characters = P, r, o, g

**Substring visualization**

- **P**  |  **r**  |  **o**  |  **g**
-   0    |    1    |    2    |    3

- **r**  |  **a**  |  **m**  |  **m**  |  **i**  |  **n**  |  **g**
-   4    |    5    |    6    |    7    |    8    |    9    |    10

First Line characters are selected by substr(0, 4).

Another example:

```
string str = "Programming";

cout << str.substr(3, 4);
```

Output:

```
gram
```

Yahan index 3 se 4 characters extract honge.

**Important:** `substr()` original string modify nahi karta. Ye ek new string return karta hai.

## **4.&#x20;**`find()`**&#x20;— Substring ya character search karna**

Suppose:

```
string str = "I love programming";
```

Humein `"programming"` ka starting index find karna hai.

```
int position = str.find("programming");

cout << position;
```

Output:

```
7
```

Kyun ke `programming` index 7 se start ho raha hai.

Character bhi search kar sakte hain:

```
string str = "Hassan";

cout << str.find('s');
```

Output:

```
2
```

### **Agar value exist na kare?**

```
string str = "Hello";

cout << str.find("World");
```

`find()` not-found case mein `string::npos` return karta hai.

Isliye correct checking:

```
if(str.find("World") == string::npos)
{
    cout << "Not Found";
}
else
{
    cout << "Found";
}
```

**Golden rule:** `find()` ke result ko `-1` se compare karne ke bajaye `string::npos` use karo.

## **5.&#x20;**`erase()`**&#x20;— Characters remove karna**

Syntax:

```
str.erase(position, length);
```

Example:

```
string str = "Hello World";

str.erase(5, 6);

cout << str;
```

Output:

```
Hello
```

Explanation:

- Starting position = 5
- Remove length = 6
- Removed portion = `" World"`

### **Sirf ek character remove karna**

```
string str = "Hassan";

str.erase(2, 1);

cout << str;
```

Output:

```
Hasan
```

### **Last character remove karna**

```
string str = "Hello";

str.pop_back();

cout << str;
```

Output:

```
Hell
```

`pop_back()` empty string par call nahi karna chahiye.

## **6.&#x20;**`insert()`**&#x20;— Beech mein characters add karna**

Syntax:

```
str.insert(position, value);
```

Example:

```
string str = "HelloWorld";

str.insert(5, " ");

cout << str;
```

Output:

```
Hello World
```

Another example:

```
string str = "Hassan";

str.insert(0, "Mr. ");

cout << str;
```

Output:

```
Mr. Hassan
```

Yahan position 0 ka matlab beginning mein insertion.

## **7.&#x20;**`replace()`**&#x20;— Existing portion replace karna**

Syntax:

```
str.replace(position, length, newString);
```

Example:

```
string str = "I like Java";

str.replace(7, 4, "C++");

cout << str;
```

Output:

```
I like C++
```

Explanation:

- Position 7 se start.
- 4 characters remove.
- Unki jagah `"C++"` insert.

Another example:

```
string str = "Hello World";

str.replace(6, 5, "Hassan");

cout << str;
```

Output:

```
Hello Hassan
```

## **8.&#x20;**`compare()`**&#x20;— Strings compare karna**

Hum pehle `==` aur `<` use kar chuke hain.

`compare()` bhi strings compare karne ke liye use hota hai.

```
string a = "Apple";
string b = "Apple";

cout << a.compare(b);
```

Output:

```
0
```

General rules:

| Result         | Meaning                                |
| -------------- | -------------------------------------- |
| `0`            | Strings equal                          |
| Negative value | First string lexicographically smaller |
| Positive value | First string lexicographically greater |

Example:

```
string a = "Apple";
string b = "Banana";

if(a.compare(b) < 0)
{
    cout << "Apple comes first";
}
```

Output:

```
Apple comes first
```

Practical code mein equality ke liye `==` usually zyada readable hota hai.

## **9.&#x20;**`empty()`**&#x20;aur&#x20;**`clear()`

Ye dono bhi useful functions hain.

`empty()`

Check karta hai ke string empty hai ya nahi.

```
string str = "";

if(str.empty())
{
    cout << "String is empty";
}
```

Output:

```
String is empty
```

`clear()`

String ke tamam characters remove kar deta hai.

```
string str = "Programming";

str.clear();

cout << str.length();
```

Output:

```
0
```

# **10. Complete Functions Summary**

| Function      | Purpose                    |
| ------------- | -------------------------- |
| `length()`    | String ki length           |
| `size()`      | String ki length           |
| `append()`    | End mein string add        |
| `push_back()` | End mein character add     |
| `pop_back()`  | Last character remove      |
| `substr()`    | Portion extract            |
| `find()`      | Search                     |
| `erase()`     | Remove portion             |
| `insert()`    | Insert portion             |
| `replace()`   | Replace portion            |
| `compare()`   | Lexicographical comparison |
| `empty()`     | Empty check                |
| `clear()`     | Entire string empty        |

# **11. Combined Dry Run**

Ab ek code mein multiple functions use karte hain.

```
#include <iostream>
#include <string>
using namespace std;

int main()
{
    string str = "Hello";

    str.append(" World");

    str.insert(5, "!");

    str.erase(5, 1);

    str.replace(6, 5, "Hassan");

    cout << str << endl;

    cout << str.substr(6, 6) << endl;

    cout << str.find("Hassan");
}
```

**Tumhara task:** Har statement ke baad string ki updated value calculate karo.

# **12. Practice Problems**

Ab ye questions independently solve karo.

**Q1 — Substring**

```
string str = "Programming";
```

`substr()` use karke `"gram"` extract karo.

**Q2 — Search**

Ek string mein `"C++"` search karo. Agar exist kare to uska index print karo, warna `Not Found`.

**Q3 — Remove Spaces**

```
Hello World Programming
```

`erase()` ya loop use karke spaces remove karo.

Expected:

```
HelloWorldProgramming
```

**Q4 — Replace**

```
string str = "I love Python";
```

`Python` ko `C++` se replace karo.

**Q5 — Insert**

```
string str = "HelloWorld";
```

Beech mein space insert karke `Hello World` banao.

**Q6 — Count Occurrences**

`find()` use karke string mein character `'a'` ki total occurrences count karo.

Hint: `find()` ka starting position argument bhi hota hai:

```
str.find('a', position);
```

**Q7 — Tricky Dry Run**

```
string str = "Programming";

str.erase(3, 4);

str.insert(3, "XYZ");

cout << str;
```

Output kya hoga?

**Q8 — Interview Challenge**

Ek function banao:

```
string removeCharacter(string str, char target);
```

Jo string se target character ki tamam occurrences remove karke new string return kare.

Example:

```
Input:  programming
Target: m
Output: prograing
```

Part 3 Complete

## **Aaj ke 3 important concepts**

1. `substr()` new string return karta hai; original modify nahi karta.
2. `erase()`, `insert()` aur `replace()` original string modify karte hain.
3. `find()` unsuccessful search par `string::npos` return karta hai.