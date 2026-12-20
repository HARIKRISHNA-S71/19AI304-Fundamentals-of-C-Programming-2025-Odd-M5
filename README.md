# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M5
# IAPR-5- Module 5 - FoC
## 9. Implementation of recursion.
## 10. Implementation of programs using pointer arithmetic.
# Ex.No:21
  Implement a C program to demonstrate call by value and call by reference by swapping two integers using separate functions.
# Date : 11/11/2026
# Aim:
 To implement a C program that illustrates the difference between call by value and call by reference by swapping two integer variables using two separate functions.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Declare two functions:
  - `swapv(int, int)` for swapping using call by value  
  - `swapr(int *, int *)` for swapping using call by reference
### Step 4: 
  In the `main()` function, declare two integer variables `a` and `b` and initialize them with values (e.g., 10 and 20).
### Step 5: 
  Print the values of `a` and `b` before calling `swapv()`.
### Step 6: 
  Call the function `swapv(a, b)` and print the values of `a` and `b` after the function call to show that call by value does not change the original values.
### Step 7: 
  Print the values of `a` and `b` before calling `swapr()`.
### Step 8: 
  Call the function `swapr(&a, &b)` using the addresses of `a` and `b`.
### Step 9: 
  Print the values of `a` and `b` after the `swapr()` function call to show that call by reference successfully swaps the original values.
### Step 10: 
  Inside `swapv(x, y)` function:
  - **Step 10.1:** Swap the values of `x` and `y` using a temporary variable.  
  - **Step 10.2:** Print the swapped values (formal parameters).
### Step 11: 
  Inside `swapr(*x, *y)` function:
  - **Step 11.1:** Swap the values pointed to by `x` and `y`.  
  - **Step 11.2:** Print the swapped values (affects actual parameters).
### Step 12: 
  Stop
# Program:
```
#include <stdio.h>

/* Call by value: a and b are copies, so the originals are unaffected */
void swapByValue(int a, int b)
{
    int temp;

    printf("  Inside swapByValue (before swap): a = %d, b = %d\n", a, b);
    temp = a;
    a = b;
    b = temp;
    printf("  Inside swapByValue (after swap) : a = %d, b = %d\n", a, b);
}

/* Call by reference: a and b hold addresses of the originals */
void swapByReference(int *a, int *b)
{
    int temp;

    printf("  Inside swapByReference (before swap): *a = %d, *b = %d\n", *a, *b);
    temp = *a;
    *a = *b;
    *b = temp;
    printf("  Inside swapByReference (after swap) : *a = %d, *b = %d\n", *a, *b);
}

int main(void)
{
    int x, y;

    printf("Enter two integers: ");
    if (scanf("%d %d", &x, &y) != 2) {
        printf("Invalid input.\n");
        return 1;
    }

    printf("\nOriginal values in main: x = %d, y = %d\n", x, y);

    printf("\nCalling swapByValue(x, y):\n");
    swapByValue(x, y);
    printf("Back in main: x = %d, y = %d  (unchanged)\n", x, y);

    printf("\nCalling swapByReference(&x, &y):\n");
    swapByReference(&x, &y);
    printf("Back in main: x = %d, y = %d  (swapped)\n", x, y);

    return 0;
}
```
# Output:
<img width="1417" height="647" alt="image" src="https://github.com/user-attachments/assets/7ad207e3-bbf3-414a-89ca-ab2b38ea5c0e" />

# Result: 
  Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M5
# IAPR-5- Module 5 - FoC
# Ex.No:22
  Implement a C program to generate the Fibonacci series using a recursive function. The program should accept a positive integer n and display the first n terms of the Fibonacci sequence.
# Date : 11/11/2026
# Aim:
  To implement a C program that uses a recursive function to generate and display the Fibonacci series for a given number of terms.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Declare a recursive function `fibo(int x)` that returns the Fibonacci number at position `x`.  
### Step 4:
  In the `main()` function, declare variables `n` and `i`.  
### Step 5:
  Prompt the user to enter a positive integer `n`.  
### Step 6:
  Read the value of `n`.  
### Step 7:
  Display a message indicating that the Fibonacci series of `n` terms will be printed.  
### Step 8:
  Use a `for` loop from `i = 0` to `i < n` to:  
  - **Step 8.1:** Call the recursive function `fibo(i)`  
  - **Step 8.2:** Print the returned Fibonacci value  
### Step 9:
 Define the recursive function `fibo(x)` as follows:  
 - **Step 9.1:** If `x == 0` or `x == 1`, return `x`.  
 - **Step 9.2:** Otherwise, return `fibo(x - 1) + fibo(x - 2)`.  
