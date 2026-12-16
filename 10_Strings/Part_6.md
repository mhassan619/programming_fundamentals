# **Part 6 — Strings Final Revision**

## **1. Complete Chapter Revision**

Sab se pehle poore chapter ke important concepts revise karte hain.

### **A. String Fundamentals**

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

Important points:

- `string` multiple characters store karti hai.
- `#include <string>` use hota hai.
- Indexing zero se start hoti hai.
- Last index = `length() - 1`.
- `cin >> str` whitespace par stop karta hai.
- `getline(cin, str)` complete line read karta hai.

### **B. String Traversal**

Index-based traversal:

```
for(int i = 0; i < str.length(); i++)
{
    cout << str[i];
}
```

Range-based traversal:

```
for(char ch : str)
{
    cout << ch;
}
```

Difference:

- Index-based: jab position chahiye.
- Range-based: jab sirf characters process karne hon.

### **C. String Modification**

```
string str = "Hello";

str[0] = 'Y';

cout << str;
```

Output:

```
Yello
```

Strings mutable hoti hain.

### **D. Important String Functions**

| Function      | Purpose               |
| ------------- | --------------------- |
| `length()`    | Length                |
| `size()`      | Length                |
| `append()`    | End mein add          |
| `push_back()` | Character add         |
| `pop_back()`  | Last character remove |
| `substr()`    | Portion extract       |
| `find()`      | Search                |
| `erase()`     | Remove                |
| `insert()`    | Insert                |
| `replace()`   | Replace               |
| `compare()`   | Compare               |
| `empty()`     | Empty check           |
| `clear()`     | String empty          |

### **E. C-style Strings**

```
char str[] = "Hello";
```

Memory representation:

```
H  e  l  l  o  \0
```

Important:

- C-style string null terminator par end hoti hai.
- `strlen()` null terminator ko count nahi karta.
- `sizeof()` actual array ka total size batata hai.
- `strcmp()` zero return kare to strings equal hoti hain.
- `strcpy()` copy aur `strcat()` concatenate karta hai.

### **F. Important Problem-Solving Patterns**

| Pattern               | Use                        |
| --------------------- | -------------------------- |
| Frequency array       | Character counting         |
| Two pointers          | Palindrome, reverse        |
| Visited array         | Duplicate removal          |
| Frequency + traversal | First unique character     |
| Substring search      | Pattern finding            |
| Sliding window        | Longest substring problems |

# **2. Conceptual Assessment**

Ab dekhte hain concepts kitne clear hain.

Har question ka answer khud dena.

**Q1.** `string` aur `char[]` mein fundamental difference kya hai?

**Q2.** C-style string mein `'\0'` kyun zaroori hota hai?

**Q3.** `str.length()` aur `sizeof(str)` mein kya difference hai?

**Q4.** `cin >> str` aur `getline(cin, str)` mein kya difference hai?

**Q5.** `substr()` original string modify karta hai ya new string return karta hai?

**Q6.** `find()` agar substring locate na kar sake to kya return karta hai?

**Q7.** `str[0]` aur `*(str + 0)` equivalent kyun hain?

**Q8.** Anagram check karne ke liye frequency array kaise help karta hai?

**Q9.** Palindrome check mein two pointers ka kya role hai?

**Q10.** Frequency counting ke liye nested loops ki bajaye frequency array use karne ka advantage kya hai?

# **3. Output-Based Tricky Questions**

Careful dry run required

In questions mein code execute karne se pehle output predict karna.

### **Q11 — Indexing**

```
string str = "Programming";

cout << str[0] << endl;
cout << str[3] << endl;
cout << str[str.length() - 1] << endl;
```

### **Q12 — Modification**

```
string str = "Hello";

str[0] = 'Y';
str[4] = 'i';

cout << str;
```

### **Q13 — Substring**

```
string str = "Programming";

cout << str.substr(3, 4);
```

### **Q14 — Find**

```
string str = "banana";

cout << str.find('a') << endl;
cout << str.find('z');
```

Second output ko exact numeric value assume mat karna; `string::npos` ki meaning identify karna.

### **Q15 — Erase and Insert**

```
string str = "abcdef";

str.erase(2, 2);

str.insert(2, "XY");

cout << str;
```

