
# Day 18 – Shell Scripting: Functions & Intermediate Concepts

## Objective

Learn how to write reusable and safer Bash scripts using functions, return values, local variables, strict mode, and system information commands.

## Task 1 – Basic Functions

A function is a reusable block of code that performs a specific task. We can define it once and call it whenever required.

### Script: functions.sh

```bash
#!/bin/bash

greet() {
    local NAME="$1"
    echo "Hello, $NAME!"
}

add() {
    local SUM=$(($1 + $2))
    echo "Sum is: $SUM"
}

greet "Faiz"
add 10 20
```

### Commands

```bash
vim functions.sh
chmod +x functions.sh
./functions.sh
```

### Output

```text
Hello, Faiz!
Sum is: 30
```

### Explanation

| Attribute | Meaning |
|---|---|
| `greet()` | Defines a function named greet |
| `add()` | Defines a function named add |
| `$1` | First argument passed to the function |
| `$2` | Second argument passed to the function |
| `local` | Creates a variable limited to the function |
| `echo` | Prints output |
| `$(( ))` | Performs arithmetic calculations |

**Key learning:** Functions help avoid repeating the same code and make scripts easier to maintain.

---

## Task 2 – Functions with Return Values

Functions can execute Linux commands and display their results. They can also return an exit status using `return`.

### Script: disk_check.sh

```bash
#!/bin/bash

check_disk() {
    echo "Disk Usage:"
    df -h /
}

check_memory() {
    echo "Memory Usage:"
    free -h
}

echo "===== System Resource Report ====="

check_disk
check_memory

echo "===== Report Completed ====="
```

### Commands

```bash
vim disk_check.sh
chmod +x disk_check.sh
./disk_check.sh
```

### Expected Output

```text
===== System Resource Report =====
Disk Usage:
Filesystem      Size  Used Avail Use% Mounted on
...

Memory Usage:
               total        used        free
...

===== Report Completed =====
```

### Explanation

| Command | Meaning |
|---|---|
| `df -h /` | Displays disk usage of the root filesystem |
| `free -h` | Displays memory usage |
| `-h` | Shows sizes in human-readable units |
| `check_disk` | Calls the disk checking function |
| `check_memory` | Calls the memory checking function |

**Understanding return values:**

In Bash, `return` sets a function's exit status. It normally returns a value from 0 to 255.

Example:

```bash
check_status() {
    return 0
}

check_status

echo "Exit status: $?"
```

Output:

```text
Exit status: 0
```

- `return 0` means success.
- A non-zero return value usually indicates failure.
- `$?` stores the exit status of the last executed command.

**Key learning:** Functions can organize system monitoring commands into reusable sections.

---

## Task 3 – Strict Mode: set -euo pipefail

Strict mode helps make Bash scripts safer by detecting common errors.

### Script: strict_demo.sh

```bash
#!/bin/bash

set -euo pipefail

echo "Script started"

NAME="Faiz"
echo "Hello, $NAME"

echo "Script completed"
```

### Commands

```bash
vim strict_demo.sh
chmod +x strict_demo.sh
./strict_demo.sh
```

### Output

```text
Script started
Hello, Faiz
Script completed
```

### Testing Strict Mode

#### 1. set -e

Stops the script when an unhandled command fails.

```bash
#!/bin/bash
set -e

echo "Before failure"

ls /this-directory-does-not-exist

echo "This line will not execute."
```

Expected behavior: The script stops after the failed `ls` command.

#### 2. set -u

Treats undefined variables as errors.

```bash
#!/bin/bash
set -u

echo "$UNDEFINED_VARIABLE"

echo "This line will not execute."
```

Expected behavior: Bash reports an unbound variable and stops the script.

#### 3. set -o pipefail

Makes a pipeline return a failure status if any command in the pipeline fails.

```bash
#!/bin/bash
set -o pipefail

false | true

echo "Exit status: $?"
```

Output:

```text
Exit status: 1
```

Without `pipefail`, the pipeline normally returns the status of its last command, which is `true` (0).

### Explanation of Strict Mode

| Attribute | Meaning |
|---|---|
| `set -e` | Exit when an unhandled command fails |
| `set -u` | Treat undefined variables as errors |
| `set -o pipefail` | Detect failures inside pipelines |
| `set -euo pipefail` | Enables all three safety options |

**Key learning:** Strict mode helps catch errors early and makes scripts more reliable. It has exceptions and should not replace explicit error checking.

---

## Task 4 – Local Variables

A local variable is available only inside the function where it is declared.

### Script: local_demo.sh

