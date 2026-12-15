# JOBSHEET 14 - RECURSIVE FUNCTIONS

![Java](https://img.shields.io/badge/Java-21-orange?logo=openjdk&logoColor=white)
![Topic](https://img.shields.io/badge/Topic-Recursive_Functions-blue)
![Jobsheet](https://img.shields.io/badge/Jobsheet-14-success)
![Class](https://img.shields.io/badge/Class-TI__1I-purple)

## Student Identity

- **Name:** Raul Ibrahim Hernov
- **NIM:** 264107020258
- **Study Program:** D-IV Informatics Engineering
- **Class:** TI_1I
- **Attendance Number:** 25

---

## 1. OBJECTIVE

In this practicum, I learn:

1. The concept of recursive functions.
2. How to write recursive functions in Java program code.

> [!NOTE]
> All outputs in this report come from real runs of my programs.

---

## 2. LABS & ACTIVITIES

### 2.1 Experiment 1: Factorial Function Using Recursion and Iteration

In this experiment, I make a program to calculate the factorial of a number with a recursive function. I also make an iterative function (with a loop) to compare the two ways.

#### 2.1.1 Program Code Java

The project name is `Recursion` and the file name is `Experiment1`.

```java
package recursion;

public class Experiment1 {
    static int factorialRecursive(int n) {
        if (n == 0) {
            return (1);
        } else {
            return (n * factorialRecursive(n - 1));
        }
    }

    static int factorialIterative(int n) {
        int factor = 1;
        for (int i = n; i >= 1; i--) {
            factor = factor * i;
        }
        return factor;
    }

    public static void main(String[] args) {
        System.out.println(factorialRecursive(5));
        System.out.println(factorialIterative(5));
    }
}
```

#### 2.1.2 Execution Result / Screenshot Output

```
120
120
```

Both functions give the same result: 5! = 5 x 4 x 3 x 2 x 1 = 120.

The call `factorialRecursive(5)` works like this:

```
5 * factorialRecursive(4)
    4 * factorialRecursive(3)
        3 * factorialRecursive(2)
            2 * factorialRecursive(1)
                1 * factorialRecursive(0)
                    return 1            (Base Case, n = 0)
                return 1 * 1 = 1
            return 2 * 1 = 2
        return 3 * 2 = 6
    return 4 * 6 = 24
return 5 * 24 = 120
```

#### 2.1.3 Answers to Questions / Reflection Questions

$\color{#0969da}{\textbf{Question 1:}}$ **What is a recursive function? Point out the Base Case and the Recursion Call in the factorialRecursive() function, and explain the purpose of each.**

$\color{#1a7f37}{\textbf{Answer:}}$ A recursive function is a function that calls itself to solve a problem. The big problem is changed into a smaller problem of the same type, until the problem is so small that it can be answered directly.

In `factorialRecursive()`:

| Part | Code | Purpose |
|---|---|---|
| Base Case | `if (n == 0) { return (1); }` | The stopping point. When `n` is 0, the function returns 1 and does not call itself again. Without it, the function never stops. |
| Recursion Call | `return (n * factorialRecursive(n - 1));` | The function calls itself with a smaller value (`n - 1`). So every call moves closer to the base case. |

$\color{#0969da}{\textbf{Question 2:}}$ **Run the program with n = 0, 1, and 5. Compare the results of factorialRecursive() and factorialIterative(). Explain the difference in the execution flow of the two functions.**

$\color{#1a7f37}{\textbf{Answer:}}$ I change the `main` function to test the three values:

```java
public static void main(String[] args) {
    System.out.println("n = 0 -> recursive: " + factorialRecursive(0) + ", iterative: " + factorialIterative(0));
    System.out.println("n = 1 -> recursive: " + factorialRecursive(1) + ", iterative: " + factorialIterative(1));
    System.out.println("n = 5 -> recursive: " + factorialRecursive(5) + ", iterative: " + factorialIterative(5));
}
```

```
n = 0 -> recursive: 1, iterative: 1
n = 1 -> recursive: 1, iterative: 1
n = 5 -> recursive: 120, iterative: 120
```

| n | factorialRecursive() | factorialIterative() |
|---|---|---|
| 0 | 1 | 1 |
| 1 | 1 | 1 |
| 5 | 120 | 120 |

The results are the same. The difference is in the execution flow:

- **Recursive:** the function calls itself again and again. For n = 5 there are 6 calls (n = 5, 4, 3, 2, 1, 0). Every call waits for the next call to finish, so the calls are stored in the stack memory. After the base case, the results return back one by one (the substitution phase).
- **Iterative:** the function is called only once. A `for` loop repeats the multiplication and keeps the result in the variable `factor`. It does not need a new call for each step, so it uses less memory.

$\color{#0969da}{\textbf{Question 3:}}$ **Without running the program, write out the trace of the expansion phase and the substitution phase for the call factorialRecursive(4). Then run the program to check your result.**

$\color{#1a7f37}{\textbf{Answer:}}$ Expansion phase (the function calls go down until the base case):

```
factorialRecursive(4) = 4 * factorialRecursive(3)
factorialRecursive(3) = 3 * factorialRecursive(2)
factorialRecursive(2) = 2 * factorialRecursive(1)
factorialRecursive(1) = 1 * factorialRecursive(0)
factorialRecursive(0) = 1                          (Base Case)
```

Substitution phase (the values return back):

```
factorialRecursive(1) = 1 * 1 = 1
factorialRecursive(2) = 2 * 1 = 2
factorialRecursive(3) = 3 * 2 = 6
factorialRecursive(4) = 4 * 6 = 24
```

My result is 24. I run `System.out.println(factorialRecursive(4));` to check it:

```
24
```

The program result is the same as my trace.

$\color{#0969da}{\textbf{Question 4:}}$ **Change the Recursion Call from factorialRecursive(n-1) to factorialRecursive(n+1), then run the program with n = 5. Explain why a StackOverflowError occurs, and fix the program code.**

$\color{#1a7f37}{\textbf{Answer:}}$ After I change the recursion call to `n + 1`, I run it with n = 5. This is the result:

```
Exception in thread "main" java.lang.StackOverflowError
	at recursion.Experiment1.factorialRecursive(Experiment1.java:8)
	at recursion.Experiment1.factorialRecursive(Experiment1.java:8)
	at recursion.Experiment1.factorialRecursive(Experiment1.java:8)
	...
```

The error happens because the value of `n` becomes 5, 6, 7, 8, and so on. It goes away from 0, so the base case (`n == 0`) is never reached. The function keeps calling itself without stopping. Every call is saved in the call stack, and the stack memory has a limit. When the stack is full, Java throws `StackOverflowError`.

The fix is to change the recursion call back to `n - 1`, so every call moves closer to the base case:

```java
return (n * factorialRecursive(n - 1));
```

> [!IMPORTANT]
> A recursive function must always move toward its base case. Every recursive call must make the problem smaller. This function also needs `n` to be 0 or more. A negative `n` goes below 0 and never reaches the base case.

---

### 2.2 Experiment 2: Power Function Using Recursion

In this experiment, I make a program to calculate the power of a number with a recursive function.

#### 2.2.1 Program Code Java

```java
package recursion;
import java.util.Scanner;

public class Experiment2 {
    static int calculatePower(int x, int y) {
        if (y == 0) {
            return (1);
        } else {
            return (x * calculatePower(x, y - 1));
        }
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int number, exponent;

        System.out.print("Number to calculate: ");
        number = sc.nextInt();
        System.out.print("Exponent: ");
        exponent = sc.nextInt();

        System.out.println(calculatePower(number, exponent));
        sc.close();
    }
}
```

#### 2.2.2 Execution Result / Screenshot Output

```
Number to calculate: 2
Exponent: 5
32
```

The program calculates 2^5 = 2 x 2 x 2 x 2 x 2 = 32.

#### 2.2.3 Answers to Questions / Reflection Questions

$\color{#0969da}{\textbf{Question 1:}}$ **In Experiment2, explain when the recursive calls of the calculatePower() function stop. Point out the Base Case and the Recursion Call in this function.**

$\color{#1a7f37}{\textbf{Answer:}} The recursive calls stop when the exponent `y` becomes 0.

- **Base Case:** `if (y == 0) { return (1); }`. Any number to the power of 0 is 1, so the function returns 1 directly.
- **Recursion Call:** `return (x * calculatePower(x, y - 1));`. The function multiplies `x` with the result of the same function with exponent `y - 1`. Every call makes the exponent smaller by 1.

For an exponent `y`, the function is called `y + 1` times (from `y` down to 0).

$\color{#0969da}{\textbf{Question 2:}}$ **Predict the results of the calls calculatePower(5,0) and calculatePower(0,5), then run the program to check your answers. Explain the results.**

$\color{#1a7f37}{\textbf{Answer:}}$ My prediction:

- `calculatePower(5,0)` = 1, because `y == 0` is true right away, so the base case returns 1.
- `calculatePower(0,5)` = 0, because the calculation is 0 x 0 x 0 x 0 x 0 x 1 = 0.

I run the program to check:

```
Number to calculate: 5
Exponent: 0
1
```

```
Number to calculate: 0
Exponent: 5
0
```

My predictions are correct. For the first one, there is only one call and no recursion call is made. For the second one, the function goes down 6 calls until `y = 0`, and then every result is multiplied by 0.

$\color{#0969da}{\textbf{Question 3:}}$ **Add program code to print the power calculation series. Example: calculatePower(2,5) prints 2x2x2x2x2x1 = 32.**

$\color{#1a7f37}{\textbf{Answer:}}$ I add a new recursive function `powerSeries()` that returns the series as a String. It has the same base case and recursion call as `calculatePower()`.

```java
static String powerSeries(int x, int y) {
    if (y == 0) {
        return "1";
    } else {
        return x + "x" + powerSeries(x, y - 1);
    }
}
```

In the main function, I print the series and the result together:

```java
System.out.println("Recursive: " + powerSeries(number, exponent)
        + " = " + calculatePower(number, exponent));
```

```
Number to calculate: 2
Exponent: 5
Recursive: 2x2x2x2x2x1 = 32
```

$\color{#0969da}{\textbf{Question 4:}}$ **Create a function calculatePowerIterative() for comparison. Test both functions using the same input and compare the results.**

$\color{#1a7f37}{\textbf{Answer:}}$ The iterative function uses a `for` loop that multiplies `result` by `x` as many times as the exponent.

```java
static int calculatePowerIterative(int x, int y) {
    int result = 1;
    for (int i = 1; i <= y; i++) {
        result = result * x;
    }
    return result;
}
```

I call it in the main function after the recursive one:

```java
System.out.println("Iterative: " + calculatePowerIterative(number, exponent));
```

```
Number to calculate: 3
Exponent: 4
Recursive: 3x3x3x3x1 = 81
Iterative: 81
```

Test with several inputs:

| Number | Exponent | calculatePower() | calculatePowerIterative() |
|---|---|---|---|
| 2 | 5 | 32 | 32 |
| 3 | 4 | 81 | 81 |
| 5 | 0 | 1 | 1 |
| 0 | 5 | 0 | 0 |

For all inputs, the two functions give the same result. The difference is only in the way they work: the recursive function calls itself (y + 1 calls), and the iterative function uses one loop.

---

### 2.3 Experiment 3: Investment Balance Calculation Using Recursion

In this experiment, I make a program to calculate the money of an investor after getting a profit for several years. The profit is 11% every year. So the balance after one year is `balance + 0.11 * balance = 1.11 * balance`.

#### 2.3.1 Program Code Java

```java
package recursion;
import java.util.Scanner;

public class Experiment3 {
    static double calculateProfit(double balance, int years) {
        if (years == 0) {
            return (balance);
        } else {
            return (1.11 * calculateProfit(balance, years - 1));
        }
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        double initialBalance;
        int years;

        System.out.print("Initial balance amount: ");
        initialBalance = sc.nextInt();
        System.out.print("Investment duration (years): ");
        years = sc.nextInt();

        System.out.print("Balance after " + years + " years: ");
        System.out.print(calculateProfit(initialBalance, years));
        sc.close();
    }
}
```

#### 2.3.2 Execution Result / Screenshot Output

```
Initial balance amount: 100000
Investment duration (years): 3
Balance after 3 years: 136763.10000000003
```

The balance after 3 years is about Rp136,763.1. The last digits (`...0003`) come from the way a `double` saves decimal numbers in binary. It is not an error in the logic of the program.

> [!NOTE]
> A `double` cannot save some decimal numbers exactly (for example 1.11). So a small difference can appear in the last digits. To show a clean money value, we can print with `System.out.printf("%.2f", value)`.

#### 2.3.3 Answers to Questions / Reflection Questions

$\color{#0969da}{\textbf{Question 1:}}$ **In Experiment3, point out the Base Case and the Recursion Call in the calculateProfit() function, and explain the purpose of each.**

$\color{#1a7f37}{\textbf{Answer:}}$

| Part | Code | Purpose |
|---|---|---|
| Base Case | `if (years == 0) { return (balance); }` | When the duration is 0 years, there is no profit yet, so the balance is the same as the initial balance. This stops the recursion. |
| Recursion Call | `return (1.11 * calculateProfit(balance, years - 1));` | The balance after `years` years is 1.11 times the balance after `years - 1` years. Every call makes the duration smaller by 1. |

$\color{#0969da}{\textbf{Question 2:}}$ **Write out the trace of the expansion phase and the substitution phase for the call calculateProfit(100000,3), then run the program to check the result.**

$\color{#1a7f37}{\textbf{Answer:}}$ Expansion phase:

```
calculateProfit(100000, 3) = 1.11 * calculateProfit(100000, 2)
calculateProfit(100000, 2) = 1.11 * calculateProfit(100000, 1)
calculateProfit(100000, 1) = 1.11 * calculateProfit(100000, 0)
calculateProfit(100000, 0) = 100000                         (Base Case)
```

Substitution phase:

```
calculateProfit(100000, 1) = 1.11 * 100000    = 111000
calculateProfit(100000, 2) = 1.11 * 111000    = 123210
calculateProfit(100000, 3) = 1.11 * 123210    = 136763.1
```

The result of my trace is 136763.1. I run the program to check:

```
Initial balance amount: 100000
Investment duration (years): 3
Balance after 3 years: 136763.10000000003
```

The program result is the same as my trace (136763.1), with a tiny difference at the end because of the `double` type.

$\color{#0969da}{\textbf{Question 3:}}$ **Predict the results of the calls calculateProfit(100000,0) and calculateProfit(100000,1), then verify them by running the program.**

$\color{#1a7f37}{\textbf{Answer:}}$ My prediction:

- `calculateProfit(100000,0)` = 100000.0, because `years == 0` is true, so the base case returns the balance.
- `calculateProfit(100000,1)` = 1.11 x 100000 = 111000.0.

Result from the program:

```
Initial balance amount: 100000
Investment duration (years): 0
Balance after 0 years: 100000.0
```

```
Initial balance amount: 100000
Investment duration (years): 1
Balance after 1 years: 111000.00000000001
```

The first prediction is exactly correct. The second one is correct too (111000), but Java shows `111000.00000000001` because of the `double` precision.

$\color{#0969da}{\textbf{Question 4:}}$ **Modify the calculateProfit() function so that the profit percentage becomes an additional parameter. Test the program with an initial balance of Rp100,000, profit percentages of 5% and 10%, and an investment duration of 3 years. Compare the results.**

$\color{#1a7f37}{\textbf{Answer:}}$ I add a parameter `percent`. The multiplier is now `1 + percent / 100`, so 5% becomes 1.05 and 10% becomes 1.10.

```java
static double calculateProfit(double balance, int years, double percent) {
    if (years == 0) {
        return (balance);
    } else {
        return ((1 + percent / 100) * calculateProfit(balance, years - 1, percent));
    }
}
```

In the main function, the program also asks for the profit percentage:

```java
System.out.print("Profit percentage (%): ");
percent = sc.nextDouble();
```

Test with an initial balance of Rp100,000 and a duration of 3 years:

```
Initial balance amount: 100000
Profit percentage (%): 5
Investment duration (years): 3
Balance after 3 years: 115762.5
```

```
Initial balance amount: 100000
Profit percentage (%): 10
Investment duration (years): 3
Balance after 3 years: 133100.00000000003
```

| Profit percentage | Balance after 3 years | Profit |
|---|---|---|
| 5% | Rp115,762.5 | Rp15,762.5 |
| 10% | about Rp133,100 | about Rp33,100 |

With 10%, the balance is about Rp17,337.5 more than with 5%. The profit of 10% is more than two times the profit of 5% (33,100 compared to 15,762.5), not just two times of the percentage difference. This is because the profit is added to the balance every year, so the next year's profit is calculated from a bigger balance (compound interest). As a check, I also run 11% and get 136763.10000000003, the same as Experiment 3.

---

## 3. ASSIGNMENT

### 3.1 Assignment 1: Sum of N Odd Numbers

My attendance number is 25, which is an **odd** number. So the program calculates the sum of the first N odd numbers (1 + 3 + 5 + 7 + ...). It uses a recursive function and an iterative function, then compares both results.

#### 3.1.1 Program Code Java

```java
package recursion;
import java.util.Scanner;

public class Assignment1 {
    // Recursive: sum of the first N odd numbers
    static int sumOddRecursive(int n) {
        if (n == 0) {
            return 0;
        } else {
            return (2 * n - 1) + sumOddRecursive(n - 1);
        }
    }

    // Recursive: write the series, for example 1 + 3 + 5
    static String seriesOddRecursive(int n) {
        if (n == 1) {
            return "1";
        } else {
            return seriesOddRecursive(n - 1) + " + " + (2 * n - 1);
        }
    }

    // Iterative: sum of the first N odd numbers
    static int sumOddIterative(int n) {
        int sum = 0;
        for (int i = 1; i <= n; i++) {
            sum += 2 * i - 1;
        }
        return sum;
    }

    // Iterative: write the series
    static String seriesOddIterative(int n) {
        String series = "";
        for (int i = 1; i <= n; i++) {
            if (i > 1) {
                series += " + ";
            }
            series += (2 * i - 1);
        }
        return series;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.print("Enter N: ");
        int n = sc.nextInt();

        if (n < 1) {
            System.out.println("N must be at least 1.");
        } else {
            int resultRecursive = sumOddRecursive(n);
            int resultIterative = sumOddIterative(n);

            System.out.println();
            System.out.println("Recursive:");
            System.out.println(seriesOddRecursive(n) + " = " + resultRecursive);
            System.out.println();
            System.out.println("Iterative:");
            System.out.println(seriesOddIterative(n) + " = " + resultIterative);
            System.out.println();

            if (resultRecursive == resultIterative) {
                System.out.println("Comparison: both results are the same.");
            } else {
                System.out.println("Comparison: the results are different!");
            }
        }
        sc.close();
    }
}
```

How the recursive function works:

- The k-th odd number is `2 * k - 1` (1, 3, 5, 7, ...).
- **Base Case:** when `n == 0`, the sum is 0.
- **Recursion Call:** the sum of the first `n` odd numbers is the n-th odd number (`2 * n - 1`) plus the sum of the first `n - 1` odd numbers.

For example, `sumOddRecursive(3)` = 5 + (3 + (1 + 0)) = 9.

> [!NOTE]
> For an even attendance number, only the formula changes: `2 * n` for the n-th even number (2, 4, 6, ...), and `seriesOddRecursive` starts from `"2"`. The structure is the same.

#### 3.1.2 Execution Result / Screenshot Output

```
Enter N: 5

Recursive:
1 + 3 + 5 + 7 + 9 = 25

Iterative:
1 + 3 + 5 + 7 + 9 = 25

Comparison: both results are the same.
```

The output is the same as the example in the jobsheet. Other tests:

```
Enter N: 10

Recursive:
1 + 3 + 5 + 7 + 9 + 11 + 13 + 15 + 17 + 19 = 100

Iterative:
1 + 3 + 5 + 7 + 9 + 11 + 13 + 15 + 17 + 19 = 100

Comparison: both results are the same.
```

```
Enter N: 0
N must be at least 1.
```

| N | Recursive | Iterative |
|---|---|---|
| 1 | 1 | 1 |
| 5 | 25 | 25 |
| 10 | 100 | 100 |

The result is always N x N (5 x 5 = 25 and 10 x 10 = 100). This is a known fact: the sum of the first N odd numbers is N squared. Both functions give the same result for every test.

---

### 3.2 Assignment 2: Tiered Discount

A store gives a 10% discount at each stage, and every discount is applied to the price after the previous discount. The program uses a recursive function to calculate the final price, and it shows the price after each discount stage.

#### 3.2.1 Program Code Java

```java
package recursion;
import java.util.Locale;
import java.util.Scanner;

public class Assignment2 {
    // Recursive: apply a 10% discount at each stage, and print the price of every stage
    static double applyDiscount(double price, int stage, int totalStages) {
        if (stage > totalStages) {
            return price;
        } else {
            double newPrice = price * 0.90;
            System.out.printf(Locale.US, "Price after discount stage %d: Rp%.2f%n", stage, newPrice);
            return applyDiscount(newPrice, stage + 1, totalStages);
        }
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.print("Enter the initial price: ");
        double price = sc.nextDouble();
        System.out.print("Enter the number of discount stages: ");
        int stages = sc.nextInt();

        if (price < 0 || stages < 0) {
            System.out.println("The price and the number of stages must not be negative.");
        } else {
            System.out.println();
            double finalPrice = applyDiscount(price, 1, stages);
            System.out.println();
            System.out.printf(Locale.US, "Final price: Rp%.2f%n", finalPrice);
        }
        sc.close();
    }
}
```

How the recursive function works:

- The parameter `stage` is the number of the current stage, and `totalStages` is the number of stages from the user.
- **Base Case:** when `stage > totalStages`, all stages are done, so the function returns the price.
- **Recursion Call:** the function calculates the price after the discount (`price * 0.90`), prints it, and calls itself for the next stage with the new price.

> [!TIP]
> `Locale.US` makes the decimal separator a dot (`90000.00`). Without it, a computer with Indonesian settings can print a comma (`90000,00`).

#### 3.2.2 Execution Result / Screenshot Output

```
Enter the initial price: 100000
Enter the number of discount stages: 3

Price after discount stage 1: Rp90000.00
Price after discount stage 2: Rp81000.00
Price after discount stage 3: Rp72900.00

Final price: Rp72900.00
```

The output is the same as the example in the jobsheet. Other tests:

```
Enter the initial price: 250000
Enter the number of discount stages: 5

Price after discount stage 1: Rp225000.00
Price after discount stage 2: Rp202500.00
Price after discount stage 3: Rp182250.00
Price after discount stage 4: Rp164025.00
Price after discount stage 5: Rp147622.50

Final price: Rp147622.50
```

```
Enter the initial price: -100
Enter the number of discount stages: 2
The price and the number of stages must not be negative.
```

Checking the calculation for 100000 with 3 stages: 100000 x 0.9 = 90000, then 90000 x 0.9 = 81000, then 81000 x 0.9 = 72900. The final price is the same as 100000 x 0.9^3 = 72900.

---

## 4. CONCLUSION

From this practicum, I learn that a recursive function solves a problem by calling itself with a smaller problem. Every recursive function needs two parts. The first is the base case, which is the stopping point with a direct answer. The second is the recursion call, which makes the problem smaller and moves toward the base case.

A recursive call has two phases. In the expansion phase, the calls go down until the base case. In the substitution phase, the results return back and are combined. In Experiment 1, I saw that a recursion call that does not move toward the base case (`n + 1`) makes a `StackOverflowError`, because the call stack becomes full.

Recursive and iterative functions give the same results, as in the factorial, power, and odd number sum programs. The recursive version is shorter and follows the math definition, but it uses more memory because of the stack. The iterative version uses a loop and a fixed amount of memory.
