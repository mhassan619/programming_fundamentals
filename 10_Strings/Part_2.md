# **Part 2 — String Indexing & Traversal**

## **1. String indexing kya hoti hai?**

Suppose:

```
string name = "Hassan";
```

String ke andar har character ka apna index hota hai, bilkul arrays ki tarah.

**String: Hassan**

# **H** = [0]

# **a** = [1]

# **s** = [2]

# **s** = [3]

# **a** = [4]

# **n** = [5]

First character index 0 par aur last character index 5 par hai.

Example:

```
string name = "Hassan";

cout << name[0] << endl;
cout << name[1] << endl;
cout << name[5] << endl;
```

Output:

```
H
a
n
```

Same rule as arrays:

### Last Index = Length - 1

Agar string ki length 6 hai, valid indexes `0` se `5` tak honge.

## **2. String ki length kaise find karte hain?**

C++ string mein `.length()` aur `.size()` dono use kar sakte hain.

```
string name = "Hassan";

cout << name.length() << endl;
cout << name.size() << endl;
```

Output:

```
6
6
```

Dono equivalent hain.

Example:

```
string text = "Programming";

int len = text.length();

cout << len;
```

Output:

```
11
```

**Important distinction:** `length()` string ke characters ki count return karta hai, null terminator include nahi karta.

## **3. String Traversal**

Traversal ka matlab string ke har character ko one by one visit karna.

Example:

```
string name = "Hassan";

for(int i = 0; i < name.length(); i++)
{
    cout << name[i] << " ";
}
```

Output:

```
H a s s a n
```

Dry run:

| Iteration | `i` | `name[i]` |
| --------- | --- | --------- |
| 1         | 0   | H         |
| 2         | 1   | a         |
| 3         | 2   | s         |
| 4         | 3   | s         |
| 5         | 4   | a         |
| 6         | 5   | n         |

General pattern:

```
for(int i = 0; i < str.length(); i++)
{
    // str[i] par operation
}
```

Ye string problems ka fundamental pattern hai.

## **4. Range-based for loop**

C++ mein string traverse karne ka ek aur easy method hai.

```
string name = "Hassan";

for(char ch : name)
{
    cout << ch << " ";
}
```

Output:

```
H a s s a n
```

Yahan:

```
char ch
```

har iteration mein string ka current character receive karta hai.

Compare:

**Index-based loop:**

```
for(int i = 0; i < name.length(); i++)
{
    cout << name[i];
}
```

**Range-based loop:**

```
for(char ch : name)
{
    cout << ch;
}
```

Index-based loop tab use karo jab tumhein position bhi chahiye. Range-based loop tab useful hai jab sirf characters par kaam karna ho.

## **5. Individual characters modify karna**

Strings mutable hoti hain, yani unke characters change kar sakte ho.

```
string name = "Hassan";

name[0] = 'M';

cout << name;
```

Output:

```
Massan
```

Yahan sirf index `0` ka character change hua.

Another example:

```
string word = "hello";

word[0] = 'H';
word[1] = 'A';

cout << word;
```

Output:

```
HAllo
```

**Important:** Index valid hona chahiye. Invalid index par access ya modification karna safe nahi.

## **6. String mein characters count karna**

Ab ek practical problem solve karte hain.

**Problem:** String mein kitne vowels hain?

Example:

```
Programming
```

Vowels: `o`, `a`, `i`

Answer: 3

Code:

```
string str = "Programming";

int count = 0;

for(int i = 0; i < str.length(); i++)
{
    if(str[i] == 'a' || str[i] == 'e' ||
       str[i] == 'i' || str[i] == 'o' ||
       str[i] == 'u')
    {
        count++;
    }
}

cout << count;
```

Output:

```
3
```

Yahan humne lowercase vowels check kiye hain. Uppercase handle karne ke liye uppercase conditions bhi add karni hongi, ya character ko lowercase mein convert kar sakte hain.

## **7. Uppercase aur lowercase conversion**

C++ mein `<cctype>` header ke functions use kar sakte hain:

```
#include <cctype>
```

`toupper()` character ko uppercase karta hai.

```
char ch = 'a';

cout << char(toupper(ch));
```

Output:

```
A
```

`tolower()` character ko lowercase karta hai.

```
char ch = 'H';

cout << char(tolower(ch));
```

Output:

```
h
```

Complete string ko uppercase karna:

```
#include <iostream>
#include <string>
#include <cctype>
using namespace std;

int main()
{
    string str = "Hello World";

    for(int i = 0; i < str.length(); i++)
    {
        str[i] = char(toupper(static_cast<unsigned char>(str[i])));
    }

    cout << str;
}
```

Output:

```
HELLO WORLD
```

