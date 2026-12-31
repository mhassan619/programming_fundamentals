# **Chapter 14 — Dynamic Memory**

## **Part 5: Dynamic 2D Arrays**

Ab hum dynamic memory ka ek important concept cover karenge: **Dynamic 2D Arrays**.

Pehle humne 1D dynamic array dekha tha:

```cpp
int* arr = new int[5];
```

Ismein 5 integers ke liye dynamically memory allocate hoti hai.

Lekin agar humein rows aur columns wali matrix chahiye, jaise:

```plaintext
1  2  3
4  5  6
7  8  9
```

Toh hum Dynamic 2D Array use kar sakte hain.

### **Part 1 — Dynamic 2D Array ki zaroorat kyun?**

Normal 2D array:

```cpp
int arr[3][4];
```

Ismein rows aur columns compile time par fixed hain.

Lekin agar user runtime par rows aur columns enter kare:

```cpp
int rows, cols;

cin >> rows >> cols;
```

Toh hum dynamic allocation use kar sakte hain.

Example: user `3 4` enter kare, toh 3 rows aur 4 columns ka matrix allocate hoga.

### **Part 2 — Dynamic 2D Array using Double Pointer**

Sabse common approach:

```cpp
int** arr = new int*[rows];
```

Is line ko carefully samjho.

- `int*` ka matlab integer ka pointer.
- `int**` ka matlab pointer to pointer.
- `new int*[rows]` pointers ka array allocate karta hai.
- Har pointer ek row ko point karega.

Abhi sirf rows ke pointers allocate hue hain. Actual integers ki memory abhi allocate nahi hui.

**Step 1: Rows ke pointers allocate karna**

```cpp
int** arr = new int*[rows];
```

Suppose:

```cpp
int rows = 3;
int cols = 4;
```

Conceptual structure:

```plaintext
arr
 |
 v
+---------+
| arr[0]  | ----> ?
| arr[1]  | ----> ?
| arr[2]  | ----> ?
+---------+
```

Abhi har row ka pointer kisi allocated integer array ko point nahi kar raha.

**Step 2: Har row ki memory allocate karna**

```cpp
for (int i = 0; i < rows; i++)
{
    arr[i] = new int[cols];
}
```

Ab har row ke liye 4 integers allocate honge.

Conceptual structure:

```plaintext
arr
 |
 v
+---------+       +-------------------+
| arr[0]  | ----> | 0 | 0 | 0 | 0     |
+---------+       +-------------------+

+---------+       +-------------------+
| arr[1]  | ----> | 0 | 0 | 0 | 0     |
+---------+       +-------------------+

+---------+       +-------------------+
| arr[2]  | ----> | 0 | 0 | 0 | 0     |
+---------+       +-------------------+
```

Note: `new int[cols]` integers ko initialize nahi karta. Diagram mein zeros sirf structure samjhane ke liye hain; actual values initially indeterminate hoti hain.

Ab hamare paas 3 rows aur 4 columns ka dynamic 2D array hai.

### **Part 3 — Complete Program**

```cpp
#include <iostream>
using namespace std;

int main()
{
    int rows, cols;

    cout << "Enter rows: ";
    cin >> rows;

    cout << "Enter columns: ";
    cin >> cols;

    // Allocate row pointers
    int** arr = new int*[rows];

    // Allocate each row
    for (int i = 0; i < rows; i++)
    {
        arr[i] = new int[cols];
    }

    // Input
    cout << "Enter matrix elements:\n";

    for (int i = 0; i < rows; i++)
    {
        for (int j = 0; j < cols; j++)
        {
            cin >> arr[i][j];
        }
    }

    // Output
    cout << "\nMatrix:\n";

    for (int i = 0; i < rows; i++)
    {
        for (int j = 0; j < cols; j++)
        {
            cout << arr[i][j] << " ";
        }

        cout << endl;
    }

    // Deallocate memory
    for (int i = 0; i < rows; i++)
    {
        delete[] arr[i];
    }

    delete[] arr;

    return 0;
}
```

### **Part 4 — Code ko deeply understand karo**

**1.&#x20;**`int** arr = new int*[rows];`

Pointers ka array create hota hai.

Agar `rows = 3` hai toh 3 pointer variables ki space allocate hogi.

**2.&#x20;**`arr[i] = new int[cols];`

Har pointer ko ek dynamically allocated integer array assign hota hai.

**3.&#x20;**`arr[i][j]`

Yeh 2D indexing hai.

Iska matlab:

- `i` row number hai.
- `j` column number hai.

For example:

```cpp
arr[1][2] = 50;
```

Row 1 aur column 2 par value 50 store hogi.

Yaad rakho indexing zero se start hoti hai.

**4. Memory cleanup**

```cpp
for (int i = 0; i < rows; i++)
{
    delete[] arr[i];
}

delete[] arr;
```

Yahan order bohat important hai.

Pehle har row ki allocated memory release hogi. Uske baad pointers ke main array ko delete karenge.

Agar pehle `arr` delete kar diya, toh `arr[i]` access karne ke liye pointer array hi available nahi rahega.

### **Part 5 — Important Concept: Is&#x20;**`int**`**&#x20;a Contiguous 2D Array?**

Yeh interview aur conceptual understanding ke liye important hai.

Jab hum yeh karte hain:

