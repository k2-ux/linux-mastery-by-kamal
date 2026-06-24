# How to Create and Run Shell Scripts in Linux

## 1. Create the Script File

Open a text editor and create a new file with a `.sh` extension:

```bash
nano myscript.sh
```

---

## 2. Write the Script

Always start with a **shebang line** — it tells the system which interpreter to use:

```bash
#!/bin/bash
echo "Hello, World!"
```

Save and exit nano: `Ctrl+O` to save, `Ctrl+X` to exit.

---

## 3. Make It Executable

By default a new file has no execute permission. Grant it:

```bash
chmod +x myscript.sh
```

Verify the permission was set:

```bash
ls -l myscript.sh
# Output example: -rwxr-xr-x 1 user user 42 Jun 24 myscript.sh
```

---

## 4. Run the Script

### From the current directory (most common)

```bash
./myscript.sh
```

### Using bash explicitly (no chmod needed)

```bash
bash myscript.sh
```

### Using an absolute path

```bash
/home/user/myscript.sh
```

### Run from anywhere (add to PATH)

```bash
# Copy or move the script to a directory already in PATH:
sudo cp myscript.sh /usr/local/bin/myscript

# Now run it like any built-in command:
myscript
```

---

## 5. Why `./` is Required

The shell searches for commands only inside directories listed in `$PATH`. Your current directory is not in `$PATH` by default, so you must prefix with `./` to say "look right here".

```bash
echo $PATH
# /usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin
```

---

## 6. Passing Arguments to a Script

Arguments are accessed inside the script with `$1`, `$2`, etc.

```bash
#!/bin/bash
echo "First argument:  $1"
echo "Second argument: $2"
echo "All arguments:   $@"
echo "Argument count:  $#"
```

Run it:

```bash
./myscript.sh hello world
# First argument:  hello
# Second argument: world
# All arguments:   hello world
# Argument count:  2
```

---

## 7. Making a Script Fail Safely

Add this at the top of every production script:

```bash
#!/bin/bash
set -euo pipefail
# -e           exit immediately on any error
# -u           treat unset variables as errors
# -o pipefail  catch errors inside pipes
```

---

## 8. Common Script Patterns

### Variables

```bash
#!/bin/bash
NAME="Alice"
echo "Hello, $NAME"
```

### If / Else

```bash
#!/bin/bash
if [ "$1" == "hello" ]; then
  echo "You said hello!"
else
  echo "You said something else."
fi
```

### For Loop

```bash
#!/bin/bash
for i in 1 2 3 4 5; do
  echo "Number: $i"
done
```

### While Loop

```bash
#!/bin/bash
count=1
while [ $count -le 5 ]; do
  echo "Count: $count"
  count=$((count + 1))
done
```

### Functions

```bash
#!/bin/bash
greet() {
  local name="$1"
  echo "Hello, $name!"
}

greet "World"
greet "Linux"
```

### Reading User Input

```bash
#!/bin/bash
echo "Enter your name:"
read name
echo "Hello, $name!"
```

### Check Exit Code of a Command

```bash
#!/bin/bash
if ! cp source.txt dest.txt; then
  echo "Error: copy failed" >&2
  exit 1
fi
echo "Copy successful."
```

---

## 9. Scheduling a Script with Cron

To run a script automatically at set times, use cron:

```bash
crontab -e
```

Cron syntax: `minute hour day month weekday command`

```
# Run every day at 2:30 AM
30 2 * * * /home/user/myscript.sh >> /var/log/myscript.log 2>&1

# Run every Monday at 9 AM
0 9 * * 1 /home/user/weekly.sh

# Run every hour
0 * * * * /home/user/hourly.sh
```

---

## 10. Useful Tips

| Tip | Command |
|---|---|
| Print each command before executing it (debug mode) | `bash -x myscript.sh` |
| Check for syntax errors without running | `bash -n myscript.sh` |
| Redirect stdout and stderr to a log file | `./myscript.sh >> out.log 2>&1` |
| Run in background | `./myscript.sh &` |
| Keep running after logout | `nohup ./myscript.sh &` |
| Source a script (run in current shell) | `source myscript.sh` or `. myscript.sh` |
