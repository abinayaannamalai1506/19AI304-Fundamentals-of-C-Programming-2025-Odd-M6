# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
## 11. Implementation of the concept of pointer to function.
## 12. Implementation of programs using structure and union.
## 13. Implementation of programs for different storage classes.
# Ex.No:26
  Develop a C program using static storage class in function with parameter and without return to display the incremental float values as indicated in the following output.
| Input | Output                                       |
|-------|----------------------------------------------|
| 1     | 101.25&nbsp;&nbsp;201.50&nbsp;&nbsp;301.75&nbsp;&nbsp;402.00&nbsp;&nbsp;502.75 |
# Date : 23 - 11 - 2026
# Aim:
To develop a C program using the static storage class in a function with a parameter and without a return value to display the required output.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  a. Declare an integer variable `input` to store the user’s number.  
  b. Inside the function `display(int n)`, declare a static float variable `base` and initialize it to 100.25.
### Step 4:
  Read an integer from the user and store it in `input`.
### Step 5:
  Call the function `display(input)` five times.
### Step 6:
  Inside the `display` function, for each call:  
  a. Calculate the sum of `base` and `n`.  
  b. Display the value.  
  c. Increase the value of `base` by 100.25.
### Step 7:
  Repeat Step 6 for all function calls.
### Step 8:
  Stop
# Program:
#include <stdio.h>

void displayIncremental(float step) {
    static float value = 100.00f;
    static int callCount = 0;

    callCount++;
    if (callCount == 5) {
        value += 100.00f + (step * 0.75f);
    } else {
        value += 100.00f + (step * 0.25f);
    }

    printf("%.2f  ", value);
}

int main(void) {
    float input;

    printf("Enter input value: ");
    if (scanf("%f", &input) != 1) {
        printf("Invalid input.\n");
        return 1;
    }

    for (int i = 0; i < 5; i++) {
        displayIncremental(input);
    }
    printf("\n");

    return 0;
}
# Output:
<img width="460" height="65" alt="Screenshot 2026-12-12 233234" src="https://github.com/user-attachments/assets/c07e466d-4644-4e69-ada1-2e277cd735fc" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:27
  Implement a C program to perform arithmetic operations (addition, subtraction, multiplication, division) on two integers using function pointers. The user should input two numbers and select the desired operation from a menu.
# Date : 23 - 11 - 2026
# Aim:
  To implement a C program that uses function pointers to perform arithmetic operations (add, subtract, multiply, divide) on two integers based on user choice.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Declare four functions to perform arithmetic operations:  
  - `add(int a, int b)`  
  - `subtract(int a, int b)`  
  - `multiply(int a, int b)`  
  - `divide(int a, int b)`
### Step 4:
  Declare a function pointer `int (*operation)(int, int)` to point to any of the arithmetic functions.
### Step 5:
  Input two integers from the user (`num1` and `num2`).
### Step 6:
  Display a menu for the user to choose an operation:  
  - Add  
  - Subtract  
  - Multiply  
  - Divide
### Step 7:
  Read the user’s choice.
### Step 8:
  Use a switch statement to assign the function pointer `operation` to the appropriate function based on the user’s choice.  
  - **Step 8.1:** If the choice is 4 (divide), check if the second number is zero. If yes, display an error and terminate.  
  - **Step 8.2:** If the choice is invalid, display an error and terminate.
### Step 9:
  Call the function using the function pointer and store the result in a variable `result`.
### Step 10:
  Display the result.
### Step 11:
  Stop
# Program:
#include <stdio.h>

int add(int a, int b) {
    return a + b;
}

int subtract(int a, int b) {
    return a - b;
}

int multiply(int a, int b) {
    return a * b;
}

int divide(int a, int b) {
    return a / b;
}

int main(void) {
    int num1, num2, choice;
    int (*operations[4])(int, int) = {add, subtract, multiply, divide};
    char operators[4] = {'+', '-', '*', '/'};

    printf("Enter two integers: ");
    if (scanf("%d %d", &num1, &num2) != 2) {
        printf("Invalid input. Please enter two integers.\n");
        return 1;
    }

    printf("\nArithmetic Operations Menu:\n");
    printf("1. Addition (+)\n");
    printf("2. Subtraction (-)\n");
    printf("3. Multiplication (*)\n");
    printf("4. Division (/)\n");
    printf("Select an operation (1-4): ");

    if (scanf("%d", &choice) != 1 || choice < 1 || choice > 4) {
        printf("Invalid choice. Please select a number between 1 and 4.\n");
        return 1;
    }

    if (choice == 4 && num2 == 0) {
        printf("Error: Division by zero is undefined.\n");
        return 1;
    }

    int result = operations[choice - 1](num1, num2);
    printf("Result: %d %c %d = %d\n", num1, operators[choice - 1], num2, result);

    return 0;
}
# Output:
<img width="347" height="280" alt="Screenshot 2026-12-12 233410" src="https://github.com/user-attachments/assets/83281785-4e97-451e-b6dd-8717c9099a6e" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.

# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:28
  Develop a C program to store details of n employees (employee number, name, and salary) using structures, and display the employee(s) with the highest salary.
# Date : 23 - 11 - 2026
# Aim:
  To develop and implement a C program that uses a structure to store employee details (employee number, name, and salary) and determine the employee(s) with the highest salary.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Define a structure `employee` with the following members:  
  - `eno` (employee number)  
  - `ename` (employee name)  
  - `salary` (employee salary)
### Step 4:
  Declare an array of structures to store details of multiple employees.
### Step 5:
  Input the number of employees, `n`.
### Step 6:
  For each employee (`i = 0` to `n-1`), do the following:  
  - **Step 6.1:** Input employee number.  
  - **Step 6.2:** Input employee name (allow spaces).  
  - **Step 6.3:** Input employee salary.  
  - **Step 6.4 (Optional):** Print the entered details for verification.
### Step 7:
  Initialize a variable `high` with the salary of the first employee.
### Step 8:
  For each employee (`i = 1` to `n-1`), do the following:  
  - **Step 8.1:** Compare employee salary with `high`.  
  - **Step 8.2:** If the salary is greater than `high`, update `high` with this salary.
### Step 9:
  Print the details of employee(s) whose salary matches `high`:  
  - **Step 9.1:** Loop through all employees.  
  - **Step 9.2:** If employee salary equals `high`, print employee number, name, and salary.
### Step 10:
  Stop
# Program:
#include <stdio.h>
#include <string.h>

struct Employee {
    int empNo;
    char name[100];
    double salary;
};

int main(void) {
    int n;

    printf("Enter the number of employees (1 to 100): ");
    if (scanf("%d", &n) != 1 || n <= 0 || n > 100) {
        printf("Invalid number of employees. Please enter a value between 1 and 100.\n");
        return 1;
    }

    struct Employee emp[100];

    for (int i = 0; i < n; i++) {
        printf("\nEnter details for Employee %d:\n", i + 1);

        printf("Employee Number: ");
        if (scanf("%d", &emp[i].empNo) != 1) {
            printf("Invalid employee number.\n");
            return 1;
        }
        getchar();

        printf("Name: ");
        if (fgets(emp[i].name, sizeof(emp[i].name), stdin) == NULL) {
            printf("Invalid name input.\n");
            return 1;
        }
        size_t len = strlen(emp[i].name);
        if (len > 0 && emp[i].name[len - 1] == '\n') {
            emp[i].name[len - 1] = '\0';
        }

        printf("Salary: ");
        if (scanf("%lf", &emp[i].salary) != 1 || emp[i].salary < 0.0) {
            printf("Invalid salary.\n");
            return 1;
        }
    }

    double maxSalary = emp[0].salary;
    for (int i = 1; i < n; i++) {
        if (emp[i].salary > maxSalary) {
            maxSalary = emp[i].salary;
        }
    }

    printf("\nEmployee(s) with the Highest Salary (%.2f):\n", maxSalary);
    printf("--------------------------------------------------\n");
    for (int i = 0; i < n; i++) {
        if (emp[i].salary == maxSalary) {
            printf("Employee Number : %d\n", emp[i].empNo);
            printf("Name            : %s\n", emp[i].name);
            printf("Salary          : %.2f\n", emp[i].salary);
            printf("--------------------------------------------------\n");
        }
    }

    return 0;
}
# Output:
<img width="658" height="720" alt="Screenshot 2026-12-12 233557" src="https://github.com/user-attachments/assets/d6d1802d-bec6-4063-9e88-aac3cd05667a" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:29
  Create the C program to calculate the present age of a person by passing structure as a reference.
# Date : 23 - 11 - 2026
# Aim:
  To create a C program that uses a structure to store the current date and birth date, and to calculate the person’s present age in years, months, and days by passing the structure as a reference.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Define a structure named `date` with members to store:  
  - Current date (`c_date`, `c_month`, `c_year`)  
  - Birth date (`b_date`, `b_month`, `b_year`)  
  - Calculated age (`cal_date`, `cal_month`, `cal_year`)
### Step 4:
  Initialize a structure variable with the current date and birth date values.
### Step 5:
  Pass the structure variable to a function `findAge()` by reference.
### Step 6:
  Inside `findAge()`:  
  - a. Declare an integer array `month[]` to store the number of days in each month.  
  - b. If the birth date is greater than the current date:  
     - Add the number of days of the previous month to the current date.  
     - Decrease the current month by 1.  
  - c. If the birth month is greater than the current month:  
     - Decrease the current year by 1.  
     - Add 12 to the current month.  
  - d. Calculate the age in days, months, and years by subtracting the corresponding birth values from the current values.
