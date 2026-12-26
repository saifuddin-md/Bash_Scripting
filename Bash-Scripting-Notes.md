
# Bash Scripting – Complete Notes

> Complete Bash Scripting Study Material from Beginner to Advanced Level, including definitions, syntax, examples, outputs, practical programs, and viva questions.

## 📚 Table of Contents

1. [Introduction to Bash](#1-introduction-to-bash)
2. [Basic Linux Commands](#2-basic-linux-commands)
3. [Variables in Bash](#3-variables-in-bash)
4. [Special Variables](#4-special-variables-in-bash)
5. [Operators](#5-operators-in-bash)
6. [Conditional Statements](#6-conditional-statements)
7. [Looping Statements](#7-looping-statements)
8. [Functions](#8-functions-in-bash)
9. [Arrays](#9-arrays-in-bash)
10. [String Handling](#10-string-handling)
11. [File Handling](#11-file-handling)
12. [Input and Output Redirection](#12-input-and-output-redirection)
13. [Text Processing Commands](#13-linux-text-processing-commands)
14. [Process Management](#14-process-management)
15. [Debugging and Error Handling](#15-debugging-and-error-handling)
16. [Advanced Bash Concepts](#16-advanced-bash-concepts)
17. [Important Practical Programs](#17-important-bash-practical-programs)
18. [Viva Questions and Answers](#18-important-viva-questions)
19. [Important Differences](#19-important-differences)
20. [Practice Questions](#20-practice-questions)

---

# 1. Introduction to Bash

## 1.1 What is Bash?

Bash stands for **Bourne Again Shell**. It is a command-line interpreter used in Linux and Unix operating systems.

### Uses of Bash
- Execute Linux commands.
- Automate repetitive tasks.
- Manage files and directories.
- Perform calculations.
- Control processes.
- Write automation scripts.

## 1.2 What is Shell?

A shell is an interface between the user and the operating system.

It accepts commands from users, interprets them, and requests the operating system to execute them.

## 1.3 What is Shell Scripting?

Shell scripting is the process of writing multiple shell commands in a file to execute them automatically.

### Example

Create a file named `hello.sh`.

```bash
#!/bin/bash

echo "Welcome to Bash Scripting"
echo "Learning Linux is easy"
```

### Output

```text
Welcome to Bash Scripting
Learning Linux is easy
```

## 1.4 Structure of a Bash Script

| Component | Description |
|---|---|
| Shebang | Specifies the interpreter |
| Comments | Explain the code |
| Commands | Instructions to execute |
| Variables | Store data |
| Output | Displays results |

### Example

```bash
#!/bin/bash

# My first Bash program

name="Rahul"

echo "Hello $name"
```

### Output

```text
Hello Rahul
```

## 1.5 What is Shebang?

Shebang is the first line of a shell script.

```bash
#!/bin/bash
```

It tells the operating system to execute the script using the Bash interpreter.

## 1.6 How to Execute a Bash Script?

**Step 1: Create a script**

```bash
nano hello.sh
```

**Step 2: Write the program**

```bash
#!/bin/bash
echo "Hello Students"
```

**Step 3: Give execute permission**

```bash
chmod +x hello.sh
```

**Step 4: Execute the script**

```bash
./hello.sh
```

### Output

```text
Hello Students
```

Another method:

```bash
bash hello.sh
```

This method does not require execute permission.

---

# 2. Basic Linux Commands

Linux commands are instructions used to interact with the operating system.

## 2.1 Directory Commands

| Command | Description |
|---|---|
| `pwd` | Displays current directory |
| `ls` | Lists files and folders |
| `ls -l` | Displays detailed file information |
| `ls -a` | Displays hidden files |
| `cd` | Changes directory |
| `mkdir` | Creates directory |
| `rmdir` | Removes empty directory |

### Example 1: pwd

```bash
pwd
```

Output:

```text
/home/student
```

### Example 2: mkdir

```bash
mkdir college
ls
```

Output (example):

```text
college
Documents
Downloads
```

### Example 3: cd

```bash
cd college
pwd
```

Output:

```text
/home/student/college
```

## 2.2 File Management Commands

| Command | Description |
|---|---|
| `touch` | Creates an empty file |
| `cat` | Displays file content |
| `cp` | Copies a file |
| `mv` | Moves or renames a file |
| `rm` | Deletes a file |
| `head` | Displays first lines |
| `tail` | Displays last lines |
| `wc` | Counts lines, words and characters |

### Example: Creating a file

```bash
touch student.txt
ls
```

Output:

```text
student.txt
```

### Example: Writing into a file

```bash
echo "Bash Scripting Notes" > student.txt
cat student.txt
```

Output:

```text
Bash Scripting Notes
```

### Example: Copying a file

```bash
cp student.txt backup.txt
ls
```

Output:

```text
backup.txt
student.txt
```

## 2.3 Permission Commands

Linux provides three basic permissions:

- `r` – Read permission
- `w` – Write permission
- `x` – Execute permission

Example:

```bash
chmod 755 hello.sh
```

Meaning:

| User | Permission |
|---|---|
| Owner | Read, Write, Execute |
| Group | Read, Execute |
| Others | Read, Execute |

Check permission:

```bash
ls -l hello.sh
```

Possible output:

```text
-rwxr-xr-x 1 student student 50 hello.sh
```

---

# 3. Variables in Bash

## 3.1 Definition

A variable is a named storage location used to store data temporarily during program execution.

In Bash, variables do not require explicit data type declarations.

### Syntax

```bash
variable_name=value
```

### Example

```bash
#!/bin/bash

name="Amit"
age=21

echo "Name: $name"
echo "Age: $age"
```

### Output

```text
Name: Amit
Age: 21
```

**Important:** Never put spaces around the assignment operator.

Correct:

```bash
name="Amit"
```

Incorrect:

```bash
name = "Amit"
```

## 3.2 Types of Variables

### 1. User-defined Variables

Variables created by the programmer.

```bash
college="ABC College"
echo "$college"
```

Output:

```text
ABC College
```

### 2. Environment Variables

Variables available to processes and the environment.

```bash
echo "$HOME"
echo "$USER"
echo "$PATH"
```

Example output:

```text
/home/student
student
/usr/local/bin:/usr/bin:/bin
```

### 3. Read-only Variables

A variable that cannot be modified after declaration.

```bash
readonly pi=3.14

echo "$pi"
```

Output:

```text
3.14
```

Trying to modify it:

```bash
pi=4
```

Output:

```text
bash: pi: readonly variable
```

### 4. Local Variables

Variables declared using `local` inside a function.

```bash
show() {
    local x=100
    echo "$x"
}

show
```

Output:

```text
100
```

## 3.3 Taking Input from User

The `read` command accepts input from the keyboard.

### Syntax

```bash
read variable_name
```

### Example

```bash
#!/bin/bash

echo "Enter your name:"
read name

echo "Welcome $name"
```

Input:

```text
Enter your name:
Rahul
```

Output:

```text
Welcome Rahul
```

Using `-p` to display a prompt:

```bash
read -p "Enter your age: " age

echo "Your age is $age"
```

Input:

```text
Enter your age: 20
```

Output:

```text
Your age is 20
```

## 3.4 Command Substitution

Command substitution stores the output of a command in a variable.

### Syntax

```bash
variable=$(command)
```

### Example

```bash
today=$(date)
echo "Current date: $today"
```

Output depends on the current system date and time.

## 3.5 Arithmetic Operations

Bash uses `$(( ))` for integer arithmetic.

### Example

```bash
a=20
b=10

echo "Addition = $((a+b))"
echo "Subtraction = $((a-b))"
echo "Multiplication = $((a*b))"
echo "Division = $((a/b))"
echo "Modulus = $((a%b))"
```

### Output

```text
Addition = 30
Subtraction = 10
Multiplication = 200
Division = 2
Modulus = 0
```

Note: Bash arithmetic uses integer division by default.

---

# 4. Special Variables in Bash

Special variables are predefined variables that provide information about the script, its arguments and execution status.

| Variable | Meaning |
|---|---|
| `$0` | Name of the script |
| `$1` | First command-line argument |
| `$2` | Second command-line argument |
| `$#` | Total number of arguments |
| `$@` | All arguments separately |
| `$*` | All arguments as one string when quoted |
| `$?` | Previous command exit status |
| `$$` | Process ID of current shell |
| `$!` | Process ID of last background process |

## Example 1: Command-line Arguments

Program: `test.sh`

```bash
#!/bin/bash

echo "Script name: $0"
echo "First argument: $1"
echo "Second argument: $2"
echo "Total arguments: $#"
```

Execute:

```bash
bash test.sh Rahul 20
```

Output:

```text
Script name: test.sh
First argument: Rahul
Second argument: 20
Total arguments: 2
```

## Example 2: Using $@

```bash
#!/bin/bash

echo "All arguments: $@"
```

Execute:

```bash
bash test.sh Apple Mango Banana
```

Output:

```text
All arguments: Apple Mango Banana
```

## Example 3: Using $?

```bash
#!/bin/bash

ls
echo $?
```

Output (if `ls` executes successfully):

```text
0
```

**Important:** Exit status `0` indicates success, while non-zero generally indicates failure.

---

# 5. Operators in Bash

Operators are symbols used to perform mathematical calculations, comparisons and logical operations.

## 5.1 Arithmetic Operators

| Operator | Meaning | Example |
|---|---|---|
| `+` | Addition | 10 + 5 = 15 |
| `-` | Subtraction | 10 - 5 = 5 |
| `*` | Multiplication | 10 * 5 = 50 |
| `/` | Division | 10 / 5 = 2 |
| `%` | Modulus | 10 % 3 = 1 |
| `**` | Exponentiation | 2 ** 3 = 8 |

### Program

```bash
#!/bin/bash

a=10
b=3

echo "Addition: $((a+b))"
echo "Subtraction: $((a-b))"
echo "Multiplication: $((a*b))"
echo "Division: $((a/b))"
echo "Modulus: $((a%b))"
echo "Power: $((a**b))"
```

Output:

```text
Addition: 13
Subtraction: 7
Multiplication: 30
Division: 3
Modulus: 1
Power: 1000
```

## 5.2 Relational Operators

| Operator | Meaning |
|---|---|
| `-eq` | Equal to |
| `-ne` | Not equal to |
| `-gt` | Greater than |
| `-lt` | Less than |
| `-ge` | Greater than or equal |
| `-le` | Less than or equal |

### Program

```bash
#!/bin/bash

a=20
b=10

if [ "$a" -gt "$b" ]
then
    echo "A is greater than B"
else
    echo "B is greater than A"
fi
```

Output:

```text
A is greater than B
```

## 5.3 Logical Operators

| Operator | Meaning |
|---|---|
| `&&` | Logical AND |
| `||` | Logical OR |
| `!` | Logical NOT |

### Program

```bash
#!/bin/bash

age=22

if [[ $age -ge 18 && $age -le 60 ]]
then
    echo "Eligible"
else
    echo "Not Eligible"
fi
```

Output:

```text
Eligible
```

Explanation:

- AND: Both conditions must be true.
- OR: At least one condition must be true.
- NOT: Reverses the condition.

## 5.4 String Comparison Operators

| Operator | Meaning |
|---|---|
| `=` | Strings are equal |
| `!=` | Strings are not equal |
| `-z` | String is empty |
| `-n` | String is not empty |

### Program

```bash
#!/bin/bash

name="Rahul"

if [ "$name" = "Rahul" ]
then
    echo "Name matched"
else
    echo "Name not matched"
fi
```

Output:

```text
Name matched
```

Another example:

```bash
str=""

if [ -z "$str" ]
then
    echo "String is empty"
fi
```

Output:

```text
String is empty
```

## 5.5 File Test Operators

| Operator | Meaning |
|---|---|
| `-e` | File or directory exists |
| `-f` | Regular file exists |
| `-d` | Directory exists |
| `-r` | File is readable |
| `-w` | File is writable |
| `-x` | File is executable |
| `-s` | File exists and is not empty |

### Program

```bash
#!/bin/bash

if [ -f "student.txt" ]
then
    echo "File exists"
else
    echo "File does not exist"
fi
```

Output if the file exists:

```text
File exists
```

---

# 6. Conditional Statements

Conditional statements execute different instructions depending on a condition.

## 6.1 if Statement

The `if` statement executes a block when the condition is true.

### Syntax

```bash
if [ condition ]
then
    statements
fi
```

### Example

```bash
#!/bin/bash

age=20

if [ "$age" -ge 18 ]
then
    echo "You are eligible to vote"
fi
```

Output:

```text
You are eligible to vote
```

## 6.2 if-else Statement

The `if-else` statement executes one block if the condition is true and another if it is false.

### Syntax

```bash
if [ condition ]
then
    statements
else
    statements
fi
```

### Example: Check Even or Odd

```bash
#!/bin/bash

read -p "Enter a number: " n

if (( n % 2 == 0 ))
then
    echo "Even number"
else
    echo "Odd number"
fi
```

Input:

```text
Enter a number: 15
```

Output:

```text
Odd number
```

## 6.3 if-elif-else Statement

It is used to check multiple conditions.

### Syntax

```bash
if [ condition1 ]
then
    statements
elif [ condition2 ]
then
    statements
else
    statements
fi
```

### Example: Positive, Negative or Zero

```bash
#!/bin/bash

read -p "Enter a number: " n

if [ "$n" -gt 0 ]
then
    echo "Positive number"

elif [ "$n" -lt 0 ]
then
    echo "Negative number"

else
    echo "Zero"
fi
```

Input:

```text
Enter a number: -8
```

Output:

```text
Negative number
```

## 6.4 Nested if Statement

An `if` statement inside another `if` statement is called nested if.

### Example

```bash
#!/bin/bash

read -p "Enter age: " age

if [ "$age" -ge 18 ]
then
    read -p "Are you a citizen? (yes/no): " citizen

    if [ "$citizen" = "yes" ]
    then
        echo "Eligible to vote"
    else
        echo "Not eligible"
    fi
else
    echo "Age requirement not satisfied"
fi
```

Input:

```text
Enter age: 20
Are you a citizen? (yes/no): yes
```

Output:

```text
Eligible to vote
```

## 6.5 case Statement

The `case` statement is used when there are multiple possible choices.

### Syntax

```bash
case variable in
    pattern1)
        statements
        ;;
    pattern2)
        statements
        ;;
    *)
        default statements
        ;;
esac
```

### Example: Day Selection

```bash
#!/bin/bash

read -p "Enter day number (1-3): " day

case $day in
    1)
        echo "Monday"
        ;;
    2)
        echo "Tuesday"
        ;;
    3)
        echo "Wednesday"
        ;;
    *)
        echo "Invalid choice"
        ;;
esac
```

Input:

```text
Enter day number (1-3): 2
```

Output:

```text
Tuesday
```

## Difference Between if-else and case

| if-else | case |
|---|---|
| Checks conditions | Matches patterns |
| Suitable for complex comparisons | Suitable for multiple choices |
| Uses if, elif, else | Uses case, esac |

---

# 7. Looping Statements

A loop executes a block of statements repeatedly until a specified condition is satisfied.

There are three main loops in Bash.

## 7.1 for Loop

The `for` loop executes statements for each value in a list or sequence.

### Syntax

```bash
for variable in list
do
    statements
done
```

### Example 1: Print Numbers from 1 to 5

```bash
#!/bin/bash

for i in 1 2 3 4 5
do
    echo "$i"
done
```

Output:

```text
1
2
3
4
5
```

### Example 2: Using Range

```bash
#!/bin/bash

for i in {1..5}
do
    echo "Number: $i"
done
```

Output:

```text
Number: 1
Number: 2
Number: 3
Number: 4
Number: 5
```

### Example 3: Multiplication Table

```bash
#!/bin/bash

read -p "Enter number: " n

for i in {1..10}
do
    echo "$n x $i = $((n*i))"
done
```

Input:

```text
Enter number: 5
```

Output:

```text
5 x 1 = 5
5 x 2 = 10
5 x 3 = 15
5 x 4 = 20
5 x 5 = 25
5 x 6 = 30
5 x 7 = 35
5 x 8 = 40
5 x 9 = 45
5 x 10 = 50
```

## 7.2 while Loop

The `while` loop executes statements as long as the condition is true.

### Syntax

```bash
while [ condition ]
do
    statements
done
```

### Example

```bash
#!/bin/bash

i=1

while [ "$i" -le 5 ]
do
    echo "$i"
    i=$((i+1))
done
```

Output:

```text
1
2
3
4
5
```

## 7.3 until Loop

The `until` loop executes statements until the condition becomes true.

### Syntax

```bash
until [ condition ]
do
    statements
done
```

### Example

```bash
#!/bin/bash

i=1

until [ "$i" -gt 5 ]
do
    echo "$i"
    i=$((i+1))
done
```

Output:

```text
1
2
3
4
5
```

## 7.4 Nested Loop

A loop inside another loop is called a nested loop.

### Example

```bash
#!/bin/bash

for i in 1 2 3
do
    for j in 1 2
    do
        echo "$i $j"
    done
done
```

Output:

```text
1 1
1 2
2 1
2 2
3 1
3 2
```

## 7.5 break Statement

The `break` statement terminates the loop immediately.

### Example

```bash
#!/bin/bash

for i in {1..10}
do
    if [ "$i" -eq 5 ]
    then
        break
    fi

    echo "$i"
done
```

Output:

```text
1
2
3
4
```

## 7.6 continue Statement

The `continue` statement skips the current iteration and moves to the next iteration.

### Example

```bash
#!/bin/bash

for i in {1..5}
do
    if [ "$i" -eq 3 ]
    then
        continue
    fi

    echo "$i"
done
```

Output:

```text
1
2
4
5
```

## Difference Between break and continue

| break | continue |
|---|---|
| Terminates the loop | Skips current iteration |
| Control moves outside the loop | Control moves to next iteration |
| Used to stop looping | Used to skip selected values |

---

# 8. Functions in Bash

## 8.1 Definition

A function is a reusable block of code that performs a specific task.

Functions reduce code repetition and make programs easier to understand.

### Syntax

```bash
function_name() {
    statements
}
```

## 8.2 Simple Function

### Example

```bash
#!/bin/bash

greet() {
    echo "Welcome to Bash"
}

greet
```

Output:

```text
Welcome to Bash
```

## 8.3 Function with Arguments

Arguments allow values to be passed to a function.

### Example

```bash
#!/bin/bash

add() {
    sum=$(($1+$2))
    echo "Sum = $sum"
}

add 10 20
```

Output:

```text
Sum = 30
```

Here:

- `$1` represents the first function argument.
- `$2` represents the second function argument.

## 8.4 Function with Return Value

In Bash, `return` sets the function's exit status (0–255), not a general-purpose numeric result.

To return calculated data, use command substitution.

### Example

```bash
#!/bin/bash

add() {
    echo $(($1+$2))
}

result=$(add 10 20)

echo "Result = $result"
```

Output:

```text
Result = 30
```

## 8.5 Local Variables in Functions

The `local` keyword restricts a variable to the function.

### Example

```bash
#!/bin/bash

show() {
    local x=100
    echo "Inside function: $x"
}

show
```

Output:

```text
Inside function: 100
```

## 8.6 Recursive Function

A recursive function is a function that calls itself.

### Example: Factorial Using Recursion

```bash
#!/bin/bash

fact() {
    if [ "$1" -le 1 ]
    then
        echo 1
    else
        prev=$(fact "$(( $1 - 1 ))")
        echo $(( $1 * prev ))
    fi
}

result=$(fact 5)

echo "Factorial = $result"
```

Output:

```text
Factorial = 120
```

---

# 9. Arrays in Bash

## 9.1 Definition

An array is a collection of multiple values stored under a single variable name.

Bash supports indexed arrays and associative arrays.

## 9.2 Indexed Array

An indexed array stores values using numeric indexes starting from zero.

### Syntax

```bash
array_name=(value1 value2 value3)
```

### Example

```bash
#!/bin/bash

fruits=("Apple" "Mango" "Banana")

echo "${fruits[0]}"
echo "${fruits[1]}"
echo "${fruits[2]}"
```

Output:

```text
Apple
Mango
Banana
```

## 9.3 Display All Array Elements

```bash
#!/bin/bash

numbers=(10 20 30 40 50)

echo "${numbers[@]}"
```

Output:

```text
10 20 30 40 50
```

## 9.4 Array Length

The `${#array[@]}` expression gives the number of elements.

```bash
#!/bin/bash

numbers=(10 20 30 40 50)

echo "Length = ${#numbers[@]}"
```

Output:

```text
Length = 5
```

## 9.5 Accessing Array Elements Using Loop

```bash
#!/bin/bash

fruits=("Apple" "Mango" "Banana")

for fruit in "${fruits[@]}"
do
    echo "$fruit"
done
```

Output:

```text
Apple
Mango
Banana
```

## 9.6 Adding Elements to an Array

```bash
#!/bin/bash

fruits=("Apple" "Mango")

fruits+=("Banana")

echo "${fruits[@]}"
```

Output:

```text
Apple Mango Banana
```

## 9.7 Associative Array

An associative array stores values using named keys instead of numeric indexes.

### Example

```bash
#!/bin/bash

declare -A student

student[name]="Rahul"
student[age]=20
student[course]="BCA"

echo "${student[name]}"
echo "${student[age]}"
echo "${student[course]}"
```

Output:

```text
Rahul
20
BCA
```

---

# 10. String Handling

## 10.1 Definition

A string is a sequence of characters enclosed in single or double quotation marks.

```bash
name="Rahul"
echo "$name"
```

Output:

```text
Rahul
```

## 10.2 String Length

The `${#variable}` expression calculates the length of a string.

```bash
#!/bin/bash

str="Hello World"

echo "Length = ${#str}"
```

Output:

```text
Length = 11
```

## 10.3 Extracting a Substring

Syntax:

```bash
${variable:position:length}
```

Example:

```bash
#!/bin/bash

str="Programming"

echo "${str:0:4}"
```

Output:

```text
Prog
```

## 10.4 String Replacement

```bash
#!/bin/bash

str="Hello World"

echo "${str/World/Bash}"
```

Output:

```text
Hello Bash
```

## 10.5 Joining Strings

```bash
#!/bin/bash

a="Hello"
b="Students"

c="$a $b"

echo "$c"
```

Output:

```text
Hello Students
```

## 10.6 Comparing Strings

```bash
#!/bin/bash

a="Linux"
b="Linux"

if [ "$a" = "$b" ]
then
    echo "Strings are equal"
else
    echo "Strings are different"
fi
```

Output:

```text
Strings are equal
```

---

# 11. File Handling in Bash

## 11.1 Definition

File handling refers to creating, reading, writing, appending and deleting files using shell commands.

## 11.2 Creating a File

The `touch` command creates an empty file.

```bash
#!/bin/bash

touch student.txt

echo "File created successfully"
```

Output:

```text
File created successfully
```

## 11.3 Writing Data into a File

The `>` operator writes data into a file and overwrites existing content.

```bash
#!/bin/bash

echo "Welcome to Linux" > student.txt

cat student.txt
```

Output:

```text
Welcome to Linux
```

## 11.4 Appending Data into a File

The `>>` operator adds data at the end of a file without removing existing content.

```bash
#!/bin/bash

echo "Bash Scripting" >> student.txt

cat student.txt
```

Output:

```text
Welcome to Linux
Bash Scripting
```

## 11.5 Reading Data from a File

```bash
#!/bin/bash

cat student.txt
```

Output:

```text
Welcome to Linux
Bash Scripting
```

## 11.6 Reading a File Line by Line

```bash
#!/bin/bash

while IFS= read -r line
do
    echo "$line"
done < student.txt
```

Output:

```text
Welcome to Linux
Bash Scripting
```

## 11.7 Deleting a File

```bash
#!/bin/bash

rm student.txt

echo "File deleted"
```

Output:

```text
File deleted
```

## 11.8 Checking File Properties

```bash
#!/bin/bash

file="student.txt"

if [ -e "$file" ]
then
    echo "File exists"

    if [ -s "$file" ]
    then
        echo "File is not empty"
    else
        echo "File is empty"
    fi
else
    echo "File does not exist"
fi
```

Output if file exists and contains data:

```text
File exists
File is not empty
```

---

# 12. Input and Output Redirection

## 12.1 Definition

Redirection changes the default input or output location of a command.

By default:

- Standard input (stdin) comes from the keyboard.
- Standard output (stdout) goes to the terminal.
- Standard error (stderr) goes to the terminal.

## 12.2 Types of Redirection

| Symbol | Meaning |
|---|---|
| `>` | Redirect output, overwrite |
| `>>` | Redirect output, append |
| `<` | Take input from file |
| `2>` | Redirect error output |
| `2>>` | Append error output |
| `&>` | Redirect stdout and stderr |

### Example 1: Output Redirection

```bash
echo "Hello Linux" > output.txt
cat output.txt
```

Output:

```text
Hello Linux
```

### Example 2: Append Output

```bash
echo "Hello Bash" >> output.txt
cat output.txt
```

Output:

```text
Hello Linux
Hello Bash
```

### Example 3: Input Redirection

```bash
wc -w < output.txt
```

Output:

```text
4
```

### Example 4: Error Redirection

```bash
ls unknownfile 2> error.txt
cat error.txt
```

Output (exact message varies):

```text
ls: cannot access 'unknownfile': No such file or directory
```

## 12.3 Pipe Operator

The pipe operator `|` sends the output of one command as input to another command.

Syntax:

```bash
command1 | command2
```

Example:

```bash
ls | sort
```

Possible output:

```text
Desktop
Documents
Downloads
Pictures
```

Another example:

```bash
cat student.txt | wc -l
```

Output:

```text
2
```

## Difference Between Redirection and Pipe

| Redirection | Pipe |
|---|---|
| Transfers input/output to or from a file or stream | Transfers output between commands |
| Uses `>`, `<`, `>>` | Uses `|` |
| Example: `ls > file.txt` | Example: `ls \| sort` |

---

# 13. Linux Text Processing Commands

These commands are commonly used in Bash scripting to search, filter and process text.

## 13.1 grep Command

`grep` searches for a particular word or pattern in a file.

Syntax:

```bash
grep "pattern" filename
```

Example:

```bash
grep "Linux" student.txt
```

Output:

```text
Welcome to Linux
```

Useful options:

| Command | Use |
|---|---|
| `grep -i` | Ignore case |
| `grep -n` | Show line number |
| `grep -v` | Show non-matching lines |
| `grep -c` | Count matching lines |
| `grep -r` | Search recursively |

Example:

```bash
grep -n "Linux" student.txt
```

Output:

```text
1:Welcome to Linux
```

## 13.2 find Command

The `find` command searches for files and directories.

```bash
find . -name "student.txt"
```

Output:

```text
./student.txt
```

Find all `.txt` files:

```bash
find . -name "*.txt"
```

## 13.3 wc Command

`wc` counts lines, words and bytes.

```bash
wc student.txt
```

Possible output:

```text
2 5 31 student.txt
```

Columns represent:

1. Number of lines.
2. Number of words.
3. Number of bytes.

Useful options:

```bash
wc -l student.txt
wc -w student.txt
wc -c student.txt
```

## 13.4 sort Command

Sorts lines of text.

```bash
echo -e "Banana\nApple\nMango" | sort
```

Output:

```text
Apple
Banana
Mango
```

## 13.5 uniq Command

Removes adjacent duplicate lines.

```bash
echo -e "Apple\nApple\nMango" | sort | uniq
```

Output:

```text
Apple
Mango
```

## 13.6 cut Command

Extracts selected sections from each line.

```bash
echo "Rahul:20:BCA" | cut -d ':' -f 1
```

Output:

```text
Rahul
```

Here:

- `-d` specifies delimiter.
- `-f` specifies field number.

## 13.7 sed Command

`sed` is a stream editor used to modify text.

```bash
echo "I like Java" | sed 's/Java/Bash/'
```

Output:

```text
I like Bash
```

## 13.8 awk Command

`awk` is used for text processing and field extraction.

```bash
echo "Rahul 20 BCA" | awk '{print $1}'
```

Output:

```text
Rahul
```

Another example:

```bash
echo "Rahul 20 BCA" | awk '{print $1, $3}'
```

Output:

```text
Rahul BCA
```

---

# 14. Process Management

## 14.1 What is a Process?

A process is a program that is currently running in the operating system.

Every process has a unique Process ID (PID).

## 14.2 Important Process Commands

| Command | Function |
|---|---|
| `ps` | Displays running processes |
| `ps -ef` | Displays detailed process information |
| `top` | Monitors running processes |
| `kill` | Sends a signal to a process |
| `jobs` | Displays background jobs |
| `bg` | Resumes a suspended job in background |
| `fg` | Brings a job to foreground |
| `sleep` | Delays execution |
| `pgrep` | Finds process IDs by name |

Example:

```bash
ps
```

Possible output:

```text
PID  TTY      TIME     CMD
1200 pts/0    00:00:00 bash
1250 pts/0    00:00:00 ps
```

## 14.3 Background Process

A background process runs without blocking the terminal.

The `&` symbol runs a command in the background.

```bash
sleep 100 &
```

Possible output:

```text
[1] 2500
```

Check background jobs:

```bash
jobs
```

Output:

```text
[1]+ Running    sleep 100 &
```

## 14.4 Foreground Process

A foreground process runs directly in the terminal.

```bash
sleep 5
echo "Process completed"
```

Output after the delay:

```text
Process completed
```

## 14.5 kill Command

The `kill` command sends a signal to a process.

```bash
sleep 100 &
pid=$!

kill "$pid"
```

The process receives the default `SIGTERM` signal, requesting it to terminate.

## Difference Between Foreground and Background

| Foreground | Background |
|---|---|
| Runs in the terminal | Runs without occupying the terminal |
| Blocks normal terminal input while running | Terminal remains available |
| Does not require `&` | Usually uses `&` |
| Example: `sleep 10` | Example: `sleep 10 &` |

---

# 15. Debugging and Error Handling

## 15.1 What is Debugging?

Debugging is the process of identifying and correcting errors in a program.

## 15.2 Debugging Using -x

The `-x` option displays commands as Bash executes them.

Example:

```bash
#!/bin/bash

a=10
b=20

sum=$((a+b))

echo "$sum"
```

Execute:

```bash
bash -x test.sh
```

Output:

```text
+ a=10
+ b=20
+ sum=30
+ echo 30
30
```

## 15.3 Exit Status

Every command returns an exit status.

- `0` = Successful execution.
- Non-zero = Error or failure.

Example:

```bash
mkdir test
echo $?
```

Output if successful:

```text
0
```

## 15.4 set -e

The `set -e` option causes a script to exit when an unhandled command fails in situations covered by this option.

Example:

```bash
#!/bin/bash

set -e

echo "Starting"

ls /nonexistent_directory

echo "Finished"
```

Output (error message varies):

```text
Starting
ls: cannot access '/nonexistent_directory': No such file or directory
```

The `Finished` message is not printed.

## 15.5 set -u

The `set -u` option treats the use of an unset variable as an error.

Example:

```bash
#!/bin/bash

set -u

echo "$name"
```

Output:

```text
test.sh: line 5: name: unbound variable
```

## 15.6 trap Command

The `trap` command executes a specified command when a signal or shell event occurs.

Example:

```bash
#!/bin/bash

trap 'echo "Script interrupted"' INT

while true
do
    sleep 1
done
```

When the user presses `Ctrl+C`, output:

```text
Script interrupted
```

---

# 16. Advanced Bash Concepts

## 16.1 Command-Line Arguments

Command-line arguments are values passed to a script during execution.

Example:

```bash
#!/bin/bash

name=$1
age=$2

echo "Name: $name"
echo "Age: $age"
```

Execute:

```bash
bash student.sh Rahul 20
```

Output:

```text
Name: Rahul
Age: 20
```

## 16.2 getopts

`getopts` is used to process command-line options.

Example:

```bash
#!/bin/bash

while getopts "n:a:" opt
do
    case $opt in
        n) name=$OPTARG ;;
        a) age=$OPTARG ;;
        *) echo "Invalid option" ;;
    esac
done

echo "Name: $name"
echo "Age: $age"
```

Execute:

```bash
bash student.sh -n Rahul -a 20
```

Output:

```text
Name: Rahul
Age: 20
```

The colon after `n` and `a` means those options require values.

## 16.3 Here Document

A here document allows multiple lines of input to be passed to a command.

Syntax:

```bash
command <<DELIMITER
text
DELIMITER
```

Example:

```bash
#!/bin/bash

cat <<EOF
Welcome to Linux
Welcome to Bash
Shell Scripting
EOF
```

Output:

```text
Welcome to Linux
Welcome to Bash
Shell Scripting
```

## 16.4 Cron Jobs

Cron is a Linux utility used to schedule commands or scripts automatically.

Open the cron editor:

```bash
crontab -e
```

Add:

```text
0 9 * * * /home/student/backup.sh
```

This runs the script every day at 9:00 AM according to the system's local time.

Cron format:

| Field | Meaning |
|---|---|
| 1st | Minute |
| 2nd | Hour |
| 3rd | Day of month |
| 4th | Month |
| 5th | Day of week |

Example:

```text
* * * * * command
```

Runs every minute.

## 16.5 Regular Expressions

Regular expressions are patterns used to search and match text.

| Pattern | Meaning |
|---|---|
| `^A` | Line starts with A |
| `B$` | Line ends with B |
| `[0-9]` | Any digit |
| `[a-z]` | Lowercase letter |
| `[A-Z]` | Uppercase letter |
| `.` | Any single character |
| `*` | Zero or more repetitions of preceding item |

Example:

```bash
echo "Rahul 123" | grep -E '[0-9]+'
```

Output:

```text
Rahul 123
```

## 16.6 Signals

Signals are notifications sent to processes to control or communicate with them.

| Signal | Meaning |
|---|---|
| `SIGINT` | Interrupt, commonly Ctrl+C |
| `SIGTERM` | Request termination |
| `SIGKILL` | Force termination |
| `SIGHUP` | Hangup |
| `SIGSTOP` | Stop process |

Example:

```bash
kill -TERM 2500
```

Sends a termination request to the process with PID 2500.

---

# 17. Important Bash Practical Programs

These programs are especially useful for college practical examinations and lab work.

## Program 1: Addition of Two Numbers

```bash
#!/bin/bash

echo "Enter first number:"
read a

echo "Enter second number:"
read b

sum=$((a+b))

echo "Sum = $sum"
```

Input:

```text
Enter first number:
10
Enter second number:
20
```

Output:

```text
Sum = 30
```

## Program 2: Find Even or Odd Number

```bash
#!/bin/bash

read -p "Enter number: " n

if (( n % 2 == 0 ))
then
    echo "Even Number"
else
    echo "Odd Number"
fi
```

Input:

```text
Enter number: 8
```

Output:

```text
Even Number
```

## Program 3: Find Greatest Among Three Numbers

```bash
#!/bin/bash

read -p "Enter three numbers: " a b c

if (( a >= b && a >= c ))
then
    echo "$a is greatest"
elif (( b >= a && b >= c ))
then
    echo "$b is greatest"
else
    echo "$c is greatest"
fi
```

Input:

```text
Enter three numbers: 10 25 15
```

Output:

```text
25 is greatest
```

## Program 4: Factorial of a Number

Factorial is the product of all positive integers from 1 to a given number.

Formula:

```text
n! = n × (n-1) × ... × 1
```

Example:

```text
5! = 5 × 4 × 3 × 2 × 1 = 120
```

Program:

```bash
#!/bin/bash

read -p "Enter number: " n

fact=1

for ((i=1; i<=n; i++))
do
    fact=$((fact*i))
done

echo "Factorial = $fact"
```

Input:

```text
Enter number: 5
```

Output:

```text
Factorial = 120
```

## Program 5: Check Prime Number

A prime number is a number greater than 1 that has exactly two factors: 1 and itself.

```bash
#!/bin/bash

read -p "Enter number: " n

count=0

for ((i=1; i<=n; i++))
do
    if (( n%i == 0 ))
    then
        count=$((count+1))
    fi
done

if (( n > 1 && count == 2 ))
then
    echo "Prime Number"
else
    echo "Not Prime"
fi
```

Input:

```text
Enter number: 7
```

Output:

```text
Prime Number
```

## Program 6: Fibonacci Series

The Fibonacci series is a sequence in which each number is the sum of the previous two numbers.

Example:

```text
0, 1, 1, 2, 3, 5, 8...
```

Program:

```bash
#!/bin/bash

read -p "Enter number of terms: " n

a=0
b=1

for ((i=1; i<=n; i++))
do
    echo -n "$a "

    temp=$((a+b))
    a=$b
    b=$temp
done

echo
```

Input:

```text
Enter number of terms: 7
```

Output:

```text
0 1 1 2 3 5 8
```

## Program 7: Reverse a Number

```bash
#!/bin/bash

read -p "Enter number: " n

rev=0

while (( n > 0 ))
do
    rem=$((n%10))
    rev=$((rev*10+rem))
    n=$((n/10))
done

echo "Reverse = $rev"
```

Input:

```text
Enter number: 1234
```

Output:

```text
Reverse = 4321
```

## Program 8: Check Palindrome Number

A palindrome number remains the same when reversed.

Examples: 121, 1331.

```bash
#!/bin/bash

read -p "Enter number: " n

original=$n
rev=0

while (( n > 0 ))
do
    rem=$((n%10))
    rev=$((rev*10+rem))
    n=$((n/10))
done

if (( original == rev ))
then
    echo "Palindrome Number"
else
    echo "Not Palindrome"
fi
```

Input:

```text
Enter number: 121
```

Output:

```text
Palindrome Number
```

## Program 9: Sum of Digits

```bash
#!/bin/bash

read -p "Enter number: " n

sum=0

while (( n > 0 ))
do
    rem=$((n%10))
    sum=$((sum+rem))
    n=$((n/10))
done

echo "Sum of digits = $sum"
```

Input:

```text
Enter number: 1234
```

Output:

```text
Sum of digits = 10
```

## Program 10: Multiplication Table

```bash
#!/bin/bash

read -p "Enter number: " n

for ((i=1; i<=10; i++))
do
    echo "$n x $i = $((n*i))"
done
```

Input:

```text
Enter number: 3
```

Output:

```text
3 x 1 = 3
3 x 2 = 6
3 x 3 = 9
3 x 4 = 12
3 x 5 = 15
3 x 6 = 18
3 x 7 = 21
3 x 8 = 24
3 x 9 = 27
3 x 10 = 30
```

## Program 11: Check Vowel or Consonant

```bash
#!/bin/bash

read -p "Enter a character: " ch

case $ch in
a|e|i|o|u|A|E|I|O|U)
    echo "Vowel"
    ;;
*)
    echo "Consonant or other character"
    ;;
esac
```

Input:

```text
Enter a character: a
```

Output:

```text
Vowel
```

## Program 12: Simple Calculator

```bash
#!/bin/bash

read -p "Enter first number: " a
read -p "Enter second number: " b

echo "1. Addition"
echo "2. Subtraction"
echo "3. Multiplication"
echo "4. Division"

read -p "Enter choice: " ch

case $ch in
1)
    echo "Result = $((a+b))"
    ;;
2)
    echo "Result = $((a-b))"
    ;;
3)
    echo "Result = $((a*b))"
    ;;
4)
    if (( b != 0 ))
    then
        echo "Result = $((a/b))"
    else
        echo "Division by zero not allowed"
    fi
    ;;
*)
    echo "Invalid choice"
    ;;
esac
```

Input:

```text
Enter first number: 20
Enter second number: 10

1. Addition
2. Subtraction
3. Multiplication
4. Division

Enter choice: 1
```

Output:

```text
Result = 30
```

## Program 13: Count Lines, Words and Characters in a File

```bash
#!/bin/bash

read -p "Enter filename: " file

if [ -f "$file" ]
then
    echo "Lines: $(wc -l < "$file")"
    echo "Words: $(wc -w < "$file")"
    echo "Characters: $(wc -m < "$file")"
else
    echo "File not found"
fi
```

Suppose `student.txt` contains:

```text
Hello Linux
Hello Bash
```

Input:

```text
Enter filename: student.txt
```

Output:

```text
Lines: 2
Words: 4
Characters: 23
```

## Program 14: Check Whether a File Exists

```bash
#!/bin/bash

read -p "Enter filename: " file

if [ -f "$file" ]
then
    echo "File exists"
else
    echo "File does not exist"
fi
```

Input:

```text
Enter filename: test.txt
```

Output if present:

```text
File exists
```

## Program 15: Create a Backup of a File

```bash
#!/bin/bash

read -p "Enter filename: " file

if [ -f "$file" ]
then
    cp "$file" "$file.backup"
    echo "Backup created successfully"
else
    echo "File not found"
fi
```

Input:

```text
Enter filename: student.txt
```

Output:

```text
Backup created successfully
```

---

# 18. Important Viva Questions and Answers

| Question | Answer |
|---|---|
| What is Bash? | Bourne Again Shell |
| What is shell scripting? | Writing commands in a file for automatic execution |
| What is a shell? | An interface between user and operating system |
| What is shebang? | First line specifying the script interpreter |
| What is the extension of Bash script? | Commonly `.sh` |
| Which command displays output? | `echo` |
| Which command accepts input? | `read` |
| Which command creates a file? | `touch` |
| Which command changes permissions? | `chmod` |
| Which command deletes a file? | `rm` |
| What does `$1` represent? | First command-line argument |
| What does `$#` represent? | Number of arguments |
| What does `$?` represent? | Previous command exit status |
| What is a function? | Reusable block of code |
| What is an array? | Collection of values under one variable |
| What is a loop? | Repeated execution of statements |
| What is a pipe? | Connects output of one command to another |
| What does `break` do? | Terminates a loop |
| What does `continue` do? | Skips current iteration |
| What is cron? | Task scheduling utility |

---

# 19. Important Differences for Exams

| Topic | Difference |
|---|---|
| `>` vs `>>` | Overwrite vs append |
| `=` vs `-eq` | String equality vs integer equality |
| `for` vs `while` | Iteration over values vs condition-based repetition |
| `while` vs `until` | Runs while condition is true vs until condition becomes true |
| `break` vs `continue` | Stops loop vs skips iteration |
| `echo` vs `read` | Displays output vs accepts input |
| `cp` vs `mv` | Copies vs moves |
| `grep` vs `find` | Searches text vs searches files/directories |
| Foreground vs background | Occupies terminal vs runs in background |
| Local vs environment variable | Function-scoped variable vs variable exported to child processes |

---

# 20. Practice Questions

Try these programs yourself after studying the examples.

1. Write a program to find the square of a number.
2. Write a program to find the smallest of three numbers.
3. Write a program to print numbers from 10 to 1.
4. Write a program to check whether a year is a leap year.
5. Write a program to count vowels in a string.
6. Write a program to find the largest element in an array.
7. Write a program to display all files in a directory.
8. Write a menu-driven program using case.

### Hints

| Question | Hint |
|---|---|
| Square of a number | Use `n*n` |
| Smallest of three | Use if-elif-else |
| Print 10 to 1 | Use a descending loop |
| Leap year | Check divisibility by 400, or by 4 but not 100 |
| Count vowels | Use a loop and case |
| Largest array element | Compare array elements |
| List files | Use `ls` or a loop |
| Menu-driven program | Use case statement |

---

# 📌 Recommended Study Order

| Priority | Chapters |
|---|---|
| ⭐ Very Important | Variables, operators, conditions, loops |
| ⭐ Very Important | Functions, arrays, file handling |
| Important | Linux commands, special variables, redirection |
| Important | Process management, debugging |
| Advanced | Cron, getopts, signals, regular expressions |

## 🎯 Study Tips

- Practise writing every program yourself.
- Understand the logic instead of memorizing code.
- Run scripts in a Linux terminal.
- Learn the output of every program.
- Practise viva questions before practical examinations.

---

## 🐧 Conclusion

Bash scripting is an important skill for Linux users, system administrators, DevOps engineers and automation professionals.

These notes cover Bash scripting from beginner to advanced level, including theoretical concepts, practical programs, examples, outputs and viva questions.

**Happy Learning! 🚀**

---
