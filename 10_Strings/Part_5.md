# **Part 5 — String Problem-Solving Patterns**

## **1. Character Frequency Counting**

Very important DSA pattern

Suppose tumhein ek string di gayi hai:

```
string str = "banana";
```

Question: Har character kitni baar appear hua hai?

Expected:

```
b = 1
a = 3
n = 2
```

### **Approach 1: Nested loops**

```
string str = "banana";

for(int i = 0; i < str.length(); i++)
{
    int count = 0;

    for(int j = 0; j < str.length(); j++)
    {
        if(str[i] == str[j])
        {
            count++;
        }
    }

    cout << str[i] << " = " << count << endl;
}
```

Problem: Ye repeated characters ko multiple times print karega.

For example, `a` ki frequency 3 baar print hogi.

Isko fix karne ke liye hum `visited` array use kar sakte hain.

```
#include <iostream>
#include <string>
using namespace std;

int main()
{
    string str = "banana";
    bool visited[256] = {false};

    for(int i = 0; i < str.length(); i++)
    {
        unsigned char ch = str[i];

        if(visited[ch])
            continue;

        int count = 0;

        for(int j = 0; j < str.length(); j++)
        {
            if(str[i] == str[j])
                count++;
        }

        cout << str[i] << " = " << count << endl;

        visited[ch] = true;
    }
}
```

Output:

```
b = 1
a = 3
n = 2
```

**Complexity:**

- Time: **`O(n^2)`**
- Extra space: `O(1)`, because frequency/visited storage has a fixed size of 256.

### **Approach 2: Frequency array**

Agar hum ASCII characters ke liye frequency count karna chahein, to array use kar sakte hain.

```
string str = "banana";

int freq[256] = {0};

for(int i = 0; i < str.length(); i++)
{
    unsigned char ch = str[i];
    freq[ch]++;
}

for(int i = 0; i < 256; i++)
{
    if(freq[i] > 0)
    {
        cout << char(i) << " = " << freq[i] << endl;
    }
}
```

Ab har character ki frequency efficiently calculate hogi.

**Complexity:**

- Time: `O(n + 256)`, effectively O(n).
- Extra space: `O(1)`, fixed-size frequency array.

Ye pattern bohat important hai. DSA mein hum isi idea ko hashing ke through bhi use karenge.

## **2. Anagram Check**

Popular interview question

Do strings anagrams tab hoti hain jab dono mein same characters same frequencies ke saath present hon, order different ho sakta hai.

Example:

```
listen
silent
```

Dono mein:

- l = 1
- i = 1
- s = 1
- t = 1
- e = 1
- n = 1

Therefore, they are anagrams.

### **Approach: Frequency counting**

```
#include <iostream>
#include <string>
using namespace std;

bool isAnagram(string a, string b)
{
    if(a.length() != b.length())
        return false;

    int freq[256] = {0};

    for(int i = 0; i < a.length(); i++)
    {
        unsigned char ch = a[i];
        freq[ch]++;
    }

    for(int i = 0; i < b.length(); i++)
    {
        unsigned char ch = b[i];
        freq[ch]--;
    }

    for(int i = 0; i < 256; i++)
    {
        if(freq[i] != 0)
            return false;
    }

    return true;
}

int main()
{
    cout << isAnagram("listen", "silent");
}
```

Output:

```
1
```

### **Dry Run**

Initially:

```
freq[l] = 0
```

First string `"listen"` process karne ke baad:

```
l = 1
i = 1
s = 1
t = 1
e = 1
n = 1
```

Second string `"silent"` process karne ke baad:

```
l = 0
i = 0
s = 0
t = 0
e = 0
n = 0
```

Sab frequencies zero hain, therefore anagram.

**Complexity:**

- Time: `O(n + 256)` = `O(n)`
- Extra space: `O(1)`

Note: Ye implementation case-sensitive hai aur ASCII characters ke liye hai. `"Listen"` aur `"silent"` ko anagram treat karne ke liye pehle case normalize karna hoga.

## **3. Remove Duplicate Characters**

