# **Chapter 12 — References**

## **Part 5: Final Revision & Master Assessment**

Chalo! Aaj Chapter 12 complete karte hain. Is part mein hum references ke tamam concepts revise karenge aur phir assessment karenge.

Is assessment ka purpose sirf output nikalna nahi, balkay yeh check karna hai ke tum references ko unfamiliar problems mein bhi apply kar sakte ho.

# **Section 1 — Complete Revision**

## **1. Reference kya hota hai?**

Reference kisi existing variable ka doosra naam (alias) hota hai.

```cpp
int x = 10;

int &ref = x;
```

Ab `x` aur `ref` same variable ko represent karte hain.

```cpp
ref = 50;

cout << x; // 50
```

## **2. Reference Initialization**

Reference ko declaration ke waqt initialize karna zaroori hai.

```cpp
int x = 10;

int &ref = x;  // Correct
```

```cpp
int &ref;      // Error
```

## **3. Reference Reassignment**

Reference ko doosre variable ka alias nahi bana sakte.

```cpp
int a = 10;
int b = 20;

int &r = a;

r = b;
```

Actually yeh hota hai:

```cpp
a = b;
```

Reference ab bhi `a` ka alias hai.

## **4. Pass by Reference**

Function original variable ko modify kar sakta hai.

```cpp
void update(int &x) {
    x = 100;
}
```

## **5. Const Reference**

Original variable ko reference ke through modify nahi kar sakte.

```cpp
void display(const int &x) {
    cout << x;
}
```

Const reference ka important use large objects ko unnecessary copying ke baghair read karna hai.

## **6. Reference vs Pointer**

```cpp
int x = 10;

int &r = x;  // Reference
int *p = &x; // Pointer
```

- `r` directly value access karta hai.
- `*p` pointer ke through value access karta hai.
- Pointer ko `nullptr` assign kar sakte hain.
- Normal reference ko null nahi bana sakte.
- Pointer ko doosre address par point karwa sakte hain.
- Reference initialization ke baad doosre object ka alias nahi ban sakta.

## **7. Dangling Reference**

Kisi object ki lifetime khatam hone ke baad uska reference use karna dangerous hai.

```cpp
int& getValue() {
    int x = 10;
    return x; // Wrong
}
```

Local variable `x` function end hone par destroy ho jata hai.

# **Section 2 — Output-Based Assessment**

Ab actual assessment start karte hain.

**Q1. Basic Reference**

```cpp
int x = 10;

int &r = x;

r = r + 5;
x = x * 2;

cout << x << " " << r;
```

Output?

**Q2. Reference Reassignment**

```cpp
int a = 10;
int b = 20;

int &r = a;

r = b;

b = 50;

cout << a << " " << b << " " << r;
```

Output?

**Q3. Mixed Parameters**

```cpp
void update(int a, int &b) {
    a = a + 10;
    b = b + 20;
}

int main() {
    int x = 5;
    int y = 10;

    update(x, y);

    cout << x << " " << y;
}
```

Output?

**Q4. Const Reference**

```cpp
int x = 10;

const int &r = x;

x = 30;

cout << r;
```

Output? Explain why.

**Q5. Pointer + Reference**

```cpp
int a = 10;
int b = 20;

int &r = a;
int *p = &a;

r = 30;

p = &b;

*p = 40;

r = 50;

cout << a << " " << b;
```

Output?

**Q6. Function Return Reference**

```cpp
int& getValue(int &x) {
    return x;
}

int main() {
    int a = 10;

    getValue(a) = 100;

    cout << a;
}
```

Output? Explain the complete flow.

**Q7. Find the Error**

```cpp
int x = 10;
int &r = x;

int y = 20;

r = y;

int &ref;

cout << r;
```

Is code mein kitni errors hain? Identify karo.

# **Section 3 — Coding Challenges**

Ab actual coding skills test karte hain.

### **Q8. Swap Two Numbers**

Ek function banao:

```cpp
void swapNumbers(int &a, int &b);
```

Requirements:

- Dono numbers references ke through receive hon.
- Function ke andar swap perform ho.
- `main()` mein original variables print hon.

Example:

```plaintext
Before: 10 20
After:  20 10
```

### **Q9. Find Maximum**

Ek function banao:

```cpp
int findMax(const int &a, const int &b);
```

Requirements:

- Dono numbers const references se receive hon.
- Maximum value return karo.
- Original variables modify nahi hone chahiye.

Example:

```plaintext
Input: 15 25
Output: 25
```

### **Q10. Increment Array Elements**

Ek function banao:

```cpp
void incrementArray(int (&arr)[5]);
```

Requirements:

- Array ko reference ke through receive karo.
- Har element mein 1 add karo.
- Original array modify hona chahiye.

Example:

```plaintext
Before: 1 2 3 4 5
After:  2 3 4 5 6
```

### **Q11. Update Student Marks**

Ek function banao:

```cpp
void updateMarks(int &marks);
```

Requirements:

- Agar marks 50 se kam hain to 10 add karo.
- Agar marks 50 ya usse zyada hain to 5 add karo.
- Original variable update hona chahiye.

Example:

```plaintext
Input: 40
Output: 50
```

# **Section 4 — Conceptual & Interview Questions**

### **Q12.**

Reference aur pointer mein sabse fundamental difference kya hai?

### **Q13.**

Kya reference ko initialize karne ke baad kisi doosre variable ka reference banaya ja sakta hai? Example se explain karo.

### **Q14.**

`const int &x` aur `int &x` mein kya difference hai?

### **Q15.**

Large `string` ko function mein pass karte waqt `const string &` use karna kyun useful hai?

### **Q16.**

Kya function local variable ka reference return kar sakta hai? Agar nahi, to reason explain karo.

### **Q17.**

Kya reference ka apna separate memory address hota hai?

Is code ka output analyse karo:

```cpp
int x = 10;
int &r = x;

cout << (&x == &r);
```

# **Section 5 — Final Master Challenge**

Final Challenge

Yeh question multiple concepts combine karta hai. Isko independently solve karna.

```cpp
#include <iostream>
using namespace std;

void process(int &a, int b, const int &c) {
    a = a + 10;
    b = b + 20;
    a = a + c;
}

int main() {
    int x = 5;
    int y = 10;

    process(x, y, x);

    cout << "x = " << x << endl;
    cout << "y = " << y << endl;

    return 0;
}
```

**Tumhare tasks:**

1. Function call ke waqt parameters kis tarah bind honge?
2. `a`, `b` aur `c` ka relationship original variables ke saath explain karo.
3. Har statement ke baad values ka dry run banao.
4. Final output determine karo.
5. Explain karo ke `b` ki modification original `y` ko affect kyun nahi karti.