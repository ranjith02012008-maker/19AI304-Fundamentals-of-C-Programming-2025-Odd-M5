# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M5
# IAPR-5- Module 5 - FoC
## 9. Implementation of recursion.
## 10. Implementation of programs using pointer arithmetic.
# Ex.No:21
  Implement a C program to demonstrate call by value and call by reference by swapping two integers using separate functions.
# Date : 02/12/2026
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
#include <stdio.h>

/* Function declarations */
void swapv(int x, int y);
void swapr(int *x, int *y);

int main() {
    int a = 10, b = 20;

    /* Call by Value demonstration */
    printf("Before swapv (Call by Value): a = %d, b = %d\n", a, b);
    swapv(a, b);
    printf("After swapv (Call by Value):  a = %d, b = %d\n\n", a, b);

    /* Call by Reference demonstration */
    printf("Before swapr (Call by Reference): a = %d, b = %d\n", a, b);
    swapr(&a, &b);
    printf("After swapr (Call by Reference):  a = %d, b = %d\n", a, b);

    return 0;
}

/* Swaps copies of values; original variables in main() remain unchanged */
void swapv(int x, int y) {
    int temp;
    temp = x;
    x = y;
    y = temp;
    printf("Inside swapv (formal parameters): x = %d, y = %d\n", x, y);
}

/* Swaps values at memory addresses; original variables in main() are updated */
void swapr(int *x, int *y) {
    int temp;
    temp = *x;
    *x = *y;
    *y = temp;
    printf("Inside swapr (dereferenced pointers): *x = %d, *y = %d\n", *x, *y);
}
# Output:
<img width="670" height="385" alt="Screenshot 2026-12-17 102235" src="https://github.com/user-attachments/assets/ea715b45-981e-491f-a18d-ebd7cf86b223" />

# Result: 
  Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M5
# IAPR-5- Module 5 - FoC
# Ex.No:22
  Implement a C program to generate the Fibonacci series using a recursive function. The program should accept a positive integer n and display the first n terms of the Fibonacci sequence.
# Date : 02/12/2026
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
#include <stdio.h>

/* Function declaration */
int fibo(int x);

int main() {
    int n, i;

    printf("Enter the number of terms (n): ");
    scanf("%d", &n);

    if (n <= 0) {
        printf("Please enter a positive integer.\n");
        return 1;
    }

    printf("Fibonacci series of %d terms:\n", n);
    for (i = 0; i < n; i++) {
        printf("%d ", fibo(i));
    }
    printf("\n");

    return 0;
}

/* Recursive function to return the Fibonacci number at position x */
int fibo(int x) {
    if (x == 0 || x == 1) {
        return x;
    } else {
        return fibo(x - 1) + fibo(x - 2);
    }
}
# Output:
<img width="926" height="552" alt="Screenshot 2026-12-17 102404" src="https://github.com/user-attachments/assets/5cdee653-eb94-49c8-baca-22d607a21636" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M5
# IAPR-5- Module 5 - FoC
# Ex.No:23
   Implement a C program to demonstrate recursion by printing a sequence of even or odd numbers from a given lower limit to an upper limit, with each recursive call progressing by 2.
# Date : 02/12/2026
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
#include <stdio.h>

/* Function declaration */
void printEvenOdd(int cur, int limit);

int main() {
    int lowerLimit, upperLimit;

    printf("Enter lower limit: ");
    scanf("%d", &lowerLimit);

    printf("Enter upper limit: ");
    scanf("%d", &upperLimit);

    printf("Even/Odd numbers from %d to %d are:\n", lowerLimit, upperLimit);
    printEvenOdd(lowerLimit, upperLimit);
    printf("\n");

    return 0;
}

/* Recursive function to print even or odd numbers in a given range */
void printEvenOdd(int cur, int limit) {
    if (cur > limit) {
        return;
    }

    printf("%d ", cur);

    /* Recursively call to print next even or odd number */
    printEvenOdd(cur + 2, limit);
}
# Output:
<img width="926" height="552" alt="Screenshot 2026-12-17 102404" src="https://github.com/user-attachments/assets/5f9bbe8f-9687-4bd0-93b7-b6ea5cce4994" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M5
# IAPR-5- Module 5 - FoC
# Ex.No:24
   Implement a C program that dynamically allocates memory using calloc(), accepts integer inputs from the user, computes their sum, and prints the sum.
# Date : 02/12/2026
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
#include <stdio.h>
#include <stdlib.h>

int main() {
    int *ptr;
    int n, i, sum = 0;

    printf("Enter the number of integers: ");
    scanf("%d", &n);

    if (n <= 0) {
        printf("Please enter a positive number of elements.\n");
        return 1;
    }

    /* Dynamically allocate memory for n integers initialized to 0 */
    ptr = (int *)calloc(n, sizeof(int));

    if (ptr == NULL) {
        printf("Memory allocation failed.\n");
        return 1;
    }

    printf("Enter %d integers:\n", n);
    for (i = 0; i < n; i++) {
        scanf("%d", ptr + i);
    }

    for (i = 0; i < n; i++) {
        sum += *(ptr + i);
    }

    printf("Sum of the entered integers = %d\n", sum);

    /* Free allocated memory */
    free(ptr);
    ptr = NULL;

    return 0;
}
# Output:
<img width="672" height="310" alt="Screenshot 2026-12-17 103204" src="https://github.com/user-attachments/assets/b5377352-44a1-40c2-88b0-91781f03274d" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M5
# IAPR-5- Module 5 - FoC
# Ex.No:25
   Implement a C program that reads a set of integers into an array and displays the array elements using a user-defined function.
# Date : 02/12/2026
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
#include <stdio.h>

/* Function prototype */
void displayArray(int *arr, int size);

int main() {
    int arr[5];
    int i, size;

    printf("Enter the number of elements (up to 5): ");
    scanf("%d", &size);

    if (size <= 0 || size > 5) {
        printf("Please enter a size between 1 and 5.\n");
        return 1;
    }

    printf("Enter %d integers:\n", size);
    for (i = 0; i < size; i++) {
        scanf("%d", &arr[i]);
    }

    /* Call displayArray passing the array and its size */
    displayArray(arr, size);

    return 0;
}

/* User-defined function to display array elements using pointer arithmetic */
void displayArray(int *arr, int size) {
    int i;
    printf("Array elements are:\n");
    for (i = 0; i < size; i++) {
        printf("%d ", *(arr + i));
    }
    printf("\n");
}
# Output:
<img width="632" height="420" alt="Screenshot 2026-12-17 103413" src="https://github.com/user-attachments/assets/e43f9b9f-6756-45b8-a918-a0567b36138a" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.