Question:

Ek string mein se duplicate characters remove karo.

Input:

```
programming
```

Expected output:

```
progamin
```

Yahan har character ki first occurrence preserve hogi.

### **Approach: Visited array**

```
#include <iostream>
#include <string>
using namespace std;

string removeDuplicates(string str)
{
    bool visited[256] = {false};

    string result = "";

    for(int i = 0; i < str.length(); i++)
    {
        unsigned char ch = str[i];

        if(!visited[ch])
        {
            result += str[i];
            visited[ch] = true;
        }
    }

    return result;
}

int main()
{
    cout << removeDuplicates("programming");
}
```

Output:

```
progamin
```

### **Dry Run**

| Character | Already visited? | Result   |
| --------- | ---------------- | -------- |
| p         | No               | p        |
| r         | No               | pr       |
| o         | No               | pro      |
| g         | No               | prog     |
| r         | Yes              | prog     |
| a         | No               | proga    |
| m         | No               | progam   |
| m         | Yes              | progam   |
| i         | No               | progami  |
| n         | No               | progamin |
| g         | Yes              | progamin |

**Complexity:** Is implementation mein fixed-size lookup `O(1)` hai, lekin `result += character` ki repeated copying ki wajah se theoretical worst-case time `O(n^2)` ho sakta hai. Space `O(n)` result ke liye hai.

## **4. First Non-Repeating Character**

Question:

String mein pehla aisa character find karo jo sirf ek baar appear hua ho.

Input:

```
aabbcde
```

Output:

```
c
```

Kyun ke `a` aur `b` repeat ho rahe hain, jabke `c` sirf ek baar hai.

### **Code**

```
#include <iostream>
#include <string>
using namespace std;

char firstNonRepeating(string str)
{
    int freq[256] = {0};

    for(int i = 0; i < str.length(); i++)
    {
        unsigned char ch = str[i];
        freq[ch]++;
    }

    for(int i = 0; i < str.length(); i++)
    {
        unsigned char ch = str[i];

        if(freq[ch] == 1)
            return str[i];
    }

    return '\0';
}

int main()
{
    char result = firstNonRepeating("aabbcde");

    if(result != '\0')
        cout << result;
    else
        cout << "No unique character";
}
```

### **Is approach ki thinking samjho**

Humne do traversals kiye:

1. First traversal: Har character ki frequency calculate ki.
2. Second traversal: Original order mein first character check kiya jiski frequency 1 hai.

**Complexity:**

- Time: `O(n)`
- Extra space: `O(1)`

## **5. Reverse Words in a Sentence**

Ye reverse string se different problem hai.

Input:

```
I love programming
```

Expected output:

```
programming love I
```

Yahan characters reverse nahi karne. Sirf words ka order reverse karna hai.

### **Approach: Words extract karna**

```
#include <iostream>
#include <string>
#include <sstream>
#include <vector>
#include <algorithm>
using namespace std;

int main()
{
    string str = "I love programming";

    string word;
    vector<string> words;

    stringstream ss(str);

    while(ss >> word)
    {
        words.push_back(word);
    }

    reverse(words.begin(), words.end());

    for(int i = 0; i < words.size(); i++)
    {
        cout << words[i] << " ";
    }
}
```

Output:

```
programming love I
```

### **Dry Run**

Initially:

```
words = []
```

First extraction:

```
words = ["I"]
```

Second extraction:

```
words = ["I", "love"]
```

Third extraction:

```
words = ["I", "love", "programming"]
```

After reversing:

```
words = ["programming", "love", "I"]
```

Note: Is method mein extra vector use hota hai. Complexity **O(n + k)** ke qareeb hai, where **n** total characters aur **k** words hain; vector storage **O(n)** hai.

## **6. Check Whether One String Is a Rotation of Another**

Interview pattern

Suppose:

```
str1 = "ABCD"
str2 = "CDAB"
```

Kya `str2`, `str1` ki rotation hai?

Answer: Yes.

Another example:

```
str1 = "ABCD"
str2 = "ACBD"
```