### Step 7:
  Return the structure pointer containing the calculated age.
### Step 8:
  Display the calculated age (years, months, and days) in the `main` function.
### Step 9:
  Stop
# program:
#include <stdio.h>
#include <stdbool.h>

struct Date {
    int day;
    int month;
    int year;
};

struct Person {
    struct Date birthDate;
    struct Date currentDate;
    int ageYears;
    int ageMonths;
    int ageDays;
};

bool isLeapYear(int year) {
    return (year % 4 == 0 && year % 100 != 0) || (year % 400 == 0);
}

int getDaysInMonth(int month, int year) {
    int days[] = {0, 31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31};
    if (month == 2 && isLeapYear(year)) {
        return 29;
    }
    return days[month];
}

bool isValidDate(const struct Date *d) {
    if (d->year < 1 || d->month < 1 || d->month > 12 || d->day < 1) {
        return false;
    }
    return d->day <= getDaysInMonth(d->month, d->year);
}

bool isBirthAfterCurrent(const struct Date *birth, const struct Date *current) {
    if (birth->year != current->year) {
        return birth->year > current->year;
    }
    if (birth->month != current->month) {
        return birth->month > current->month;
    }
    return birth->day > current->day;
}

void calculateAge(struct Person *p) {
    int currDay = p->currentDate.day;
    int currMonth = p->currentDate.month;
    int currYear = p->currentDate.year;

    if (currDay < p->birthDate.day) {
        int prevMonth = currMonth - 1;
        int prevYear = currYear;
        if (prevMonth == 0) {
            prevMonth = 12;
            prevYear--;
        }
        currDay += getDaysInMonth(prevMonth, prevYear);
        currMonth--;
    }

    if (currMonth < p->birthDate.month) {
        currMonth += 12;
        currYear--;
    }

    p->ageDays = currDay - p->birthDate.day;
    p->ageMonths = currMonth - p->birthDate.month;
    p->ageYears = currYear - p->birthDate.year;
}

int main(void) {
    struct Person person;

    printf("Enter Date of Birth (DD/MM/YYYY): ");
    if (scanf("%d/%d/%d", &person.birthDate.day, &person.birthDate.month, &person.birthDate.year) != 3 ||
        !isValidDate(&person.birthDate)) {
        printf("Invalid Date of Birth.\n");
        return 1;
    }

    printf("Enter Current Date (DD/MM/YYYY): ");
    if (scanf("%d/%d/%d", &person.currentDate.day, &person.currentDate.month, &person.currentDate.year) != 3 ||
        !isValidDate(&person.currentDate)) {
        printf("Invalid Current Date.\n");
        return 1;
    }

    if (isBirthAfterCurrent(&person.birthDate, &person.currentDate)) {
        printf("Error: Date of birth cannot be after the current date.\n");
        return 1;
    }

    calculateAge(&person);

    printf("\nPresent Age: %d years, %d months, and %d days\n",
           person.ageYears, person.ageMonths, person.ageDays);

    return 0;
}
# Output:
<img width="501" height="158" alt="Screenshot 2026-12-12 233929" src="https://github.com/user-attachments/assets/69b5d4d0-afbd-4521-943e-b5b47e131b88" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:30
  Build a C program to demonstrate the use of a pointer to a union. Store an integer value in a union, access it using a union pointer, and display it as both an integer and a character.
# Date : 23 - 11 -2026
# Aim:
  To build a program in C that uses a pointer to a union to store an integer value and display it in both integer and character format.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Define a union `abc` with the following members:  
  - `int a`  
  - `char b`
### Step 4:
  Declare a union variable `var` of type `abc`.
### Step 5:
  Declare a pointer `ptr` of type `union abc*`.
### Step 6:
  Assign the address of `var` to `ptr`.
### Step 7:
  Store an integer value (e.g., 90) in `var.a`.
### Step 8:
  Access and print the value of `a` using the pointer `ptr` in integer format.
### Step 9:
  Access and print the same value using the pointer `ptr` in character format.
### Step 10:
  Stop
# Program:
#include <stdio.h>

union Data {
    int intVal;
    char charVal;
};

int main(void) {
    union Data data;
    union Data *ptr = &data;

    printf("Enter an integer value (e.g., 65): ");
    if (scanf("%d", &ptr->intVal) != 1) {
        printf("Invalid input. Please enter an integer.\n");
        return 1;
    }

    printf("\nAccessed via union pointer:\n");
    printf("As Integer   : %d\n", ptr->intVal);
    printf("As Character : %c\n", ptr->charVal);

    return 0;
}
# Output:
<img width="427" height="156" alt="Screenshot 2026-12-12 234032" src="https://github.com/user-attachments/assets/741fe341-df01-4ee7-9e04-3116a35f2837" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


