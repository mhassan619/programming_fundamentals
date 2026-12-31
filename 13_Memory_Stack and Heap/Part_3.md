# **Chapter 13 — Memory: Stack & Heap**

## **Part 3: Stack Frames & Function Call Stack**

Chalo! Is part mein hum Stack Memory ko aur deeply understand karenge.

Part 2 mein humne seekha tha ke function call hone par uski execution ke liye stack par relevant information manage hoti hai.

Ab samajhte hain ke **Stack Frame kya hota hai aur Function Call Stack kaise work karta hai.**

## **1. Stack Frame kya hota hai?**

Jab koi function call hota hai, to uski execution manage karne ke liye stack par ek logical structure use hota hai jise commonly **Stack Frame** ya **Activation Record** kehte hain.

Stack frame mein implementation ke according ye information ho sakti hai:

1. Function parameters.
2. Local variables.
3. Return address.
4. Saved registers.
5. Previous frame se related information.
6. Temporary values required during execution.

**Simple definition:**

Stack Frame function ki ek particular invocation se related information ka collection hota hai.

Important: Har function invocation ka apna logical frame hota hai. Compiler optimization ki wajah se har local variable zaroori nahi ke physically stack par store ho.

## **2. Simple Example — One Function Call**

```cpp
#include <iostream>
using namespace std;

void display(int x) {
    int y = 20;

    cout << x + y << endl;
}

int main() {
    int a = 10;

    display(a);

    return 0;
}
```

Jab `display(a)` execute hota hai, to conceptually `display()` ka frame create hota hai.

Is frame mein:

- Parameter `x = 10`
- Local variable `y = 20`
- Return information

`main()` ka execution temporarily pause hota hai.

Jab `display()` complete hota hai:

- `display()` ki invocation end hoti hai.
- Uske local automatic objects ki lifetime end hoti hai.
- Execution `main()` mein wapas continue hoti hai.

## **3. Multiple Function Calls — Stack Frames**

Ab ek slightly complex example:

```cpp
#include <iostream>
using namespace std;

void C() {
    int c = 30;
    cout << "Inside C" << endl;
}

void B() {
    int b = 20;

    C();

    cout << "Inside B" << endl;
}

int main() {
    int a = 10;

    B();

    cout << "Inside Main" << endl;

    return 0;
}
```

### **Execution Flow**

```plaintext
main()
   |
   | calls B()
   v
B()
   |
   | calls C()
   v
C()
   |
   | returns
   v
B() resumes
   |
   | returns
   v
main() resumes
```

Output:

```plaintext
Inside C
Inside B
Inside Main
```

### **Stack Frames During Execution**

**Stage 1: main() running**

```plaintext
TOP
---------
main()
  a = 10
---------
```

**Stage 2: B() called**

```plaintext
TOP
---------
B()
  b = 20
---------
main()
  a = 10
---------
```

**Stage 3: C() called**

```plaintext
TOP
---------
C()
  c = 30
---------
B()
  b = 20
---------
main()
  a = 10
---------
```

**Stage 4: C() returns**

```plaintext
TOP
---------
B()
  b = 20
---------
main()
  a = 10
---------
```

**Stage 5: B() returns**

```plaintext
TOP
---------
main()
  a = 10
---------
```

Yahan clearly nazar aa raha hai ke latest function invocation pehle complete hoti hai.

## **4. Function Call Stack kya hota hai?**

Multiple function calls ke stack frames mil kar **Function Call Stack** ka logical structure banate hain.

Example:

```cpp
void first() {
    second();
}

void second() {
    third();
}

void third() {
    cout << "Hello";
}

int main() {
    first();
}
```

Call sequence:

```plaintext
main()
  |
  v
first()
  |
  v
second()
  |
  v
third()
```

Return sequence reverse hoti hai:

```plaintext
third() returns
  |
  v
second() resumes and returns
  |
  v
first() resumes and returns
  |
  v
main() resumes
```

Isliye function call stack ko samajhne ke liye do cheezein yaad rakho:

- Function calls: ek ke baad ek nested ho sakti hain.
- Function returns: latest active invocation pehle complete hoti hai.

## **5. Same Function ki Multiple Invocations**

Yeh bohat important concept hai.

Ek hi function ko multiple times call karne par har invocation ka apna separate logical stack frame hota hai.

Example:

```cpp
#include <iostream>
using namespace std;

void test(int n) {
    int x = n * 2;

    cout << "n = " << n << endl;
    cout << "x = " << x << endl;
}

int main() {
    test(5);
    test(10);

    return 0;
}
```

Output:

```plaintext
n = 5
x = 10
n = 10
x = 20
```

Pehli invocation:

```plaintext
test(5)
  n = 5
  x = 10
```

Pehli invocation complete hone ke baad uske local objects ki lifetime end ho jati hai.

Doosri invocation:

```plaintext
test(10)
  n = 10
  x = 20
```

Dono invocations mein `n` aur `x` ke separate objects hain.

## **6. Recursion aur Stack Frames**

Ab is concept ko recursion ke saath connect karte hain.

Tumne pehle recursion study ki hui hai, lekin yahan hum specifically stack frames ka behaviour dekhenge.

Example:

```cpp
#include <iostream>
using namespace std;

void fun(int n) {
    if (n == 0) {
        return;
    }

    cout << n << endl;

    fun(n - 1);
}

int main() {
    fun(3);

    return 0;
}
```

