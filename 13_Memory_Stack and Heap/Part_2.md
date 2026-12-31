# **Chapter 13 — Memory: Stack & Heap**

## **Part 2: Stack Memory — Local Variables & Function Calls**

Chalo! Ab hum Stack Memory ko deeply samajhte hain.

Part 1 mein humne dekha tha ke Stack program memory ka ek region hai jahan function calls aur local automatic variables se related data manage hota hai.

Aaj hum samjhenge ke function call hone par stack mein kya hota hai aur function return hone par kya hota hai.

## **1. Stack Memory kya hoti hai?**

Stack memory ek memory region hai jo function execution ke dauran data manage karne ke liye use hota hai.

Iska behaviour commonly **LIFO (Last In, First Out)** hota hai.

Matlab:

> Jo cheez sabse last mein stack mein add hui hogi, woh sabse pehle remove hogi.

Example samjho:

Tum plates ko ek ke upar ek rakhte ho.

[Stack of twelve white plates viewed from side on white](https://images.openai.com/static-rsc-4/hk6WXeg_E6TPHcePIv3Bmu7_33b-yWUdSUkMkBBQeMVAEGPR6mtQbv6ybi8LvyxYR3wS55uz1YFHxn0lLHWlsz3rDGCVURUoSHKPTAqaIP-xNVQb8a6PujU1U3fuZPbS8xlJiUA_e0fESSWcTdOGVtGc4qHNcN7_d9ChBFnGaqBJQzciHAsjQRwks0Eu-kxK?purpose=inline)

- Pehli plate rakhi.
- Doosri plate uske upar rakhi.
- Teesri plate sabse upar rakhi.

Ab agar plate remove karni ho to sabse pehle teesri plate remove hogi.

Stack memory ka basic behaviour bhi isi tarah hota hai.

## **2. Function Call par Stack mein kya hota hai?**

Ek simple program dekhte hain:

```cpp
#include <iostream>
using namespace std;

void test() {
    int x = 10;
    int y = 20;

    cout << x + y << endl;
}

int main() {
    test();

    return 0;
}
```

Jab program execute hota hai, `main()` function call hota hai.

`main()` ke andar:

```cpp
test();
```

Jab `test()` call hota hai, uski execution ke liye stack par relevant function-call information manage hoti hai.

Uske local variables:

```cpp
int x = 10;
int y = 20;
```

ki lifetime `test()` ke execution ke saath associated hoti hai.

### **Step-by-step execution**

**Step 1: main() start**

`main()` execute hona start hota hai.

**main()**

Current function

Simplified stack view

**Step 2: test() call hota hai**

```cpp
test();
```

Ab `test()` ki execution ke liye ek new function-call frame manage hota hai.

**test()**

Current function

**main()**

Caller function

**Step 3: Local variables initialize hote hain**

```cpp
int x = 10;
int y = 20;
```

Ab `test()` ke local variables ki lifetime start hoti hai.

**test()**

`x`\
**10**

`y`\
**20**

**main()**

**Step 4: test() complete hota hai**

```cpp
}
```

Jab `test()` return karta hai, uske local automatic variables ki lifetime end ho jati hai.

Ab `main()` dobara execution continue karta hai.

**main()**

Execution resumes here

test() ka function-call frame ab active nahi hai.

## **3. Local Variables ki Lifetime**

Ab lifetime ko properly understand karte hain.

```cpp
void display() {
    int x = 100;

    cout << x << endl;
}

int main() {
    display();

    display();

    return 0;
}
```

Yahan `display()` do baar call ho raha hai.

Question: Kya dono calls mein `x` same variable hoga?

**Nahi!**

Har function invocation mein local automatic variable ki separate lifetime hoti hai.

### **First call**

```plaintext
display() starts
x = 100
display() ends
x lifetime ends
```

### **Second call**

```plaintext
display() starts
new x = 100
display() ends
x lifetime ends
```

Dono invocations mein variable ka naam same hai, lekin woh separate objects hain.

**Important:** Stack memory se variable ki lifetime end hone ka matlab yeh nahi ke uski old value ko memory se physically zero kar diya gaya. Storage reuse ho sakti hai; expired object ko access karna valid nahi hota.

## **4. Function Parameters bhi Memory Use Karte Hain**

Example:

```cpp
void add(int a, int b) {
    int result = a + b;

    cout << result;
}

int main() {
    add(10, 20);
}
```

Jab `add()` call hota hai:

- `a` parameter receive karta hai `10`.
- `b` parameter receive karta hai `20`.
- `result` local variable hai.
- In objects ki lifetime function invocation se associated hoti hai.

Conceptual view:

**add() function execution**

| Parameter `a`  | 10 |
| -------------- | -- |
| Parameter `b`  | 20 |
| Local `result` | 30 |

Yeh samajhna zaroori hai ke pass by value mein parameter apna object hota hai. Pass by reference mein parameter reference hota hai jo caller ke object ko refer karta hai.

## **5. Multiple Function Calls — LIFO Behaviour**

Ab ek interesting example:

```cpp
#include <iostream>
using namespace std;

void third() {
    int c = 30;
    cout << "Third" << endl;
}

void second() {
    int b = 20;

    third();

    cout << "Second" << endl;
}

int main() {
    int a = 10;

    second();

    cout << "Main" << endl;

    return 0;
}
```

Execution order:

```plaintext
main()
   |
   v
second()
   |
   v
third()
   |
   v
third() returns
   |
   v
second() resumes and returns
   |
   v
main() resumes
```

Output:

```plaintext
Third
Second
Main
```

### **Stack progression**

**Stage 1 — main()**

`main()` — `a = 10`

**Stage 2 — second() called**

`second()` — `b = 20`

`main()` — `a = 10`

**Stage 3 — third() called**

`third()` — `c = 30`

`second()` — `b = 20`

`main()` — `a = 10`

Jab `third()` complete hota hai, uski invocation end hoti hai. Phir `second()` resume hota hai.

Yeh LIFO behaviour hai.

## **6. Stack Overflow kya hota hai?**

Ab ek important concept.

Stack memory ki capacity limited hoti hai.

Agar program bohat zyada nested function calls create karta rahe aur calls return na hon, to available stack space exhaust ho sakti hai.

Is situation ko commonly **Stack Overflow** kehte hain.

Example:

```cpp
void repeat() {
    repeat();
}

int main() {
    repeat();
}
```

Yahan:

- `repeat()` call hota hai.
- `repeat()` apne aap ko call karta hai.
- Naya function invocation start hota hai.
- Woh dobara call karta hai.
- Yeh process continue hota rehta hai.

Is recursion mein base case nahi hai, isliye function return nahi karta.

Eventually stack overflow ho sakta hai.

**Important:** Har recursive function stack overflow nahi karta. Proper base case aur controlled recursion zaroori hai.

## **7. Stack Memory ke Important Rules**

1. Local automatic variables ki lifetime unke scope aur execution se associated hoti hai.
2. Function parameters bhi objects hote hain jo function invocation ke saath associated hote hain.
3. Function return hone par uske local automatic objects ki lifetime end hoti hai.
4. Nested function calls mein caller ki execution temporarily pause hoti hai.
5. Function calls commonly LIFO order mein complete hote hain.
6. Stack capacity limited hoti hai.
7. C++ standard yeh guarantee nahi karta ke har local variable physically stack par hi store hoga; compiler optimizations aur implementation details matter karte hain.

# **Part 2 — Practice Questions**

Ab tumhari turn. In questions ko dry run karke solve karna.

### **Q1 — Output Predict Karo**

```cpp
void test() {
    int x = 10;
    x = x + 5;

    cout << x << endl;
}

int main() {
    test();
    test();
}
```

Output kya hoga? Dono calls mein `x` ki lifetime explain karo.

### **Q2 — Function Execution Order**

```cpp
void A() {
    cout << "A start\n";
}

void B() {
    cout << "B start\n";

    A();

    cout << "B end\n";
}

int main() {
    cout << "Main start\n";

    B();

    cout << "Main end\n";
}
```

Output predict karo.

### **Q3 — Local Variable vs Global Variable**

```cpp
int x = 100;

void test() {
    int x = 50;

    cout << x << endl;
}

int main() {
    test();

    cout << x << endl;
}
```

Output kya hoga? Dono `x` mein difference explain karo.

### **Q4 — Static vs Local Variable**

```cpp
void counter() {
    int a = 0;
    static int b = 0;

    a++;
    b++;

    cout << a << " " << b << endl;
}

int main() {
    counter();
    counter();
    counter();
}
```

Output predict karo aur explain karo ke `a` aur `b` ka behaviour different kyun hai.

### **Q5 — Conceptual**

Agar function return ho jaye to uske local variable ka kya hota hai?

Kya uski old memory value automatically zero ho jati hai?

### **Q6 — Stack Overflow**

Recursive function mein base case na ho to stack overflow kyun ho sakta hai?