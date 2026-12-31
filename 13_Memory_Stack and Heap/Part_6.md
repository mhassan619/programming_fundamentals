# **Chapter 13 — Memory: Stack & Heap**

## **Part 6: Advanced Concepts, Dry Runs & Final Assessment**

Chalo bhai! Yeh Chapter 13 ka final part hai. Ismein hum Stack, Heap, Stack Frames, Memory Lifetime aur pointers ko combine karke revise karenge.

Is part ke baad **Chapter 13 complete** ho jayega.

## **1. Stack and Heap — Advanced Memory Understanding**

Sabse pehle ek combined example:

```cpp
#include <iostream>
using namespace std;

int globalVar = 100;

void test(int value) {

    int localVar = 20;

    int* ptr = new int(50);

    cout << value << endl;
    cout << localVar << endl;
    cout << *ptr << endl;

    delete ptr;
}

int main() {

    int x = 10;

    test(x);

    return 0;
}
```

### **Memory Classification**

| Variable      | Storage / Memory             |
| ------------- | ---------------------------- |
| `globalVar`   | Static storage duration      |
| `x`           | Automatic storage duration   |
| `value`       | Function parameter           |
| `localVar`    | Automatic storage duration   |
| `ptr`         | Automatic local pointer      |
| `new int(50)` | Dynamically allocated object |

Remember: Automatic variables are commonly implemented using stack memory, but the C++ standard does not require every automatic object to physically reside on the stack.

## **2. Multiple Pointers — Same Heap Object**

Yeh concept bohat important hai.

```cpp
int* p = new int(10);

int* q = p;

int* r = q;

*r = 100;

cout << *p << endl;
cout << *q << endl;
cout << *r << endl;

delete p;
```

**Output:**

```plaintext
100
100
100
```

Why?

Kyunke `p`, `q` aur `r` teeno same dynamically allocated integer ka address hold kar rahe hain.

Conceptual diagram:

```plaintext
STACK                         HEAP

+-----------+
| p         | ----+
+-----------+     |
| q         | ----+------> +----------+
+-----------+     |        |   100    |
| r         | ----+        +----------+
+-----------+
```

Important: `delete p` ke baad teeno pointers dangling pointers ban jate hain. Unmein se kisi ko dereference nahi karna chahiye.

## **3. Returning Heap Memory from a Function**

Yeh concept bhi samajhna zaroori hai.

```cpp
#include <iostream>
using namespace std;

int* createNumber() {

    int* ptr = new int(500);

    return ptr;
}

int main() {

    int* p = createNumber();

    cout << *p << endl;

    delete p;

    return 0;
}
```

**Output:**

```plaintext
500
```

Dry run:

1. `createNumber()` call hota hai.
2. Heap par integer allocate hota hai.
3. `ptr` uska address hold karta hai.
4. Function address return karta hai.
5. Local pointer `ptr` ki lifetime end hoti hai.
6. Heap object abhi bhi exist karta hai.
7. `main()` mein `p` address receive karta hai.
8. `delete p` memory release karta hai.

**Golden Rule:** Pointer variable ki lifetime aur dynamically allocated object ki lifetime independent ho sakti hain.

## **4. Stack Frame — Final Revision**

Har function invocation ka apna logical execution context hota hai, jise hum stack frame kehte hain.

Example:

```cpp
void A() {
    cout << "A";
}

void B() {
    A();
    cout << "B";
}

int main() {
    B();
    cout << "Main";
}
```

Output:

```plaintext
ABMain
```

Call sequence:

```plaintext
main()
  |
  v
 B()
  |
  v
 A()
  |
  v
Return to B()
  |
  v
Return to main()
```

Jab `A()` complete hota hai, execution `B()` mein wapas aati hai. Jab `B()` complete hota hai, execution `main()` mein resume hoti hai.

## **5. Advanced Concept — Memory Lifetime vs Scope**

Dono terms similar lag sakti hain, lekin exactly same nahi hain.

- **Scope:** Code ka woh region jahan kisi name ko access kiya ja sakta hai.
- **Lifetime:** Woh duration jismein object exist karta hai.

Example:

```cpp
int* ptr = nullptr;

{
    int x = 10;

    ptr = new int(50);
}

delete ptr;
```

Block end hone par:

- `x` ki lifetime end ho jati hai.
- `ptr` abhi bhi exist karta hai, kyunke woh outer scope mein declared hai.
- Heap par allocated integer bhi abhi exist karta hai.
- `delete ptr` heap object release karta hai.

Yeh example scope aur lifetime ka difference demonstrate karta hai.

# **6. Chapter 13 — Final Master Assessment**

Ab final assessment shuru karte hain. Ismein easy, medium, tricky aur conceptual questions hain.

**Instructions:**