```cpp
int** arr = new int*[rows];

for (int i = 0; i < rows; i++)
{
    arr[i] = new int[cols];
}
```

Toh har row separately allocate hoti hai.

Iska matlab yeh zaroori nahi ke saari rows memory mein ek doosre ke bilkul saath hon.

```plaintext
Pointer Array:

arr ---> [row 0 pointer]
         [row 1 pointer]
         [row 2 pointer]


Heap:

row 0 ---> [1] [2] [3]

row 1 ---> [4] [5] [6]

row 2 ---> [7] [8] [9]
```

**Important:** `int**` automatically ek continuous 2D memory block represent nahi karta.

### **Part 6 — Alternative: Contiguous Dynamic 2D Array**

Ek aur approach hai jismein poora matrix ek hi continuous block mein allocate hota hai.

```cpp
int* arr = new int[rows * cols];
```

Ab indexing manually calculate karni hogi:

```cpp
arr[i * cols + j]
```

Yeh formula samjho:

- `i * cols` humein current row ka starting position deta hai.
- `+ j` humein us row ke required column tak le jata hai.

Example:

```cpp
int rows = 3;
int cols = 4;

int* arr = new int[rows * cols];

arr[0 * cols + 0] = 10;
arr[0 * cols + 1] = 20;
arr[1 * cols + 0] = 30;
arr[2 * cols + 3] = 40;

delete[] arr;
```

Mapping:

```plaintext
2D View:

10  20  ?  ?
30  ?   ?  ?
?   ?   ?  40


1D Memory:

[10] [20] [?] [?] [30] [?] [?] [?] [?] [?] [?] [40]
```

Is approach ka faida yeh hai ke poora matrix ek continuous block mein hota hai aur cleanup bhi simple hai:

```cpp
delete[] arr;
```

### **Part 7 — Ragged Arrays**

`int**` approach ka ek interesting advantage yeh hai ke har row ka size different bhi ho sakta hai.

Example:

```cpp
int** arr = new int*[3];

arr[0] = new int[2];
arr[1] = new int[4];
arr[2] = new int[3];
```

Structure:

```plaintext
Row 0: [1] [2]

Row 1: [3] [4] [5] [6]

Row 2: [7] [8] [9]
```

Isko **Ragged Array** kehte hain.

Cleanup:

```cpp
for (int i = 0; i < 3; i++)
{
    delete[] arr[i];
}

delete[] arr;
```

### **Part 8 — Common Mistakes**

**Mistake 1: Sirf pointers allocate karna**

```cpp
int** arr = new int*[3];

arr[0][0] = 10; // Undefined behavior!
```

Kyun?

Kyunke `arr[0]` abhi kisi valid integer array ko point nahi kar raha.

**Mistake 2: Rows delete na karna**

```cpp
delete[] arr;
```

Agar sirf yeh likha aur individual rows delete nahi ki, toh unki allocated memory leak ho sakti hai.

**Mistake 3: Wrong deletion**

```cpp
delete arr[i]; // Wrong
```

Kyunke row `new int[cols]` se allocate hui thi, isliye:

```cpp
delete[] arr[i];
```

use karna hai.

**Mistake 4: Out-of-bounds access**

Agar:

```cpp
int rows = 3;
int cols = 4;
```

Toh valid indexes:

```plaintext
Rows:    0, 1, 2
Columns: 0, 1, 2, 3
```

`arr[3][0]` ya `arr[0][4]` valid nahi hain.

## **Part 9 — Practice Questions**

Ab tumhari practice. Pehle khud solve karna.

**Q1. Output Prediction**

```cpp
int** arr = new int*[2];

for (int i = 0; i < 2; i++)
{
    arr[i] = new int[3];
}

int value = 1;

for (int i = 0; i < 2; i++)
{
    for (int j = 0; j < 3; j++)
    {
        arr[i][j] = value++;
    }
}

cout << arr[0][2] << endl;
cout << arr[1][0] << endl;
cout << arr[1][2] << endl;

for (int i = 0; i < 2; i++)
    delete[] arr[i];

delete[] arr;
```

**Q2. Find the Mistake**

```cpp
int** arr = new int*[3];

for (int i = 0; i < 3; i++)
{
    arr[i] = new int[4];
}

delete[] arr;
```

Is code mein memory management ka kya issue hai?

**Q3. Coding Challenge**

User se rows aur columns input lo, phir:

1. Dynamic 2D array allocate karo.
2. Matrix ke elements input lo.
3. Har row ka sum calculate karo.
4. Har column ka sum calculate karo.
5. Complete memory properly release karo.

**Q4. Conceptual Question**

`int** arr` aur `int* arr = new int[rows * cols]` mein memory allocation ka fundamental difference kya hai?

## **Part 5 Complete — Quick Revision**

| Concept             | Important Point                         |
| ------------------- | --------------------------------------- |
| `new int*[rows]`    | Row pointers allocate karta hai         |
| `new int[cols]`     | Individual row allocate karta hai       |
| `arr[i][j]`         | 2D indexing                             |
| `delete[] arr[i]`   | Individual row release                  |
| `delete[] arr`      | Pointer array release                   |
| `int**`             | Rows ka continuous hona guaranteed nahi |
| `arr[i * cols + j]` | Contiguous 2D indexing                  |
| Ragged Array        | Different rows ke different sizes       |