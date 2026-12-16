# **Part 4 — Character Arrays vs C++ String**

## **1. Character (**`char`**) vs Character Array (**`char[]`**)**

Sab se pehle difference samjho.

**Single character:**

```
char ch = 'A';
```

Ye sirf ek character store karta hai.

**Character array:**

```
char name[6] = {'H', 'a', 's', 's', 'a', 'n'};
```

Ye multiple characters store karta hai.

Lekin ek important issue hai: C-style string ke end par null terminator `'\0'` hona chahiye.

Correct version:

```
char name[7] = {'H', 'a', 's', 's', 'a', 'n', '\0'};
```

Ya simply:

```
char name[] = "Hassan";
```

Compiler automatically null terminator add kar deta hai.

## **2. Null Terminator&#x20;**`'\0'`**&#x20;kya hota hai?**

Very important concept

C-style strings mein `'\0'` ek special character hota hai jo batata hai:

**String yahan end ho gayi hai.**

Example:

```
char str[] = "CAT";
```

Memory mein representation:

**Character array memory**

# **C**

Index 0

# **A**

Index 1

# **T**

Index 2

# **\0**

Index 3

Array size = 4 bytes, assuming char takes 1 byte.

Notice:

- `C`, `A`, `T` actual characters hain.
- `'\0'` string termination marker hai.
- Iski value zero hoti hai.
- Ye `'0'` character se different hai.

**Important difference:**

| Expression | Meaning                         |
| ---------- | ------------------------------- |
| `'\0'`     | Null character, numeric value 0 |
| `'0'`      | Character zero, ASCII value 48  |
| `0`        | Integer zero                    |

## **3. C-style String ka size**

Example:

```
char str[] = "Hello";
```

Kitni memory required hogi?

`Hello` mein 5 characters hain.

Lekin null terminator ke liye bhi 1 byte chahiye.

Therefore:

\\[ \text{Array Size}=5+1=6\text{ bytes} \\]

Code:

```
cout << sizeof(str);
```

Output:

```
6
```

Compare this with:

```
string str = "Hello";

cout << str.length();
```

Output:

```
5
```

Yahan `length()` actual characters count karta hai, null terminator nahi.

## **4.&#x20;**`char[]`**&#x20;vs&#x20;**`string`

Ab dono ka direct comparison:

| Feature           | `char[]`                            | `string`                   |
| ----------------- | ----------------------------------- | -------------------------- |
| Type              | Character array                     | C++ class                  |
| Ending            | `'\0'` required                     | Automatic management       |
| Size              | Usually fixed array capacity        | Automatically manages size |
| Assignment        | Direct array assignment unavailable | Direct assignment allowed  |
| Concatenation     | More manual work                    | `+` and `+=`               |
| Length            | `strlen()`                          | `.length()`                |
| Modification      | Index-based                         | Index-based                |
| Memory management | Programmer manages array capacity   | String manages its storage |

### **Example: Assignment difference**

C-style array:

```
char a[10] = "Hello";
char b[10] = "World";

// a = b;  // Error
```

C++ string:

```
string a = "Hello";
string b = "World";

a = b;

cout << a;
```

Output:

```
World
```

**Why?**

Built-in arrays cannot be assigned to each other using `=` after declaration.

But `string` class provides assignment functionality.

## **5. C-style String Functions**

C-style strings ke liye `<cstring>` header use hota hai.

```
#include <cstring>
```

Important functions:

| Function   | Purpose             |
| ---------- | ------------------- |
| `strlen()` | Length calculate    |
| `strcpy()` | Copy string         |
| `strcat()` | Concatenate strings |
| `strcmp()` | Compare strings     |

### **A.&#x20;**`strlen()`

```
char str[] = "Hello";

cout << strlen(str);
```

Output:

```
5
```

Notice:

`strlen()` null terminator ko count nahi karta.

### **B.&#x20;**`strcpy()`

Ek C-style string ko doosri array mein copy karta hai.

```
char source[] = "Hello";
char destination[10];

strcpy(destination, source);

cout << destination;
```

Output:

```
Hello
```

Destination mein enough space hona zaroori hai.

### **C.&#x20;**`strcat()`

Do C-style strings concatenate karta hai.

```
char a[20] = "Hello ";
char b[] = "World";

strcat(a, b);

cout << a;
```

Output:

```
Hello World
```

Again, destination array mein enough capacity honi chahiye.

### **D.&#x20;**`strcmp()`

Do C-style strings compare karta hai.

```
char a[] = "Apple";
char b[] = "Apple";

cout << strcmp(a, b);
```

Output:

```
0
```

Same comparison rule:

- `0`: equal
- Negative: first string smaller
- Positive: first string greater

## **6. C-style String Input**