### **Q16 — Replace**

```
string str = "I like Java";

str.replace(7, 4, "C++");

cout << str;
```

### **Q17 — Loop**

```
string str = "Hello";

for(int i = 0; i < str.length(); i += 2)
{
    cout << str[i];
}
```

### **Q18 — Range-Based Loop**

```
string str = "CAT";

for(char ch : str)
{
    cout << char(ch + 1);
}
```

# **4. Debugging Assessment**

Ab tumhein code diya jayega. Identify karo ke problem kya hai aur correct code likho.

### **Q19 — Off-by-One Error**

```
string str = "Hello";

for(int i = 0; i <= str.length(); i++)
{
    cout << str[i];
}
```

### **Q20 — Input Bug**

```
int age;
string name;

cin >> age;
getline(cin, name);

cout << name;
```

Is code mein name properly read kyun nahi ho raha?

### **Q21 — Maximum Character Frequency**

```
string str = "banana";

int freq[256];

for(int i = 0; i < str.length(); i++)
{
    freq[str[i]]++;
}
```

Is code mein kya issue hai?

### **Q22 — Palindrome Bug**

```
bool isPalindrome(string str)
{
    int left = 0;
    int right = str.length();

    while(left < right)
    {
        if(str[left] != str[right])
            return false;

        left++;
        right--;
    }

    return true;
}
```

Is function mein error identify karo.

# **5. Coding Master Assessment**

Ab actual programming questions.

Inhein easy se difficult order mein arrange kiya hai.

## **Level 1 — Foundation**

**Q23. String Length**

User se complete sentence input lo aur uski length print karo.

**Q24. Count Vowels**

String mein total vowels count karo. Uppercase aur lowercase dono handle karna.

**Q25. Reverse String**

String ko in-place reverse karo, extra string create kiye baghair.

## **Level 2 — Intermediate**

**Q26. Palindrome**

Function banao jo check kare ke string palindrome hai ya nahi.

Example:

```
madam → Palindrome
hello → Not Palindrome
```

**Q27. Remove Duplicates**

String ke duplicate characters remove karo, first occurrence preserve karte hue.

**Q28. Character Frequency**

Har character ki frequency calculate karo aur repeated characters ko sirf ek baar print karo.

**Q29. Anagram**

Do strings check karo ke anagrams hain ya nahi.

**Q30. First Non-Repeating Character**

String ka pehla unique character find karo.

## **Level 3 — Advanced**

**Q31. Reverse Words**

```
Input:  I love programming
Output: programming love I
```

**Q32. Most Frequent Character**

String ka most frequent character return karo. Tie hone par first appearing character choose karo.

**Q33. String Rotation**

Check karo ke ek string doosri string ki rotation hai ya nahi.

**Q34. Remove Character**

Given character ki tamam occurrences remove karo, `erase()` use kiye baghair.

## **Level 4 — Interview Challenge**

**Q35. Longest Substring Without Repeating Characters**

```
Input: abcabcbb
Output: 3
```

Longest substring: `"abc"`.

**Q36. Longest Common Prefix**

Given strings:

```
flower
flow
flight
```

Expected:

```
fl
```

**Q37. Valid Palindrome**

Check karo ke string palindrome hai ya nahi, lekin spaces aur punctuation ignore karne hain aur uppercase/lowercase ko same treat karna hai.

Example:

```
A man, a plan, a canal: Panama
```

Expected: `true`.

# **6. Time & Space Complexity Assessment**

In problems ki time complexity identify karo:

| Question | Operation                                          |
| -------- | -------------------------------------------------- |
| Q38      | String indexing                                    |
| Q39      | Complete string traversal                          |
| Q40      | Palindrome using two pointers                      |
| Q41      | Frequency counting using nested loops              |
| Q42      | Frequency counting using fixed-size array          |
| Q43      | First non-repeating character using two traversals |
| Q44      | Reverse words using vector                         |
| Q45      | Anagram using frequency array                      |

Har question ke liye time aur auxiliary space complexity dono batao.


# **Strings — Deep Revision**

Tumne is chapter mein fundamentals se lekar interview-level patterns tak cover kar liye hain.\
**Lekin chapter complete hona aur mastery prove hona alag cheezein hain.** Mastery tumhari practice se establish hogi.