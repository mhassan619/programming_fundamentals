# **Chapter 14 — Dynamic Memory**

## **Part 6: Modern C++ Memory Management — Smart Pointers**

Ab tak humne dynamic memory manually manage ki:

```cpp
int* ptr = new int(100);

cout << *ptr;

delete ptr;
```

Is approach mein memory release karna programmer ki responsibility hai.

Agar `delete` bhool gaye, toh memory leak ho sakta hai. Agar delete karne ke baad pointer use kiya, toh dangling pointer ka issue aa sakta hai.

Modern C++ mein in problems ko reduce karne ke liye **Smart Pointers** introduce kiye gaye.

### **Part 1 — Smart Pointer Kya Hota Hai?**

Smart pointer ek special object hota hai jo dynamically allocated memory ko manage karta hai.

Normal pointer:

```cpp
int* ptr = new int(50);

delete ptr;
```

Smart pointer:

```cpp
#include <iostream>
#include <memory>
using namespace std;

int main()
{
    unique_ptr<int> ptr = make_unique<int>(50);

    cout << *ptr;

    return 0;
}
```

Output:

```plaintext
50
```

Notice karo:

Humne `delete` nahi likha.

Jab `ptr` ka scope end hota hai, smart pointer automatically apni managed memory release kar deta hai.

Yahi smart pointers ka main advantage hai.

### **Part 2 — RAII Concept**

Smart pointers samajhne se pehle ek important concept samjho:

**RAII = Resource Acquisition Is Initialization**

Simple words mein:

Resource acquire karna aur uski lifetime ko kisi object ke lifetime ke saath connect kar dena.

Example:

```cpp
{
    unique_ptr<int> ptr = make_unique<int>(100);

    cout << *ptr;
}
```

Jab execution block se bahar niklegi:

1. `ptr` object destroy hoga.
2. Uska destructor execute hoga.
3. Managed integer ki memory automatically release ho jayegi.

Is process ko RAII kehte hain.

RAII sirf memory ke liye nahi, files, locks aur doosre resources ke liye bhi use hota hai.

**Golden Rule:** Resource ko manually manage karne ke bajaye uski ownership kisi suitable object ko do.

### **Part 3 —&#x20;**`unique_ptr`

`unique_ptr` ka matlab hai **exclusive ownership**.

Yani ek resource ka ek hi owning `unique_ptr` hota hai.

Example:

```cpp
#include <iostream>
#include <memory>
using namespace std;

int main()
{
    unique_ptr<int> ptr = make_unique<int>(100);

    cout << *ptr << endl;

    return 0;
}
```

Output:

```plaintext
100
```

Memory automatically release ho jayegi jab `ptr` destroy hoga.

**Important:** `unique_ptr` copy nahi ho sakta.

```cpp
unique_ptr<int> ptr1 = make_unique<int>(100);

unique_ptr<int> ptr2 = ptr1; // Error
```

Kyun?

Kyunke agar copy allow hoti, toh do smart pointers ek hi resource ke owners ban sakte the. Dono apne destruction par memory release karne ki koshish karte.

Lekin ownership transfer kar sakte hain using `move()`.

```cpp
unique_ptr<int> ptr1 = make_unique<int>(100);

unique_ptr<int> ptr2 = move(ptr1);

cout << *ptr2 << endl;
```

Output:

```plaintext
100
```

Ab ownership `ptr2` ke paas hai.

`ptr1` valid hai, lekin empty hai. Usko dereference nahi karna chahiye jab tak usmein dobara valid resource assign na ho.

**Remember:**

- Copy nahi hota.
- Move ho sakta hai.
- Ek waqt mein ek owning `unique_ptr`.
- Scope end hone par automatic cleanup.

### **Part 4 —&#x20;**`shared_ptr`

Ab imagine karo ke ek resource ko multiple parts of program share karna chahte hain.

Is situation mein `shared_ptr` useful hai.

`shared_ptr` shared ownership provide karta hai.

Example:

```cpp
#include <iostream>
#include <memory>
using namespace std;

int main()
{
    shared_ptr<int> ptr1 = make_shared<int>(200);

    shared_ptr<int> ptr2 = ptr1;

    cout << *ptr1 << endl;
    cout << *ptr2 << endl;

    cout << ptr1.use_count() << endl;

    return 0;
}
```

Output:

```plaintext
200
200
2
```

Yahan:

- `ptr1` resource ko own karta hai.
- `ptr2` bhi same resource ko own karta hai.
- `use_count()` batata hai ke kitne shared owners hain.

Jab dono shared pointers destroy ho jayenge, tab managed memory release hogi.

Conceptual diagram:

```plaintext
ptr1 --------\
              \
               ---> [200]
              /
ptr2 --------/
```

**Important:** `shared_ptr` ko unnecessarily use nahi karna chahiye. Shared ownership ki wajah se reference counting ka additional overhead hota hai.

### **Part 5 —&#x20;**`weak_ptr`

Ab ek aur important smart pointer:

`weak_ptr` resource ki ownership share nahi karta.

Yeh existing `shared_ptr` ke resource ko observe kar sakta hai, lekin resource ko alive rakhne ke liye ownership count increase nahi karta.

Example:

```cpp
#include <iostream>
#include <memory>
using namespace std;

int main()
{
    shared_ptr<int> ptr1 = make_shared<int>(300);

    weak_ptr<int> ptr2 = ptr1;

    cout << ptr1.use_count() << endl;

    return 0;
}
```

Output:

```plaintext
1
```