Yahan ek important difference hai.

### **Method 1:&#x20;**`cin`

```
char name[20];

cin >> name;

cout << name;
```

Input:

```
Muhammad Hassan
```

Output:

```
Muhammad
```

Kyun?

`cin >>` whitespace par input stop kar deta hai.

### **Method 2:&#x20;**`cin.getline()`

```
char name[50];

cin.getline(name, 50);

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

`cin.getline()` spaces ko bhi read karta hai.

**Important:** `cin.getline()` mein capacity specify karni hoti hai. Input buffer mein null terminator ke liye bhi space honi chahiye.

## **7. String Memory aur Pointer Relationship**

Ab ek concept jo tumhare liye DSA mein bhi useful hoga.

C-style array:

```
char str[] = "Hello";

cout << str[0] << endl;
cout << *(str + 0) << endl;

cout << str[1] << endl;
cout << *(str + 1) << endl;
```

Output:

```
H
H
e
e
```

Kyun?

Array indexing aur pointer arithmetic ka relationship:

\\[ str[i] = \*(str+i) \\]

Iska matlab:

- `str[0]` → first character
- `str[1]` → second character
- `str[2]` → third character

Yehi concept tumne arrays ke memory chapter mein bhi padha tha.

**Lekin yaad rakho:** `char[]` aur `string` same type nahi hain. `string` class ka internal representation implementation-dependent hota hai.

# **8. Common Bugs — Inse bachna zaroori hai**

### **Bug 1: Null terminator ke liye space na rakhna**

```
char str[3] = "Cat";
```

Problem: `"Cat"` ke liye 4 characters ki storage chahiye, including `'\0'`.

Correct:

```
char str[4] = "Cat";
```

Ya:

```
char str[] = "Cat";
```

### **Bug 2: Array capacity se zyada input**

```
char name[5];

cin >> name;
```

Agar user `"Muhammad"` enter kare to array ki capacity exceed ho sakti hai.

Ye unsafe hai.

C-style arrays use karte waqt input length aur capacity ka khayal rakhna zaroori hai.

### **Bug 3:&#x20;**`strlen()`**&#x20;aur&#x20;**`sizeof()`**&#x20;confuse karna**

```
char str[] = "Hello";

cout << strlen(str) << endl;
cout << sizeof(str);
```

Output:

```
5
6
```

Difference:

- `strlen()` actual characters count karta hai.
- `sizeof()` array ki total memory size batata hai.

### **Bug 4: Empty string aur null terminator**

```
char str[] = "";
```

Is array mein sirf ek element hai:

```
'\0'
```

Isliye:

```
cout << strlen(str);
```

Output:

```
0
```

### **Bug 5:&#x20;**`strcmp()`**&#x20;ko&#x20;**`==`**&#x20;samajhna**

Wrong:

```
if(strcmp(a, b) == 1)
{
    cout << "Equal";
}
```

Correct:

```
if(strcmp(a, b) == 0)
{
    cout << "Equal";
}
```

`strcmp()` ka zero result equality represent karta hai.

# **9. Final Comparison — Ek hi example**

```
#include <iostream>
#include <string>
#include <cstring>
using namespace std;

int main()
{
    char a[] = "Hello";
    string b = "Hello";

    cout << strlen(a) << endl;
    cout << sizeof(a) << endl;

    cout << b.length() << endl;
    cout << sizeof(b) << endl;
}
```

Expected observations:

- `strlen(a)` = 5
- `sizeof(a)` = 6
- `b.length()` = 5
- `sizeof(b)` = implementation-dependent; ye string ke internal object ka size hai, actual text ki length nahi.

# **10. Practice Problems**

Ab tumhari practice. Pehle khud attempt karna.

**Q1 — Memory**

```
char name[] = "Hassan";
```

1. Array ka total size?
2. Actual characters kitne?
3. Null terminator kis index par hai?

**Q2 — Dry Run**

```
char str[] = "Hello";

cout << str[2] << endl;
cout << *(str + 4) << endl;
cout << strlen(str);
```

Output predict karo.

**Q3 — Debugging**

Is code mein error kya hai?

```
char a[5] = "Hello";

cout << a;
```

**Q4 — Comparison**

```
char a[] = "Apple";
char b[] = "Apple";

cout << (a == b) << endl;
cout << strcmp(a, b);
```

Dono outputs same kyun nahi hain?

**Q5 — Coding**

C-style character array use karke ek string input lo aur uski length calculate karo.

Condition: `strlen()` use nahi karna. Loop use karna hai aur `'\0'` tak count karna hai.

**Q6 — Conceptual Interview Question**

`string` class use karne ke bawajood humein C-style strings aur null terminator kyun samajhna chahiye?

Part 4 Complete