```bash
#!/bin/bash

NAME="Global Faiz"

show_local() {
    local NAME="Local Faiz"
    echo "Inside function: $NAME"
}

show_global() {
    NAME="Updated Global Faiz"
    echo "Inside function: $NAME"
}

echo "Before function: $NAME"

show_local
echo "After local function: $NAME"

show_global
echo "After global function: $NAME"
```

### Commands

```bash
vim local_demo.sh
chmod +x local_demo.sh
./local_demo.sh
```

### Output

```text
Before function: Global Faiz
Inside function: Local Faiz
After local function: Global Faiz
Inside function: Updated Global Faiz
After global function: Updated Global Faiz
```

### Explanation

| Attribute | Meaning |
|---|---|
| `local NAME` | Creates a function-local variable |
| `NAME="value"` | Creates or updates a variable without local scope |
| Global variable | Can be accessed throughout the script |
| Local variable | Exists only within its function |

**Key learning:** Using `local` prevents functions from accidentally changing global variables.

---

## Task 5 – System Information Reporter

In DevOps, system monitoring is important for understanding server health and resource usage.

This script collects hostname, operating system, uptime, disk usage, memory usage, and CPU-consuming processes.

### Script: system_info.sh

```bash
#!/bin/bash

set -euo pipefail

show_system_info() {
    echo "Hostname: $(hostname)"

    if [ -r /etc/os-release ]; then
        . /etc/os-release
        echo "Operating System: $PRETTY_NAME"
    else
        echo "OS information unavailable"
    fi
}

show_uptime() {
    echo "System Uptime:"
    uptime
}

show_disk_usage() {
    echo "Top 5 Disk Usage Entries:"
    du -ah /home 2>/dev/null | sort -rh | head -n 5 || true
}

show_memory_usage() {
    echo "Memory Usage:"
    free -h
}

show_cpu_processes() {
    echo "Top 5 CPU-Consuming Processes:"
    ps -eo pid,comm,%cpu --sort=-%cpu | head -n 6
}

main() {
    echo "================================"
    echo "       SYSTEM INFO REPORT"
    echo "================================"

    echo
    echo "----- HOSTNAME AND OS -----"
    show_system_info

    echo
    echo "----- UPTIME -----"
    show_uptime

    echo
    echo "----- DISK USAGE -----"
    show_disk_usage

    echo
    echo "----- MEMORY USAGE -----"
    show_memory_usage

    echo
    echo "----- TOP CPU PROCESSES -----"
    show_cpu_processes

    echo
    echo "===== REPORT COMPLETED ====="
}

main
```

### Commands

```bash
vim system_info.sh
chmod +x system_info.sh
./system_info.sh
```

### Expected Output Structure

```text
================================
       SYSTEM INFO REPORT
================================

----- HOSTNAME AND OS -----
Hostname: ...
Operating System: ...

----- UPTIME -----
...

----- DISK USAGE -----
...

----- MEMORY USAGE -----
...

----- TOP CPU PROCESSES -----
...

===== REPORT COMPLETED =====
```

### Explanation of Important Commands

| Command | Purpose |
|---|---|
| `hostname` | Displays the system hostname |
| `/etc/os-release` | Contains Linux distribution information |
| `uptime` | Shows how long the system has been running |
| `du -ah /home` | Shows file and directory sizes under `/home` |
| `sort -rh` | Sorts sizes in reverse numerical order |
| `head -n 5` | Displays the first five lines |
| `free -h` | Displays memory information |
| `ps` | Displays running processes |
| `--sort=-%cpu` | Sorts processes by CPU usage, highest first |
| `main()` | Main function that runs all other functions |
| `|| true` | Prevents a failed disk-usage pipeline from stopping the script |

**Important:** The disk section reports the five largest entries under `/home`, not across the entire filesystem. The CPU section displays five processes plus the header.

---

## Important Bash Concepts Learned

| Concept | Purpose |
|---|---|
| Functions | Reuse code |
| Arguments | Pass information to functions |
| `return` | Set a function's exit status |
| `local` | Create function-local variables |
| `set -e` | Stop on unhandled command failures |
| `set -u` | Detect undefined variables |
| `pipefail` | Detect failures in pipelines |
| `$?` | Read the previous command's exit status |
| `$(command)` | Capture command output |
| `||` | Run another command when the previous command fails |

## Key Learnings

1. Learned how to create reusable Bash functions and pass arguments to them.
2. Understood strict mode, return statuses, and local versus global variables.
3. Built a system information reporter using Linux commands and multiple functions.

## Conclusion

Day 18 helped me move beyond basic Bash scripting and understand how to write cleaner, reusable, and safer scripts.

I learned how functions improve code organization, how strict mode helps detect errors, and how to automate basic system monitoring.

These concepts are useful for Linux administration and real-world DevOps automation.