### Step 10:
  Stop
# Program:
```
/* Date : 11/11/2026 */
/* Program: Fibonacci series using recursion */

#include <stdio.h>

/* Returns the n-th Fibonacci number (0-indexed): F(0) = 0, F(1) = 1 */
long long fibonacci(int n)
{
    if (n == 0)
        return 0;
    if (n == 1)
        return 1;
    return fibonacci(n - 1) + fibonacci(n - 2);
}

int main(void)
{
    int n, i;

    printf("Enter a positive integer n: ");
    if (scanf("%d", &n) != 1 || n <= 0) {
        printf("Invalid input. Please enter a positive integer.\n");
        return 1;
    }

    if (n > 40)
        printf("Note: large values of n will be slow with plain recursion.\n");

    printf("First %d terms of the Fibonacci series:\n", n);
    for (i = 0; i < n; i++)
        printf("%lld ", fibonacci(i));
    printf("\n");

    return 0;
}
```
# Output:
<img width="1308" height="657" alt="image" src="https://github.com/user-attachments/assets/08488c2f-b588-495e-a13e-12d6363a8d60" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M5
# IAPR-5- Module 5 - FoC
# Ex.No:23
   Implement a C program to demonstrate recursion by printing a sequence of even or odd numbers from a given lower limit to an upper limit, with each recursive call progressing by 2.
# Date : 11/11/2026
# Aim:
  To implement a C program that uses a recursive function to print even or odd numbers in a specified range based on the starting value provided by the user.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>. 
### Step 3:
  Declare a recursive function `printEvenOdd(int cur, int limit)` to print numbers from `cur` to `limit` with a step of 2.
### Step 4:
  In the `main()` function, declare two integer variables: `lowerLimit` and `upperLimit`.
### Step 5:
  Prompt the user to enter the lower limit of the range.
### Step 6:
  Read and store the lower limit.
### Step 7:
  Prompt the user to enter the upper limit of the range.
### Step 8:
  Read and store the upper limit.
### Step 9:
  Display a message indicating that the even/odd numbers in the given range will be printed.
### Step 10:
  Call the recursive function `printEvenOdd(lowerLimit, upperLimit)`.
### Step 11:
  Inside the function `printEvenOdd(cur, limit)`:
  - **Step 11.1:** If `cur > limit`, terminate the recursion.  
  - **Step 11.2:** If `cur == limit`, print the value without a trailing comma.  
  - **Step 11.3:** Otherwise, print the current value followed by a comma.  
  - **Step 11.4:** Recursively call `printEvenOdd(cur + 2, limit)` to print the next number.
### Step 12:
  Stop
# Program:
```
#include <stdio.h>

/* Prints numbers from 'current' up to 'upper', moving ahead by 2 each call */
void printSequence(int current, int upper)
{
    /* Base case: stop when the limit is crossed */
    if (current > upper)
        return;

    printf("%d ", current);

    /* Recursive case: move to the next even/odd number */
    printSequence(current + 2, upper);
}

int main(void)
{
    int lower, upper, choice, start;

    printf("Enter lower limit: ");
    if (scanf("%d", &lower) != 1) {
        printf("Invalid input.\n");
        return 1;
    }

    printf("Enter upper limit: ");
    if (scanf("%d", &upper) != 1) {
        printf("Invalid input.\n");
        return 1;
    }

    if (lower > upper) {
        printf("Invalid range: lower limit must not exceed upper limit.\n");
        return 1;
    }

    printf("Choose the sequence type:\n");
    printf("1. Even numbers\n");
    printf("2. Odd numbers\n");
    printf("Enter your choice (1 or 2): ");
    if (scanf("%d", &choice) != 1 || (choice != 1 && choice != 2)) {
        printf("Invalid choice. Please enter 1 or 2.\n");
        return 1;
    }

    /* Move the starting point to the first number of the required type */
    start = lower;
    if (choice == 1 && start % 2 != 0)
        start++;                      /* need an even start */
    else if (choice == 2 && start % 2 == 0)
        start++;                      /* need an odd start  */

    printf("\n%s numbers from %d to %d:\n",
           (choice == 1) ? "Even" : "Odd", lower, upper);

    if (start > upper)
        printf("No such numbers in this range.");
    else
        printSequence(start, upper);

    printf("\n");
    return 0;
}
```
# Output:
<img width="1300" height="671" alt="image" src="https://github.com/user-attachments/assets/522ac4aa-f4ba-408d-9f96-de1d0d1b3512" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M5
# IAPR-5- Module 5 - FoC
# Ex.No:24
   Implement a C program that dynamically allocates memory using calloc(), accepts integer inputs from the user, computes their sum, and prints the sum.