Answer: No.

### **Interesting trick**

Agar hum `str1` ko khud ke saath concatenate kar dein:

```
ABCD + ABCD = ABCDABCD
```

To usmein `CDAB` exist karta hai.

Therefore:

```
#include <iostream>
#include <string>
using namespace std;

bool isRotation(string a, string b)
{
    if(a.length() != b.length())
        return false;

    string combined = a + a;

    return combined.find(b) != string::npos;
}

int main()
{
    cout << isRotation("ABCD", "CDAB");
}
```

Output:

```
1
```

**Complexity:** Concatenation O(n), substring search implementation-dependent; commonly worst-case **O(n^2)** with basic search implementations. Extra space **O(n)**.

## **7. Two-Pointer Pattern — Palindrome Revisited**

Ye pattern Part 2 mein bhi cover hua tha, lekin DSA mein iska importance bohat zyada hai.

Example:

```
madam
```

Two pointers:

# **m**

Index 0

# **a**

Index 1

# **d**

Index 2

# **a**

Index 3

# **m**

Index 4

Left = 0

Right = 4

Compare str[left] and str[right], then move both pointers inward.

```
bool isPalindrome(string str)
{
    int left = 0;
    int right = static_cast<int>(str.length()) - 1;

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

Complexity:

- Time: **O(n)**
- Extra space: **O(1)**

# **8. Important Patterns Summary**

| Problem             | Main technique        | Complexity       |
| ------------------- | --------------------- | ---------------- |
| Character frequency | Frequency array       | O(n)             |
| Anagram check       | Frequency counting    | O(n)             |
| Remove duplicates   | Visited array         | O(n) expected    |
| First non-repeating | Frequency + traversal | O(n)             |
| Reverse words       | Split + reverse       | O(n)             |
| String rotation     | Concatenation + find  | Search-dependent |
| Palindrome          | Two pointers          | O(n)             |

Yahan ek important observation hai:

- Frequency array / hashing: Jab character counts important hon.
- Two pointers: Jab dono ends se comparison ya processing karni ho.
- Traversal: Jab har character process karna ho.
- Substring search: Jab ek string doosri mein locate karni ho.

# **9. Your Interview Practice Set**

Ab tumhari turn. In questions ko independently attempt karna. Main abhi solutions nahi de raha.

**Q1 — Easy: Character Frequency**

Ek function banao jo given string mein kisi particular character ki frequency return kare.

Example:

```
String: programming
Character: m
Output: 2
```

**Q2 — Easy: Count Vowels and Consonants**

Ek string mein total vowels aur consonants count karo. Spaces aur digits ignore karna.

**Q3 — Medium: Anagram**

Do strings input lo aur determine karo ke woh anagrams hain ya nahi.

**Q4 — Medium: Remove Duplicates**

String se duplicate characters remove karo, first occurrence preserve karte hue.

**Q5 — Medium: First Non-Repeating Character**

String mein first unique character return karo. Agar koi unique character nahi to appropriate message print karo.

**Q6 — Medium: Reverse Words**

```
Input:  I love Data Structures
Output: Structures Data love I
```

**Q7 — Medium: Rotation Check**

Determine karo ke `"WATER"` aur `"TERWA"` rotations hain ya nahi.

**Q8 — Tricky: Most Frequent Character**

Ek function banao jo string ka most frequent character return kare.

Example:

```
Input: programming
Output: r
```

Agar multiple characters ki frequency maximum aur equal ho, to first appearing character return karna.

**Q9 — Tricky: Remove a Character**

Ek function banao jo given character ki tamam occurrences remove kare, without using `erase()`.

**Q10 — Interview Challenge: Longest Substring Without Repeating Characters**

Example:

```
Input: abcabcbb
Output: 3
```

Explanation: Longest substring without repeating characters `"abc"` hai, jiski length 3 hai.

Is question mein abhi sirf problem ko understand karo. Iska optimal solution DSA ke **Sliding Window** pattern se aayega, jo hum DSA roadmap mein detail se karenge.

Part 5 Complete