# **Chapter 12 — References**

## **Part 2: References with Functions**

Part 1 mein humne seekha tha ke reference kisi existing variable ka doosra naam hota hai.

Ab samajhte hain ke **functions ke andar references kaise use hote hain**, aur inki help se original variables ko kaise modify kar sakte hain.

## **1. Problem: Pass by Value**

Sabse pehle ek example dekho:

```cpp
#include <iostream>
using namespace std;

void change(int x) {
    x = 100;
}

int main() {
    int num = 10;

    change(num);

    cout << num;

    return 0;
}
```

**Output:**

```plaintext
10
```

Lekin humne function ke andar `x = 100` kiya tha. Phir `num` 100 kyun nahi hua?

### **Reason**

Jab hum function call karte hain:

```cpp
change(num);
```

To `num` ki value copy hokar function ke parameter `x` mein aati hai.

**Pass by Value**

**main()**

# **10**

num

**change()**

# **100**

x (copy)

Function apni copy modify karta hai, original variable unchanged rehta hai.

Yani function ke andar changes original variable ko affect nahi karte.

## **2. Pass by Reference**

Ab isi problem ko reference se solve karte hain.

```cpp
#include <iostream>
using namespace std;

void change(int &x) {
    x = 100;
}

int main() {
    int num = 10;

    change(num);

    cout << num;

    return 0;
}
```

**Output:**

```plaintext
100
```

Ab `num` ki value 100 ho gayi!

### **Aisa kyun hua?**

Is line ko carefully dekho:

```cpp
void change(int &x)
```

Yahan `int &x` ka matlab hai ke `x` ek reference parameter hai.

Jab hum call karte hain:

```cpp
change(num);
```

To `x`, `num` ka alias ban jata hai.

Isliye:

```cpp
x = 100;
```

Actually original variable ko modify karta hai.

**Pass by Reference**

**num and x**

# **100**

Same original variable

Dono names same variable ko access karte hain.

## **3. Pass by Value vs Pass by Reference**

| Feature                   | Pass by Value | Pass by Reference      |
| ------------------------- | ------------- | ---------------------- |
| Parameter                 | `int x`       | `int &x`               |
| Copy banti hai?           | Yes           | No separate value copy |
| Original modify hota hai? | No            | Yes                    |
| Function changes          | Local copy    | Original variable      |

**Golden Rule:**

```cpp
void func(int x);   // Pass by Value

void func(int &x);  // Pass by Reference
```

Sirf `&` ka difference hai, lekin function ka behaviour change ho jata hai.

## **4. Practical Example: Swap Two Numbers**

Yeh pass by reference ka bohat famous example hai.

### **Incorrect approach — Pass by Value**

```cpp
void swapNumbers(int a, int b) {
    int temp = a;
    a = b;
    b = temp;
}
```

Agar hum call karein:

```cpp
int x = 10;
int y = 20;

swapNumbers(x, y);
```

To original `x` aur `y` swap nahi honge, kyun ke function copies par kaam kar raha hai.

### **Correct approach — Pass by Reference**

```cpp
#include <iostream>
using namespace std;

void swapNumbers(int &a, int &b) {
    int temp = a;
    a = b;
    b = temp;
}

int main() {
    int x = 10;
    int y = 20;

    swapNumbers(x, y);

    cout << "x = " << x << endl;
    cout << "y = " << y << endl;

    return 0;
}
```

**Output:**

```plaintext
x = 20
y = 10
```

### **Dry Run**

Initially:

```plaintext
x = 10
y = 20
```

Function call:

```cpp
swapNumbers(x, y);
```

Parameters `a` and `b` original variables ke references hain.

| Step | Statement       | a  | b  |
| ---- | --------------- | -- | -- |
| 1    | `int temp = a;` | 10 | 20 |
| 2    | `a = b;`        | 20 | 20 |
| 3    | `b = temp;`     | 20 | 10 |

Final result:

```plaintext
x = 20
y = 10
```

Notice karo ke `temp` ek separate local variable hai, jabke `a` aur `b` original variables ko refer kar rahe hain.

## **5. References se Multiple Values Modify Karna**

Ek aur example:

```cpp
void calculate(int &a, int &b) {
    a = a * 2;
    b = b * 3;
}

int main() {
    int x = 5;
    int y = 10;

    calculate(x, y);

    cout << x << endl;
    cout << y << endl;
}
```

Output:

```plaintext
10
30
```

Dono original variables function ke andar modify ho gaye.

## **6. Important Interview Concept**

**Question:** Kya function reference return bhi kar sakta hai?

Yes!

Example:

```cpp
int& getValue(int &x) {
    return x;
}

int main() {
    int num = 10;

    getValue(num) = 50;

    cout << num;

    return 0;
}
```

Output:

```plaintext
50
```

### **Yeh kaise kaam karta hai?**

```cpp
getValue(num) = 50;
```

`getValue()` reference return kar raha hai. Isliye returned reference ke through original `num` modify ho raha hai.

Important caution

Kabhi bhi function se kisi local variable ka reference return mat karna:

```cpp
int& wrongFunction() {
    int x = 10;
    return x; // Dangerous: x function end hone par destroy ho jata hai
}
```

Aisa reference invalid memory ko refer kar sakta hai (dangling reference).

## **7. Practice Questions**

Ab tumhari turn. In questions ko khud solve karna hai.

### **Q1 — Output predict karo**

```cpp
void update(int &x) {
    x = x + 10;
}

int main() {
    int a = 5;
    update(a);

    cout << a;
}
```

### **Q2 — Output predict karo**

```cpp
void test(int x, int &y) {
    x = 100;
    y = 200;
}

int main() {
    int a = 10;
    int b = 20;

    test(a, b);

    cout << a << " " << b;
}
```

### **Q3 — Write a function**

Ek function `makePositive()` banao jo reference parameter receive kare aur agar number negative ho to usko positive bana de.

Example:

```plaintext
Input: -15
Output: 15
```

### **Q4 — Conceptual question**

Agar function ka parameter ye ho:

```cpp
void update(const int &x)
```

To kya hum function ke andar `x = 50` kar sakte hain? Why?