# Date : 11/11/2026
# Aim:
  To implement a C program that dynamically allocates memory for an array of integers using calloc(), accepts elements from the user, computes their sum, and displays the sum.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>. 
### Step 3:
  a. Declare a pointer `ptr` to `int`.  
  b. Declare integers `n`, `i`, and `sum` (initialize `sum = 0`).
### Step 4:
  Read the integer `n` from the user (the number of integers to be stored).
### Step 5:
  Use the `calloc()` function to allocate memory for `n` integers:  
  `ptr = calloc(n, sizeof(int))`
### Step 6:
  If `ptr` is not `NULL`, continue to the next step; otherwise, memory allocation failed (the program exits).
### Step 7:
  For each `i` from `0` to `n - 1`:  
  a. Read an integer from the user.  
  b. Store it at memory location `ptr + i`.
### Step 8:
  For each `i` from `0` to `n - 1`:  
  a. Access the value stored at `ptr + i`.  
  b. Add it to `sum`.
### Step 9:
  Print the value of `sum`.
### Step 10:
  Call `free(ptr);` to release the memory allocated by `calloc()`.
### Step 11:
  Stop
# Program:
```
#include <stdio.h>
#include <stdlib.h>

int main(void)
{
    int *arr;
    int n, i;
    long long sum = 0;

    printf("Enter the number of integers: ");
    if (scanf("%d", &n) != 1 || n <= 0) {
        printf("Invalid input. Please enter a positive integer.\n");
        return 1;
    }

    /* Allocate n integers, each initialized to 0 */
    arr = (int *)calloc(n, sizeof(int));
    if (arr == NULL) {
        printf("Memory allocation failed.\n");
        return 1;
    }

    printf("Enter %d integers:\n", n);
    for (i = 0; i < n; i++) {
        if (scanf("%d", &arr[i]) != 1) {
            printf("Invalid input.\n");
            free(arr);
            return 1;
        }
    }

    for (i = 0; i < n; i++)
        sum += arr[i];

    printf("Sum = %lld\n", sum);

    /* Release the allocated memory */
    free(arr);
    arr = NULL;

    return 0;
}
```
# Output:
<img width="1381" height="711" alt="image" src="https://github.com/user-attachments/assets/5f0d19cf-4cc2-4e91-ab11-9df484ac8339" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M5
# IAPR-5- Module 5 - FoC
# Ex.No:25
   Implement a C program that reads a set of integers into an array and displays the array elements using a user-defined function.
# Date : 11/11/2026
# Aim:
  To implement a C program that reads integers into an array and displays the elements using a user-defined function.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>. 
### Step 3:
  Declare the function prototype: `void displayArray(int *arr, int size);`
### Step 4:
  In the `main()` function, declare an integer array of size 5 and a loop variable.
### Step 5:
  Prompt the user to enter the required number of integers.
### Step 6:
  Read the integers from the user and store them in the array using a loop.
### Step 7:
  Call the `displayArray` function, passing the array and its size as arguments.
### Step 8:
  Define the function `displayArray(int *arr, int size)` to print the array elements:  
  - Loop through the array using either pointer arithmetic (`*(arr + i)`) or array indexing (`arr[i]`).  
  - Print each element.
### Step 9:
  Return to the `main()` function after displaying the array.
### Step 10:
  Stop
# Program:
```
#include <stdio.h>

#define MAX 100

/* Prints all elements of the array */
void displayArray(int arr[], int n)
{
    int i;

    printf("Array elements: ");
    for (i = 0; i < n; i++)
        printf("%d ", arr[i]);
    printf("\n");
}

int main(void)
{
    int arr[MAX];
    int n, i;

    printf("Enter the number of elements (1 to %d): ", MAX);
    if (scanf("%d", &n) != 1 || n < 1 || n > MAX) {
        printf("Invalid size. Please enter a value between 1 and %d.\n", MAX);
        return 1;
    }

    printf("Enter %d integers:\n", n);
    for (i = 0; i < n; i++) {
        if (scanf("%d", &arr[i]) != 1) {
            printf("Invalid input.\n");
            return 1;
        }
    }

    displayArray(arr, n);

    return 0;
}
```
# Output:
<img width="1318" height="662" alt="image" src="https://github.com/user-attachments/assets/50fdbc47-e8d3-4a5f-a3e2-1ad157213654" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.