Yahan `static_cast<unsigned char>` character conversion ko safe banane mein help karta hai, especially jab `char` signed ho aur non-ASCII character values involved hon. Hum abhi basic English characters par focus kar rahe hain.

## **8. Reverse String — Two Methods**

Ab ek important problem.

Input:

```
Hassan
```

Expected:

```
nassaH
```

### **Method 1: Reverse traversal**

```
string str = "Hassan";

for(int i = str.length() - 1; i >= 0; i--)
{
    cout << str[i];
}
```

Output:

```
nassaH
```

**Dry run:**

| `i` | Character |
| --- | --------- |
| 5   | n         |
| 4   | a         |
| 3   | s         |
| 2   | s         |
| 1   | a         |
| 0   | H         |

Yahan original string modify nahi hoti. Hum sirf reverse order mein print kar rahe hain.

### **Method 2: In-place reversal**

Ab actual string ko modify karte hain.

```
string str = "Hassan";

int left = 0;
int right = str.length() - 1;

while(left < right)
{
    swap(str[left], str[right]);

    left++;
    right--;
}

cout << str;
```

Output:

```
nassaH
```

Is method mein two pointers use hue, bilkul array reversal ki tarah.

Complexity:

| Method            | Time       | Extra Space |
| ----------------- | ---------- | ----------- |
| Reverse traversal | \\(O(n)\\) | \\(O(1)\\)  |
| In-place reversal | \\(O(n)\\) | \\(O(1)\\)  |

Note: Dono methods mein output ya string storage ke liye alag copy create nahi ki gayi.

## **9. Palindrome String**

Palindrome wo string hoti hai jo forward aur backward same ho.

Examples:

- `madam`
- `level`
- `radar`

Non-palindrome:

- `hello`
- `programming`

Code:

```
bool isPalindrome(string str)
{
    int left = 0;
    int right = str.length() - 1;

    while(left < right)
    {
        if(str[left] != str[right])
        {
            return false;
        }

        left++;
        right--;
    }

    return true;
}
```

Example:

```
cout << isPalindrome("madam");
```

Output:

```
1
```

### **Dry Run**

String: `madam`

| Left index | Right index | Comparison |
| ---------- | ----------- | ---------- |
| 0          | 4           | m == m     |
| 1          | 3           | a == a     |
| 2          | 2           | Stop       |

Saari comparisons successful hain, isliye `true` return hoga.

**Important:** Ye function case-sensitive hai aur spaces/punctuation ignore nahi karta. `"Madam"` aur `"nurses run"` ko normalized form mein check karna ek separate problem hai.

# **10. Complexity Revision**

| Operation         | Time Complexity |
| ----------------- | --------------- |
| `str[i]` access   | \\(O(1)\\)      |
| `str.length()`    | \\(O(1)\\)      |
| Full traversal    | \\(O(n)\\)      |
| Vowel counting    | \\(O(n)\\)      |
| Reverse traversal | \\(O(n)\\)      |
| In-place reversal | \\(O(n)\\)      |
| Palindrome check  | \\(O(n)\\)      |

# **11. Practice Problems**

Ab tumhari turn. Pehle khud solve karna, main solutions tab explain karunga jab tum apna attempt bhejoge.

**Q1. Character Access**

```
string str = "Programming";
```

First, third aur last character print karo.

**Q2. Length**

User se string input lo aur uski length print karo.

**Q3. Count Vowels**

Function banao jo string mein total vowels count kare. Uppercase aur lowercase dono handle hone chahiye.

**Q4. Count Digits**

String mein kitne digit characters hain, count karo.

Example:

```
abc123xyz45
```

Expected: `5`

Hint: `isdigit()` function explore karo.

**Q5. Reverse String**

String ko in-place reverse karo, extra string create kiye baghair.

**Q6. Palindrome**

Function banao jo check kare ke string palindrome hai ya nahi.

**Q7. Tricky Dry Run**

```
string str = "Hello";

for(int i = 0; i < str.length(); i++)
{
    if(i % 2 == 0)
    {
        str[i] = '*';
    }
}

cout << str;
```

Output predict karo aur explain karo ke loop original string ko kaise modify kar raha hai.

**Q8. Interview Challenge**

Ek function likho jo string mein uppercase letters, lowercase letters aur digits separately count kare.

Example:

```
Hello123WORLD
```

Part 2 Complete

**Aaj ke 5 important concepts:**

1. Strings ki indexing bhi zero se start hoti hai.
2. `.length()` aur `.size()` equivalent hain.
3. Strings ke characters modify kiye ja sakte hain.
4. Two pointers se reverse aur palindrome efficiently solve hote hain.
5. `toupper()`, `tolower()` aur `isdigit()` character operations ke useful functions hain.