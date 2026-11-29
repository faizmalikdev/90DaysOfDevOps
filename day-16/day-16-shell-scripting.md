
# Day 16 – Shell Scripting Basics

## Objective

Learn the fundamentals of Bash shell scripting and understand how to automate basic Linux tasks using variables, user input, conditional statements, and system commands.

## 1. Introduction to Shell Scripting

A shell script is a file containing a series of Linux commands that execute together.

In DevOps, shell scripting is useful for automating repetitive tasks such as:

- Checking server health.
- Monitoring services.
- Managing files and directories.
- Automating deployments.
- Performing system administration tasks.

### What is Bash?

Bash stands for Bourne Again Shell. It is a command-line interpreter that allows users to interact with the Linux operating system and execute shell scripts.

## 2. Shebang and Script Execution

The shebang tells Linux which interpreter should execute the script.

```bash
#!/bin/bash

echo "Hello, my name is faiz..."
```

### Commands used

```bash
vim hello.sh
chmod +x hello.sh
./hello.sh
```

### Output

```text
Hello, my name is faiz...
```

### Explanation

- `vim hello.sh` creates or opens the script in Vim.
- `#!/bin/bash` specifies Bash as the interpreter.
- `chmod +x hello.sh` gives the script execute permission.
- `./hello.sh` executes the script from the current directory.

**What happens without a shebang?**

When a script is executed directly without a valid shebang, it may produce an executable-format error. Some interactive shells automatically try to interpret it as a shell script. Running `bash hello.sh` explicitly uses Bash even without a shebang.

## 3. Variables in Bash

Variables are used to store information that can be reused inside a script.

### Script: variables.sh

```bash
#!/bin/bash

NAME="Faiz"
ROLE="DevOps Engineer"

echo "my name is $NAME and my $ROLE"
```

### Commands used

```bash
vim variables.sh
chmod +x variables.sh
./variables.sh
```

### Output

```text
my name is faiz and my DevOps Engineer
```

### Single Quotes vs Double Quotes

Commands tested:

```bash
echo "My role is $ROLE"
echo 'My role is $ROLE'
```

Output:

```text
My role is DevOps Engineer
My role is $ROLE
```

**Key difference:**

- Double quotes allow variable expansion.
- Single quotes treat the content literally.

**Important:** Do not add spaces around `=` when assigning variables.

```bash
NAME="Faiz"    # Correct
NAME = "Faiz"  # Incorrect
```

## 4. User Input Using read

The `read` command accepts input from the user and stores it in a variable.

### Script: greet.sh

```bash
#!/bin/bash

read -p "Enter your name: " NAME
read -p "Enter your age: " AGE

echo "my name is $NAME and age is $AGE"
```

### Commands used

```bash
vim greet.sh
chmod +x greet.sh
./greet.sh
```

### Output

```text
enter your name: faiz
enter your age: 21
my name is faiz and age is 21
```

### Explanation

- `read` accepts user input.
- `-p` displays a prompt before accepting input.
- `$NAME` and `$AGE` access the stored values.

## 5. Conditional Statements (if-else)

Conditional statements allow a script to make decisions based on conditions.

### Task 5.1 – Check Positive, Negative, or Zero

### Script: check_nums.sh

```bash
#!/bin/bash

read -p "Enter any number: " NUMBER

if [ "$NUMBER" -gt 0 ]; then
    echo "Number is positive."
elif [ "$NUMBER" -lt 0 ]; then
    echo "Number is negative."
else
    echo "Number is zero."
fi
```

### Commands used

```bash
vim check_nums.sh
chmod +x check_nums.sh
./check_nums.sh
```

### Output

**Test 1:**

```text
enter any number: 48
Number is positive.
```

**Test 2:**

```text
enter any number: -9
Number is negative.
```

**Test 3:**

```text
enter any number: 0
number is zero.
```

### Common comparison operators

| Operator | Meaning |
|---|---|
| `-gt` | Greater than |
| `-lt` | Less than |
| `-eq` | Equal to |
| `-ge` | Greater than or equal to |
| `-le` | Less than or equal to |
| `-ne` | Not equal to |

Note: These operators are for integer comparisons.

## 6. File Existence Checking

Bash provides different file test operators to check whether a file or directory exists.

### Script: file_check.sh

```bash
#!/bin/bash

read -p "Enter a filename: " FILE

if [ -f "$FILE" ]; then
    echo "File exists."
else
    echo "File does not exist."
fi
```

### Commands used

```bash
vim file_check.sh
chmod +x file_check.sh
./file_check.sh
```

### Output

**Test 1:**

```text
Enter a filename: greet.sh
file is exists..
```

**Test 2:**

```text
Enter a filename: file_check
file does not exist..
```

**Test 3:**

```text
Enter a filename: file_check.sh
file is exists..
```

### Explanation

The `-f` operator checks whether the specified path exists and is a regular file.

Other useful file test operators:

| Operator | Meaning |
|---|---|
| `-f` | Regular file exists |
| `-d` | Directory exists |
| `-e` | File or directory exists |
| `-r` | File is readable |
| `-w` | File is writable |
| `-x` | File is executable |

## 7. Checking Linux Service Status

In DevOps, checking whether services are running is an important system administration task.

We can use `systemctl` to manage and inspect Linux services.

### Script: server_check.sh

```bash
#!/bin/bash

SERVICE="cron"

read -p "Do you want to check the status of $SERVICE? (y/n): " ANSWER

if [[ "$ANSWER" == "y" || "$ANSWER" == "Y" ]]; then

    if systemctl is-active --quiet "$SERVICE"; then
        echo "$SERVICE is running."
    else
        echo "$SERVICE is not running."
        systemctl status "$SERVICE" --no-pager
    fi

elif [[ "$ANSWER" == "n" || "$ANSWER" == "N" ]]; then
    echo "Skipped."

else
    echo "Invalid choice. Please enter y or n."
fi
```

### Commands used

```bash
vim server_check.sh
chmod +x server_check.sh
./server_check.sh
```

### Output

**Test 1 – Check service status:**

```text
Do you want to check the status of cron? (y/n): y
cron is running.
```

**Test 2 – Skip service check:**

```text
Do you want to check the status of cron? (y/n): n
Skipped.
```

### Explanation

- `systemctl is-active --quiet cron` checks whether the service is active.
- `--quiet` suppresses normal command output.
- `systemctl status cron` displays detailed service information.
- `[[ ... ]]` is Bash conditional syntax.
- `||` means OR.

## 8. Important Commands Learned

| Command | Purpose |
|---|---|
| `vim filename.sh` | Create or edit a script |
| `chmod +x filename.sh` | Make a script executable |
| `./filename.sh` | Execute a script |
| `echo` | Display text |
| `read` | Accept user input |
| `if / elif / else` | Perform conditional checks |
| `systemctl status` | Display service status |
| `systemctl is-active` | Check whether a service is active |

## 9. Key Learnings

1. Learned how to create and execute Bash scripts using the shebang.
2. Understood variables, user input, and the difference between single and double quotes.
3. Practised conditional statements to check numbers, file existence, and Linux service status.

## Conclusion

Day 16 helped me understand the fundamentals of Bash scripting through practical exercises.

I learned how shell scripts can automate repetitive Linux tasks and make system administration easier.

These concepts are important foundations for my DevOps journey.