- Pehle khud attempt karna.
- Output questions ka proper dry run dena.
- Memory classification mein har variable/object identify karna.
- Jahan bug ho, uski reason explain karna.
- Coding questions mein memory management bhi handle karna.

## **Section A — Basic Concepts**

**Q1.** Stack memory aur Heap memory kya hoti hain? Dono mein 5 differences explain karo.

**Q2.** Stack Frame kya hota hai? Ismein commonly kaunsi information ho sakti hai?

**Q3.** Stack memory aur Stack Frame mein difference explain karo.

**Q4.** Pointer variable aur dynamically allocated object mein kya difference hai?

**Q5.** Scope aur Lifetime mein kya difference hai?

**Q6.** Memory leak, dangling pointer aur stack overflow define karo.

## **Section B — Predict the Output**

### **Q7.**

```cpp
#include <iostream>
using namespace std;

void test() {

    int x = 10;

    cout << x << endl;

    x = x + 5;

    cout << x << endl;
}

int main() {

    test();
    test();

    return 0;
}
```

Output predict karo aur explain karo ke `x` ki value second call mein kya hogi.

### **Q8.**

```cpp
#include <iostream>
using namespace std;

int main() {

    int* p = new int(10);

    int* q = p;

    *q = 30;

    cout << *p << endl;

    *p = 50;

    cout << *q << endl;

    delete p;

    return 0;
}
```

Output aur memory relationship explain karo.

### **Q9.**

```cpp
#include <iostream>
using namespace std;

void fun(int n) {

    if (n == 0)
        return;

    cout << n << " ";

    fun(n - 1);

    cout << n << " ";
}

int main() {

    fun(3);

    return 0;
}
```

Output kya hoga? Function calls aur returns ka order bhi explain karo.

### **Q10.**

```cpp
#include <iostream>
using namespace std;

int* create() {

    int* p = new int(200);

    return p;
}

int main() {

    int* x = create();

    cout << *x << endl;

    *x = 300;

    cout << *x << endl;

    delete x;

    return 0;
}
```

Output predict karo aur explain karo ke function return hone ke baad heap object kyun exist karta hai.

## **Section C — Memory Classification**

### **Q11.**

```cpp
int global = 10;

int main() {

    int a = 20;

    static int b = 30;

    int* p = new int(40);

    return 0;
}
```

Identify:

1. Global storage duration object.
2. Static local object.
3. Automatic local variable.
4. Pointer variable.
5. Dynamically allocated object.

### **Q12.**

```cpp
void test() {

    int a = 10;

    int* p = new int(20);

    int b = 30;
}
```

Function return hone ke baad:

1. `a` ka kya hoga?
2. `p` ka kya hoga?
3. `b` ka kya hoga?
4. Heap object ka kya hoga?

Kya koi memory leak ho sakti hai?

## **Section D — Find the Mistakes**

### **Q13.**

```cpp
int* p = new int(10);

delete p;

cout << *p;
```

Mistake identify karo.

### **Q14.**

```cpp
int* arr = new int[10];

delete arr;
```

Correct karo aur reason explain karo.

### **Q15.**

```cpp
int* create() {

    int x = 50;

    return &x;
}
```

Yeh function unsafe kyun hai?

### **Q16.**

```cpp
int* p = new int(10);

p = new int(20);

delete p;
```

Is code mein memory management issue identify karo.

## **Section E — Coding Challenges**

### **Q17. Dynamic Array Sum**

User se array size input lo.

- Heap par array allocate karo.
- Elements input lo.
- Sum calculate karo.
- Sum print karo.
- Memory release karo.

### **Q18. Dynamic Array Maximum**

Ek function banao:

```cpp
int findMax(int* arr, int size);
```

Function dynamically allocated array receive kare aur maximum value return kare.

### **Q19. Function Returning Dynamic Array**

Ek function:

```cpp
int* createArray(int size);
```

banao jo dynamically allocated array return kare.

`main()` mein array use karo aur proper cleanup karo.

### **Q20. Final Conceptual Challenge**

Is code ko carefully analyze karo:

```cpp
#include <iostream>
using namespace std;

int* process(int n) {

    int local = 100;

    int* ptr = new int(n);

    *ptr = *ptr + local;

    return ptr;
}

int main() {

    int* p = process(50);

    int* q = p;

    cout << *p << endl;

    *q = 200;

    cout << *p << endl;

    delete p;

    return 0;
}
```

Answer these:

1. `local` kahan declared hai aur function return hone par uska kya hoga?
2. `ptr` aur heap object mein kya difference hai?
3. `p` aur `q` same object ko point karte hain?
4. First output kya hoga?
5. Second output kya hoga?
6. `delete p` ke baad `q` ki condition kya hogi?
7. Kya is program mein memory leak hai?