Notice karo:

`weak_ptr` create karne se ownership count 2 nahi hua.

Kyunke `weak_ptr` owner nahi hai.

**Weak pointer se value access karne ke liye&#x20;**`lock()`**&#x20;use karte hain:**

```cpp
shared_ptr<int> ptr1 = make_shared<int>(300);

weak_ptr<int> ptr2 = ptr1;

if (shared_ptr<int> temp = ptr2.lock())
{
    cout << *temp;
}
else
{
    cout << "Resource no longer exists";
}
```

`lock()`:

- Resource alive ho toh temporary `shared_ptr` deta hai.
- Resource destroy ho chuka ho toh empty `shared_ptr` deta hai.

`weak_ptr` ka important use case `shared_ptr` ke circular ownership problems ko avoid karna hai.

### **Part 6 — Circular Reference Problem**

Imagine karo do objects hain:

- Object A ke paas B ka owning `shared_ptr`.
- Object B ke paas A ka owning `shared_ptr`.

Diagram:

```plaintext
Object A --------shared_ptr--------> Object B
   ^                                   |
   |                                   |
   +-------------shared_ptr------------+
```

Ab problem kya hai?

Agar external references remove bhi ho jayein, A aur B ek doosre ko own karte rehte hain.

Unka reference count zero nahi hota.

Result: memory release nahi hoti.

Is problem ko **Circular Reference** kehte hain.

Solution: relationship ke ek side par `weak_ptr` use karna.

```cpp
#include <memory>
using namespace std;

struct B;

struct A
{
    shared_ptr<B> b;
};

struct B
{
    weak_ptr<A> a;
};
```

Ab B, A ko observe karega, lekin own nahi karega.

Is tarah circular ownership avoid ho sakti hai.

### **Part 7 — Smart Pointers Comparison**

| Feature            | `unique_ptr` | `shared_ptr`    | `weak_ptr`                    |
| ------------------ | ------------ | --------------- | ----------------------------- |
| Ownership          | Exclusive    | Shared          | None                          |
| Copy               | No           | Yes             | Yes                           |
| Move               | Yes          | Yes             | Yes                           |
| Reference counting | No           | Yes             | Observes shared control block |
| Automatic cleanup  | Yes          | Yes             | Does not own resource         |
| Main use           | Single owner | Multiple owners | Non-owning observation        |

### **Part 8 — Dynamic Arrays with Smart Pointers**

`unique_ptr` dynamic arrays ko bhi manage kar sakta hai.

Example:

```cpp
#include <iostream>
#include <memory>
using namespace std;

int main()
{
    int size = 5;

    unique_ptr<int[]> arr = make_unique<int[]>(size);

    for (int i = 0; i < size; i++)
    {
        arr[i] = (i + 1) * 10;
    }

    for (int i = 0; i < size; i++)
    {
        cout << arr[i] << " ";
    }

    return 0;
}
```

Output:

```plaintext
10 20 30 40 50
```

Yahan bhi manual `delete[]` ki zaroorat nahi.

`unique_ptr<int[]>` array cleanup automatically handle karta hai.

### **Part 9 — Important Best Practices**

Modern C++ mein generally yeh preferences rakho:

1. Agar dynamic array/container chahiye, toh usually `vector` prefer karo.
2. Agar single dynamically managed object ka ek owner hai, toh `unique_ptr` prefer karo.
3. Agar genuinely multiple owners required hain, toh `shared_ptr` use karo.
4. Agar shared resource ko observe karna hai without ownership, toh `weak_ptr` use karo.
5. Raw pointers ko generally non-owning access ke liye use karo.
6. Smart pointer ke managed resource ko manually `delete` mat karo.

Example:

```cpp
unique_ptr<int> ptr = make_unique<int>(50);

// Do not do this:
// delete ptr.get();
```

`get()` raw pointer deta hai, ownership transfer nahi karta. Us raw pointer ko delete karna smart pointer ke andar dangling pointer create kar sakta hai.

## **Part 10 — Practice Questions**

Ab concepts test karte hain.

**Q1. Output Prediction**

```cpp
#include <iostream>
#include <memory>
using namespace std;

int main()
{
    shared_ptr<int> p1 = make_shared<int>(10);

    shared_ptr<int> p2 = p1;

    cout << p1.use_count() << endl;

    p2.reset();

    cout << p1.use_count() << endl;

    cout << *p1 << endl;

    return 0;
}
```

Output predict karo.

**Q2. Find the Error**

```cpp
unique_ptr<int> p1 = make_unique<int>(50);

unique_ptr<int> p2 = p1;
```

Error kya hai aur correct ownership transfer kaise karoge?

**Q3. Conceptual**

`weak_ptr` resource ko alive kyun nahi rakhta, jabke `shared_ptr` rakhta hai?

**Q4. Coding Challenge**

Ek program banao jo:

1. `unique_ptr` se dynamic integer array allocate kare.
2. User se 5 integers input le.
3. Array print kare.
4. Maximum aur minimum value find kare.
5. Manual `delete[]` use na kare.

**Q5. Interview Question**

RAII kya hai? Smart pointers is concept ko practically kaise implement karte hain?

## **Part 6 Complete — Revision**

Aaj humne cover kiya:

- Smart pointers ka purpose.
- RAII.
- `unique_ptr` and ownership transfer.
- `shared_ptr` and reference counting.
- `weak_ptr` and `lock()`.
- Circular reference problem.
- Smart pointers with dynamic arrays.
- Modern C++ memory management best practices.