Output:

```plaintext
3
2
1
```

### **Function Calls**

```plaintext
fun(3)
  |
  v
fun(2)
  |
  v
fun(1)
  |
  v
fun(0)
```

Har invocation ka apna parameter `n` hota hai.

### **Stack Frames**

Jab `fun(3)` call hota hai:

```plaintext
TOP
---------
fun(3)
  n = 3
---------
```

Phir `fun(2)`:

```plaintext
TOP
---------
fun(2)
  n = 2
---------
fun(3)
  n = 3
---------
```

Phir `fun(1)`:

```plaintext
TOP
---------
fun(1)
  n = 1
---------
fun(2)
  n = 2
---------
fun(3)
  n = 3
---------
```

Phir `fun(0)`:

```plaintext
TOP
---------
fun(0)
  n = 0
---------
fun(1)
  n = 1
---------
fun(2)
  n = 2
---------
fun(3)
  n = 3
---------
```

Ab base case execute hota hai:

```cpp
if (n == 0) {
    return;
}
```

`fun(0)` return karta hai, phir `fun(1)`, phir `fun(2)`, aur finally `fun(3)` return karta hai.

Yeh process **unwinding** kehlata hai.

Important: Har invocation apne parameter ki separate value maintain karti hai.

## **7. Return Address kya hota hai?**

Jab ek function doosre function ko call karta hai, to program ko pata hona chahiye ke called function complete hone ke baad execution kahan resume karni hai.

Is information ko conceptually **Return Address** kehte hain.

Example:

```cpp
void display() {
    cout << "Hello" << endl;
}

int main() {
    cout << "Start" << endl;

    display();

    cout << "End" << endl;
}
```

Execution:

1. `main()` mein `Start` print hota hai.
2. `display()` call hota hai.
3. `Hello` print hota hai.
4. `display()` return karta hai.
5. `main()` mein execution `display()` call ke baad continue hoti hai.
6. `End` print hota hai.

Output:

```plaintext
Start
Hello
End
```

Return address ki exact implementation compiler aur processor architecture par depend karti hai, lekin conceptually yeh batata hai ke function return hone ke baad execution kahan continue karni hai.

## **8. Stack Frame vs Stack Memory**

In dono ko confuse mat karna.

| Stack Memory                          | Stack Frame                                   |
| ------------------------------------- | --------------------------------------------- |
| Memory region / call-stack mechanism  | Ek function invocation ki logical information |
| Multiple frames manage karti hai      | Ek particular invocation se related hota hai  |
| Function calls ke dauran use hoti hai | Function call ke saath associated hota hai    |
| Stack overflow ho sakta hai           | Frame stack usage mein contribute karta hai   |

Example:

Agar `main()` ne `A()` call kiya aur `A()` ne `B()` call kiya, to call stack par conceptually teen active frames ho sakte hain:

```plaintext
B() frame
A() frame
main() frame
```

## **9. Common Mistakes**

### **Mistake 1: Samajhna ke same function ki har call same local variable use karti hai**

Incorrect understanding:

```cpp
void test(int n) {
    int x = n;
}
```

Har invocation mein `n` aur `x` ke separate objects hote hain.

### **Mistake 2: Samajhna ke function call hone par caller ka frame destroy ho jata hai**

Aisa nahi hota.

Caller ka invocation active rehta hai, aur called function return hone ke baad caller resume hota hai.

### **Mistake 3: Recursion mein sirf ek variable&#x20;**`n`**&#x20;hota hai**

Har recursive invocation ka apna parameter object hota hai.

### **Mistake 4: Stack Frame ko exact fixed memory structure samajhna**

Stack frame ek conceptual model hai. Actual layout compiler aur architecture ke mutabiq change ho sakta hai.

# **Part 3 — Practice Questions**

Ab tum khud solve karo.

### **Q1. Output Prediction**

```cpp
void A() {
    cout << "A1\n";
    cout << "A2\n";
}

void B() {
    cout << "B1\n";
    A();
    cout << "B2\n";
}

int main() {
    cout << "Main1\n";
    B();
    cout << "Main2\n";
}
```

Complete output likho.

### **Q2. Stack Frames**

```cpp
void test(int n) {
    int x = n + 5;

    cout << x << endl;

    if (n > 0) {
        test(n - 1);
    }
}

int main() {
    test(2);
}
```

Tasks:

1. Total kitni `test()` invocations hongi?
2. Har invocation mein `n` aur `x` ki values kya hongi?
3. Maximum active `test()` frames kitne honge?
4. Kis order mein frames return honge?

### **Q3. Local Variables**

```cpp
void fun() {
    int x = 10;
    x++;
    cout << x << endl;
}

int main() {
    fun();
    fun();
    fun();
}
```

Output kya hoga? Har call mein `x` separate kyun hai?

### **Q4. Conceptual**

Agar `A()` ne `B()` ko call kiya aur `B()` complete ho gaya, to `A()` ki execution kahan se continue hogi?

### **Q5. Tricky Question**

```cpp
void fun(int n) {
    if (n == 0) {
        return;
    }

    fun(n - 1);

    cout << n << endl;
}

int main() {
    fun(3);
}
```

Output kya hoga? Is baar output recursion ke unwinding phase mein kyun print hota hai?