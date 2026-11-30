# Day 17 – Shell Scripting: Loops, Arguments & Error Handling

## Objective

Learn how to write more advanced Bash scripts using loops, command-line arguments, package installation, and error handling.

## 1. For Loop

A `for` loop is used to execute commands repeatedly for each item in a list.

### Task 1.1 – Print Five Fruits

**File: `for_loop.sh`**

```bash
#!/bin/bash

FRUITS=("Apple" "Banana" "Mango" "Orange" "Grapes")

for fruit in "${FRUITS[@]}"; do
    echo "$fruit"
done
```

**Commands:**

```bash
chmod +x for_loop.sh
./for_loop.sh
```

**Output:**

```text
Apple
Banana
Mango
Orange
Grapes
```

### Task 1.2 – Print Numbers 1 to 10

**File: `count.sh`**

```bash
#!/bin/bash

for i in {1..10}; do
    echo "$i"
done
```

**Commands:**

```bash
chmod +x count.sh
./count.sh
```

**Output:**

```text
1
2
3
4
5
6
7
8
9
10
```

## 2. While Loop

A `while` loop executes commands as long as a given condition is true.

### Task 2 – Countdown

**File: `countdown.sh`**

```bash
#!/bin/bash

read -p "Enter a number: " NUMBER

while [ "$NUMBER" -ge 0 ]; do
    echo "$NUMBER"
    NUMBER=$((NUMBER - 1))
done

echo "Done!"
```

**Commands:**

```bash
chmod +x countdown.sh
./countdown.sh
```

**Example Output:**

```text
Enter a number: 5
5
4
3
2
1
0
Done!
```

## 3. Command-Line Arguments

Command-line arguments allow us to pass values to a script during execution.

### Important Argument Variables

| Variable | Description |
|---|---|
| `$0` | Script name |
| `$1` | First argument |
| `$2` | Second argument |
| `$#` | Total number of arguments |
| `$@` | All arguments |
| `$?` | Exit status of the previous command |

### Task 3.1 – Greeting Using Arguments

**File: `greet.sh`**

```bash
#!/bin/bash

if [ -z "$1" ]; then
    echo "Usage: ./greet.sh <name>"
    exit 1
fi

echo "Hello, $1!"
```

**Commands:**

```bash
chmod +x greet.sh
./greet.sh Faiz
```

**Output:**

```text
Hello, Faiz!
```

Without an argument:

```bash
./greet.sh
```

Output:

```text
Usage: ./greet.sh <name>
```

### Task 3.2 – Demonstrate Arguments

**File: `args_demo.sh`**

```bash
#!/bin/bash

echo "Script name: $0"
echo "Total arguments: $#"
echo "All arguments: $@"
```

**Commands:**

```bash
chmod +x args_demo.sh
./args_demo.sh Faiz Docker AWS Linux
```

**Output:**

```text
Script name: ./args_demo.sh
Total arguments: 4
All arguments: Faiz Docker AWS Linux
```

## 4. Install Packages Using a Script

Package installation can be automated using Bash scripts.

This script checks whether Nginx, curl, and wget are installed. If a package is missing, it installs it.

**File: `install_packages.sh`**

```bash
#!/bin/bash

if [ "$EUID" -ne 0 ]; then
    echo "Please run this script as root."
    exit 1
fi

PACKAGES=("nginx" "curl" "wget")

apt-get update

for package in "${PACKAGES[@]}"; do

    if dpkg -s "$package" &> /dev/null; then
        echo "$package is already installed."
    else
        echo "Installing $package..."

        if apt-get install -y "$package"; then
            echo "$package installed successfully."
        else
            echo "Failed to install $package."
            exit 1
        fi
    fi

done

echo "Package installation process completed."
```

**Commands:**

```bash
chmod +x install_packages.sh
./install_packages.sh
sudo ./install_packages.sh
```

**Expected Output Without Root:**

```text
Please run this script as root.
```

**Expected Behavior With Root:**

- Checks installed packages.
- Skips packages that are already installed.
- Installs missing packages.
- Displays the installation status.

Note: This script is designed for Ubuntu/Debian-based Linux distributions.

## 5. Error Handling

Error handling helps scripts deal with failures instead of continuing blindly.

### Important Concepts

| Command | Purpose |
|---|---|
| `set -e` | Exit when an unhandled command fails |
| `||` | Execute the next command if the previous command fails |
| `exit 1` | Exit the script with an error status |
| `exit 0` | Exit successfully |

### Task 5 – Safe Script

**File: `safe_script.sh`**

```bash
#!/bin/bash

set -e

mkdir /tmp/devops-test || echo "Directory already exists"

cd /tmp/devops-test || {
    echo "Failed to enter directory."
    exit 1
}

touch test.txt || {
    echo "Failed to create file."
    exit 1
}

echo "Script completed successfully."
```

**Commands:**

```bash
chmod +x safe_script.sh
./safe_script.sh
```

**Expected Output on First Run:**

```text
Script completed successfully.
```

**Expected Behavior on Second Run:**

```text
mkdir: cannot create directory '/tmp/devops-test': File exists
Directory already exists
Script completed successfully.
```

The exact error message may vary.

## 6. Key Learnings

1. Learned how to use `for` and `while` loops to automate repetitive tasks.
2. Understood command-line arguments such as `$1`, `$2`, `$#`, and `$@`.
3. Learned package installation, root permission checks, and basic error handling using `set -e` and `||`.

## Conclusion

Day 17 helped me understand how to write more practical Bash scripts.

I learned how loops, arguments, package management, and error handling can make Linux automation easier and more reliable.

These skills are useful for automating repetitive tasks in real-world DevOps environments.
