# Linux Mastery — Exercises Q&A

---

## Chapter 1: Introduction to the Linux Command Line

**Q1. Create a directory named "practice" and move into it.**

```bash
mkdir practice
cd practice
```

---

**Q2. Create 5 text files named file1.txt to file5.txt inside the practice directory.**

```bash
touch file1.txt file2.txt file3.txt file4.txt file5.txt
```

---

**Q3. Display the contents of file1.txt to file5.txt.**

```bash
cat file1.txt file2.txt file3.txt file4.txt file5.txt
```

---

**Q4. Create a subdirectory named "subdir" inside the practice directory.**

```bash
mkdir subdir
```

---

**Q5. Move file1.txt to subdir.**

```bash
mv file1.txt subdir/
```

---

**Q6. Copy file2.txt to subdir.**

```bash
cp file2.txt subdir/
```

---

**Q7. Rename file3.txt to new_file3.txt.**

```bash
mv file3.txt new_file3.txt
```

---

**Q8. Remove file4.txt.**

```bash
rm file4.txt
```

---

**Q9. Count the number of lines in file5.txt.**

```bash
wc -l file5.txt
```

---

**Q10. Concatenate file1.txt and file2.txt into a new file named combined.txt.**

```bash
cat subdir/file1.txt file2.txt > combined.txt
```

---

**Q11. Search for a specific word in file5.txt.**

```bash
grep "word" file5.txt
```

---

**Q12. Sort the contents of file2.txt in ascending order.**

```bash
sort file2.txt
```

---

**Q13. Count the number of words in new_file3.txt.**

```bash
wc -w new_file3.txt
```

---

**Q14. Use the echo command to add text to the end of new_file3.txt.**

```bash
echo "some new text" >> new_file3.txt
```

---

**Q15. Replace a specific word in a file with another word.**

```bash
sed -i 's/oldword/newword/g' file5.txt
```

---

**Q16. Display the last 10 lines of file5.txt.**

```bash
tail -n 10 file5.txt
```

---

**Q17. Display the first 10 lines of file1.txt (located in subdir).**

```bash
head -n 10 subdir/file1.txt
```

---

**Q18. Combine the contents of file2.txt and new_file3.txt into a new file named combined2.txt.**

```bash
cat file2.txt new_file3.txt > combined2.txt
```

---

**Q19. Display the size of file1.txt.**

```bash
du -h subdir/file1.txt
# or
ls -lh subdir/file1.txt
```

---

**Q20. Remove the subdir directory.**

```bash
rm -r subdir
```

---

**Q21. Change the permissions of file5.txt to allow read and write access for the owner, and read access for others.**

```bash
chmod 644 file5.txt
```

---

**Q22. Display the current directory.**

```bash
pwd
```

---

**Q23. Display the list of files in the current directory, including hidden files.**

```bash
ls -a
```

---

**Q24. Display the date and time.**

```bash
date
```

---

**Q25. Display the system information (e.g., kernel version, architecture, and uptime).**

```bash
uname -a
uptime
```

---

## Chapter 2: Managing Files and Directories

**Q1. Copy a file from one directory to another.**

```bash
cp /path/to/source/file.txt /path/to/destination/
```

---

**Q2. Move a file from one directory to another.**

```bash
mv /path/to/source/file.txt /path/to/destination/
```

---

**Q3. Rename a file in the same directory.**

```bash
mv oldname.txt newname.txt
```

---

**Q4. Copy a directory and all of its contents to another location.**

```bash
cp -r /path/to/source_dir/ /path/to/destination/
```

---

**Q5. Move a directory and all of its contents to another location.**

```bash
mv /path/to/source_dir/ /path/to/destination/
```

---

**Q6. Rename a directory in the same location.**

```bash
mv old_dirname new_dirname
```

---

**Q7. Copy multiple files to another directory.**

```bash
cp file1.txt file2.txt file3.txt /path/to/destination/
```

---

**Q8. Move multiple files to another directory.**

```bash
mv file1.txt file2.txt file3.txt /path/to/destination/
```

---

**Q9. Copy files with specific extensions to another directory.**

```bash
cp *.txt /path/to/destination/
```

---

**Q10. Move files with specific extensions to another directory.**

```bash
mv *.txt /path/to/destination/
```

---

**Q11. Rename multiple files in the same directory.**

```bash
# Using a loop to add a prefix to all .txt files
for f in *.txt; do mv "$f" "new_$f"; done
```

---

**Q12. Copy a file to a directory using an absolute path.**

```bash
cp /home/user/file.txt /home/user/backup/
```

---

**Q13. Move a file to a directory using an absolute path.**

```bash
mv /home/user/file.txt /home/user/archive/
```

---

**Q14. Copy a directory to another directory using a relative path.**

```bash
cp -r mydir/ ../other_dir/
```

---

**Q15. Move a directory to another directory using a relative path.**

```bash
mv mydir/ ../other_dir/
```

---

**Q16. Copy a file to the home directory.**

```bash
cp file.txt ~/
```

---

**Q17. Move a file to the home directory.**

```bash
mv file.txt ~/
```

---

**Q18. Copy a directory to the root directory (requires sudo).**

```bash
sudo cp -r mydir/ /
```

---

**Q19. Move a directory to the root directory (requires sudo).**

```bash
sudo mv mydir/ /
```

---

**Q20. Rename a file to a new name with spaces in it.**

```bash
mv file.txt "my new file.txt"
```

---

**Q21. Create a new file named "permission_file.txt" and change its permissions to read-only for the owner, and no access for others.**

```bash
touch permission_file.txt
chmod 400 permission_file.txt
```

---

**Q22. Create a new directory named "permission_dir" and change its permissions to allow the owner to read, write, and execute, and no access for others.**

```bash
mkdir permission_dir
chmod 700 permission_dir
```

---

**Q23. Add write permission to the group owner of "permission_file.txt".**

```bash
chmod g+w permission_file.txt
```

---

**Q24. Add execute permission to others for "permission_dir".**

```bash
chmod o+x permission_dir
```

---

**Q25. Change the owner of "permission_file.txt" to another user and verify the change.**

```bash
sudo chown otheruser permission_file.txt
ls -l permission_file.txt
```

---

## Chapter 3: Working with Text Files

**Q1. Create a new text file in the current directory.**

```bash
touch newfile.txt
# or open an editor:
nano newfile.txt
```

---

**Q2. Append text to an existing text file.**

```bash
echo "This is appended text" >> newfile.txt
```

---

**Q3. Delete a line from a text file.**

```bash
# Delete line number 3
sed -i '3d' newfile.txt
```

---

**Q4. Insert a new line into a text file at a specific location.**

```bash
# Insert "new line" after line 2
sed -i '2a\new line' newfile.txt
```

---

**Q5. Replace text in a text file.**

```bash
sed -i 's/old_text/new_text/g' newfile.txt
```

---

**Q6. Copy the contents of one text file to another.**

```bash
cp source.txt destination.txt
# or to append:
cat source.txt >> destination.txt
```

---

**Q7. Count the number of lines in a text file.**

```bash
wc -l newfile.txt
```

---

**Q8. Display the first 10 lines of a text file.**

```bash
head newfile.txt
# or explicitly:
head -n 10 newfile.txt
```

---

**Q9. Display the last 10 lines of a text file.**

```bash
tail newfile.txt
# or explicitly:
tail -n 10 newfile.txt
```

---

**Q10. Concatenate two text files into one.**

```bash
cat file1.txt file2.txt > combined.txt
```

---

**Q11. Sort the contents of a text file.**

```bash
sort newfile.txt
# To sort in-place:
sort newfile.txt -o newfile.txt
```

---

**Q12. Remove duplicates from a text file.**

```bash
sort newfile.txt | uniq > deduped.txt
```

---

**Q13. Search for a specific word in a text file.**

```bash
grep "searchword" newfile.txt
```

---

**Q14. Extract specific lines from a text file.**

```bash
# Extract lines 5 through 10
sed -n '5,10p' newfile.txt
```

---

**Q15. Replace tabs with spaces in a text file.**

```bash
expand newfile.txt > newfile_spaces.txt
# or using sed:
sed -i 's/\t/    /g' newfile.txt
```

---

**Q16. Replace spaces with tabs in a text file.**

```bash
unexpand -a newfile.txt > newfile_tabs.txt
# or using sed:
sed -i 's/    /\t/g' newfile.txt
```

---

**Q17. Remove leading and trailing whitespace from a text file.**

```bash
sed -i 's/^[[:space:]]*//;s/[[:space:]]*$//' newfile.txt
```

---

**Q18. Wrap text in a text file at a specific column (e.g., column 80).**

```bash
fold -s -w 80 newfile.txt > wrapped.txt
```

---

**Q19. Extract the first column from a text file.**

```bash
awk '{print $1}' newfile.txt
# For CSV:
cut -d',' -f1 newfile.csv
```

---

**Q20. Extract the last column from a text file.**

```bash
awk '{print $NF}' newfile.txt
```

---

**Q21. Sort a text file based on the contents of a specific column (e.g., column 2).**

```bash
sort -k2 newfile.txt
```

---

**Q22. Remove empty lines from a text file.**

```bash
sed -i '/^$/d' newfile.txt
# or:
grep -v '^$' newfile.txt > nonempty.txt
```

---

**Q23. Merge multiple text files into one, inserting a separator between each file.**

```bash
for f in file1.txt file2.txt file3.txt; do
  cat "$f"
  echo "---"
done > merged.txt
```

---

**Q24. Split a large text file into smaller files (e.g., 100 lines each).**

```bash
split -l 100 largefile.txt part_
```

---

**Q25. Convert a text file from Unix to Windows format or vice versa.**

```bash
# Unix to Windows (add \r\n line endings):
unix2dos newfile.txt
# Windows to Unix (remove \r):
dos2unix newfile.txt
# Using sed if the utilities aren't available:
sed -i 's/$/\r/' newfile.txt       # Unix -> Windows
sed -i 's/\r//' newfile.txt        # Windows -> Unix
```

---

## Chapter 4: Networking and Web Operations

**Q1. Ping a website to check for network connectivity.**

```bash
ping -c 4 www.google.com
```

---

**Q2. Ping a specific IP address to check for network connectivity.**

```bash
ping -c 4 8.8.8.8
```

---

**Q3. Check the status of a network interface.**

```bash
ip link show eth0
# or:
ifconfig eth0
```

---

**Q4. Display the IP address and subnet mask of a network interface.**

```bash
ip addr show eth0
# or:
ifconfig eth0
```

---

**Q5. Display the default gateway for a network interface.**

```bash
ip route show default
# or:
route -n
```

---

**Q6. Display the DNS servers for a network interface.**

```bash
cat /etc/resolv.conf
# or:
systemd-resolve --status | grep "DNS Servers"
```

---

**Q7. Display the MAC address of a network interface.**

```bash
ip link show eth0 | grep ether
# or:
ifconfig eth0 | grep ether
```

---

**Q8. Display the routing table for a network.**

```bash
ip route
# or:
route -n
```

---

**Q9. Display the ARP cache for a network.**

```bash
arp -n
# or:
ip neigh
```

---

**Q10. Display network statistics for a network interface.**

```bash
ip -s link show eth0
# or:
netstat -i
```

---

**Q11. Display the current TCP connections and their state.**

```bash
ss -t
# or:
netstat -tn
```

---

**Q12. Display the current UDP connections and their state.**

```bash
ss -u
# or:
netstat -un
```

---

**Q13. Display listening ports and the associated process IDs.**

```bash
ss -tlnp
# or:
netstat -tlnp
```

---

**Q14. Use traceroute to determine the path between your machine and a remote host.**

```bash
traceroute www.google.com
```

---

**Q15. Use dig to perform a DNS query.**

```bash
dig www.google.com
```

---

**Q16. Use nslookup to perform a DNS query.**

```bash
nslookup www.google.com
```

---

**Q17. Use wget to download a file from the internet.**

```bash
wget https://example.com/file.txt
```

---

**Q18. Use curl to download a file from the internet.**

```bash
curl -O https://example.com/file.txt
# or save with a custom name:
curl -o myfile.txt https://example.com/file.txt
```

---

**Q19. Use ssh to connect to a remote host.**

```bash
ssh user@remote.example.com
```

---

**Q20. Use scp to transfer files between your machine and a remote host.**

```bash
# Local to remote:
scp file.txt user@remote.example.com:/path/to/destination/
# Remote to local:
scp user@remote.example.com:/path/to/file.txt ./
```

---

**Q21. Use sftp to transfer files between your machine and a remote host.**

```bash
sftp user@remote.example.com
# Then inside sftp prompt:
# put localfile.txt         (upload)
# get remotefile.txt        (download)
```

---

**Q22. Use rsync to transfer files between your machine and a remote host.**

```bash
rsync -avz /local/path/ user@remote.example.com:/remote/path/
```

---

**Q23. Use nc to check if a specific TCP port is open on a remote host.**

```bash
nc -zv remote.example.com 80
```

---

**Q24. Use nmap to scan a remote host for open ports and services.**

```bash
nmap remote.example.com
# For service/version detection:
nmap -sV remote.example.com
```

---

**Q25. Use telnet to connect to a remote host on a specific TCP port.**

```bash
telnet remote.example.com 80
```

---

## Chapter 5: Advanced Command Line Tools

**Q1. Use tar to create an archive file from a directory.**

```bash
tar -cvf archive.tar directory/
```

---

**Q2. Use tar to extract the contents of an archive file.**

```bash
tar -xvf archive.tar
```

---

**Q3. Use tar to add files to an existing archive file.**

```bash
tar -rvf archive.tar newfile.txt
```

---

**Q4. Use tar to remove files from an existing archive file.**

```bash
tar --delete -f archive.tar filetoremove.txt
```

---

**Q5. Use tar to compress an archive file (gzip).**

```bash
tar -czvf archive.tar.gz directory/
```

---

**Q6. Use tar to decompress an archive file.**

```bash
tar -xzvf archive.tar.gz
```

---

**Q7. Use awk to print specific fields from a text file.**

```bash
# Print columns 1 and 3
awk '{print $1, $3}' file.txt
```

---

**Q8. Use awk to calculate the sum of a column in a text file.**

```bash
# Sum column 2
awk '{sum += $2} END {print sum}' file.txt
```

---

**Q9. Use awk to calculate the average of a column in a text file.**

```bash
# Average of column 2
awk '{sum += $2; count++} END {print sum/count}' file.txt
```

---

**Q10. Use awk to count the number of lines in a text file.**

```bash
awk 'END {print NR}' file.txt
```

---

**Q11. Use awk to perform basic string manipulation.**

```bash
# Convert column 1 to uppercase
awk '{print toupper($1)}' file.txt
```

---

**Q12. Use awk to perform basic arithmetic operations.**

```bash
# Multiply column 1 by column 2
awk '{print $1 * $2}' file.txt
```

---

**Q13. Use awk to perform conditional processing.**

```bash
# Print lines where column 2 is greater than 100
awk '$2 > 100 {print}' file.txt
```

---

**Q14. Use awk to create a new text file from an existing text file.**

```bash
awk '{print $1, $3}' file.txt > newfile.txt
```

---

**Q15. Use grep to search for a specific word in a text file.**

```bash
grep "searchword" file.txt
```

---

**Q16. Use grep to search for a specific word in multiple files.**

```bash
grep "searchword" file1.txt file2.txt file3.txt
# or using a glob:
grep "searchword" *.txt
```

---

**Q17. Use grep to display only the matching lines from a text file.**

```bash
grep "searchword" file.txt
# (default behavior — only matching lines are shown)
```

---

**Q18. Use grep to display the line numbers of the matching lines from a text file.**

```bash
grep -n "searchword" file.txt
```

---

**Q19. Use grep to search for a word in a directory and its subdirectories.**

```bash
grep -r "searchword" /path/to/directory/
```

---

**Q20. Use grep to search for a word in a binary file.**

```bash
grep -a "searchword" binaryfile
```

---

**Q21. Use grep to perform a case-insensitive search.**

```bash
grep -i "searchword" file.txt
```

---

**Q22. Use grep to exclude specific lines from the search results.**

```bash
# Show lines that do NOT contain "excludeword"
grep -v "excludeword" file.txt
```

---

**Q23. Use grep to search for a word at the beginning or end of a line.**

```bash
# At the beginning:
grep "^word" file.txt
# At the end:
grep "word$" file.txt
```

---

**Q24. Use grep to search for a word with a specific number of characters (e.g., exactly 5).**

```bash
grep -w ".\{5\}" file.txt
# or using extended regex:
grep -Ew ".{5}" file.txt
```

---

**Q25. Use grep to search for a word that starts with a specific pattern and ends with another pattern.**

```bash
# Words starting with "pre" and ending with "ing"
grep -E "pre[a-z]*ing" file.txt
```

---

## Chapter 6: Scripting and Automation

**Q1. Write a shell script to display the current date and time.**

```bash
#!/bin/bash
date
```

---

**Q2. Write a shell script to display the current working directory.**

```bash
#!/bin/bash
pwd
```

---

**Q3. Write a shell script to list the contents of the current directory.**

```bash
#!/bin/bash
ls
```

---

**Q4. Write a shell script to list the files in the current directory with details.**

```bash
#!/bin/bash
ls -lh
```

---

**Q5. Write a shell script to change the current working directory.**

```bash
#!/bin/bash
TARGET_DIR="/path/to/directory"
cd "$TARGET_DIR" && echo "Now in: $(pwd)"
```

---

**Q6. Write a shell script to create a new directory.**

```bash
#!/bin/bash
mkdir -p new_directory
echo "Directory created."
```

---

**Q7. Write a shell script to delete a directory and its contents.**

```bash
#!/bin/bash
DIR="directory_to_delete"
rm -rf "$DIR"
echo "Deleted $DIR"
```

---

**Q8. Write a shell script to rename a file.**

```bash
#!/bin/bash
mv oldname.txt newname.txt
echo "Renamed oldname.txt to newname.txt"
```

---

**Q9. Write a shell script to move a file from one directory to another.**

```bash
#!/bin/bash
mv /path/to/source/file.txt /path/to/destination/
echo "File moved."
```

---

**Q10. Write a shell script to copy a file from one directory to another.**

```bash
#!/bin/bash
cp /path/to/source/file.txt /path/to/destination/
echo "File copied."
```

---

**Q11. Write a shell script to display the contents of a file.**

```bash
#!/bin/bash
cat file.txt
```

---

**Q12. Write a shell script to find the size of a file.**

```bash
#!/bin/bash
FILE="file.txt"
du -h "$FILE"
```

---

**Q13. Write a shell script to find the largest file in a directory.**

```bash
#!/bin/bash
find . -type f -printf '%s %p\n' | sort -rn | head -1
```

---

**Q14. Write a shell script to find the oldest file in a directory.**

```bash
#!/bin/bash
find . -type f -printf '%T+ %p\n' | sort | head -1
```

---

**Q15. Write a shell script to find the newest file in a directory.**

```bash
#!/bin/bash
find . -type f -printf '%T+ %p\n' | sort -r | head -1
```

---

**Q16. Write a shell script to search for a word in a file.**

```bash
#!/bin/bash
FILE="file.txt"
WORD="searchword"
grep "$WORD" "$FILE"
```

---

**Q17. Write a shell script to count the number of lines in a file.**

```bash
#!/bin/bash
FILE="file.txt"
wc -l < "$FILE"
```

---

**Q18. Write a shell script to display the first N lines of a file.**

```bash
#!/bin/bash
FILE="file.txt"
N=5
head -n "$N" "$FILE"
```

---

**Q19. Write a shell script to display the last N lines of a file.**

```bash
#!/bin/bash
FILE="file.txt"
N=5
tail -n "$N" "$FILE"
```

---

**Q20. Write a shell script to display every Nth line of a file (e.g., every 3rd line).**

```bash
#!/bin/bash
FILE="file.txt"
N=3
awk "NR % $N == 0" "$FILE"
```

---

**Q21. Write a shell script to sort the contents of a file.**

```bash
#!/bin/bash
FILE="file.txt"
sort "$FILE"
```

---

**Q22. Write a shell script to find the average of a set of numbers.**

```bash
#!/bin/bash
numbers=(10 20 30 40 50)
sum=0
for n in "${numbers[@]}"; do
  sum=$((sum + n))
done
echo "Average: $((sum / ${#numbers[@]}))"
```

---

**Q23. Write a shell script to find the sum of a set of numbers.**

```bash
#!/bin/bash
numbers=(10 20 30 40 50)
sum=0
for n in "${numbers[@]}"; do
  sum=$((sum + n))
done
echo "Sum: $sum"
```

---

**Q24. Write a shell script to perform basic arithmetic operations.**

```bash
#!/bin/bash
A=10
B=3
echo "Add:      $((A + B))"
echo "Subtract: $((A - B))"
echo "Multiply: $((A * B))"
echo "Divide:   $((A / B))"
echo "Modulus:  $((A % B))"
```

---

**Q25. Write a shell script to perform conditional processing based on user input.**

```bash
#!/bin/bash
echo "Enter a number:"
read num
if [ "$num" -gt 0 ]; then
  echo "Positive"
elif [ "$num" -lt 0 ]; then
  echo "Negative"
else
  echo "Zero"
fi
```

---

## Chapter 7: Process Management

**Q1. List all currently running processes.**

```bash
ps aux
```

---

**Q2. Display a real-time view of running processes sorted by CPU usage.**

```bash
top
# or the more user-friendly alternative:
htop
```

---

**Q3. Find the PID of a process by name.**

```bash
pgrep nginx
# or:
ps aux | grep nginx
```

---

**Q4. Kill a process by its PID.**

```bash
kill 1234
# Force kill if unresponsive:
kill -9 1234
```

---

**Q5. Kill all processes matching a name.**

```bash
killall nginx
# or:
pkill nginx
```

---

**Q6. Run a command in the background.**

```bash
long_running_command &
```

---

**Q7. List background jobs in the current shell session.**

```bash
jobs
```

---

**Q8. Bring a background job to the foreground.**

```bash
fg %1
```

---

**Q9. Send a foreground process to the background.**

```bash
# First suspend it with Ctrl+Z, then:
bg %1
```

---

**Q10. Run a command that keeps running after you log out.**

```bash
nohup long_running_command &
# Output goes to nohup.out by default
```

---

**Q11. Run a process with lower priority (nice value 10).**

```bash
nice -n 10 my_command
```

---

**Q12. Change the priority of an already-running process.**

```bash
renice -n 5 -p 1234
```

---

**Q13. List all open files by a specific process.**

```bash
lsof -p 1234
```

---

**Q14. List which process is using a specific port.**

```bash
lsof -i :8080
# or:
ss -tlnp | grep 8080
```

---

**Q15. Show a process tree to visualise parent-child relationships.**

```bash
pstree
# With PIDs:
pstree -p
```

---

## Chapter 8: Performance Monitoring & Disk Usage

**Q1. Check how much disk space is used and free on all mounted filesystems.**

```bash
df -h
```

---

**Q2. Find the total size of a directory.**

```bash
du -sh /path/to/directory
```

---

**Q3. List the top 10 largest directories under the current directory.**

```bash
du -h --max-depth=1 | sort -rh | head -10
```

---

**Q4. Display the amount of free and used RAM.**

```bash
free -h
```

---

**Q5. Check system uptime and load averages.**

```bash
uptime
```

---

**Q6. Display virtual memory statistics (CPU, memory, I/O).**

```bash
vmstat 1 5
# Reports every 1 second, 5 times
```

---

**Q7. Display disk I/O statistics.**

```bash
iostat -xz 1
```

---

**Q8. Collect and report system activity (CPU, memory over time).**

```bash
sar -u 1 5
# CPU usage every 1 second, 5 times
```

---

**Q9. Read kernel and boot messages.**

```bash
dmesg | tail -50
# Human-readable timestamps:
dmesg -T | tail -50
```

---

**Q10. Watch a command's output refresh every 2 seconds.**

```bash
watch -n 2 df -h
```

---

## Chapter 9: Package Management

**Q1. Update the package index (Debian/Ubuntu).**

```bash
sudo apt update
```

---

**Q2. Upgrade all installed packages (Debian/Ubuntu).**

```bash
sudo apt upgrade -y
```

---

**Q3. Install a package (Debian/Ubuntu).**

```bash
sudo apt install nginx -y
```

---

**Q4. Remove a package and its config files (Debian/Ubuntu).**

```bash
sudo apt purge nginx -y
```

---

**Q5. Search for a package (Debian/Ubuntu).**

```bash
apt search nginx
```

---

**Q6. Install a package (RHEL/CentOS/Fedora with dnf).**

```bash
sudo dnf install nginx -y
```

---

**Q7. Remove a package (RHEL/CentOS/Fedora with dnf).**

```bash
sudo dnf remove nginx -y
```

---

**Q8. List all installed packages.**

```bash
# Debian/Ubuntu:
dpkg -l
# RHEL/Fedora:
rpm -qa
```

---

**Q9. Install a snap package.**

```bash
sudo snap install spotify
```

---

**Q10. Check which package provides a specific file.**

```bash
# Debian/Ubuntu:
dpkg -S /usr/bin/curl
# RHEL/Fedora:
rpm -qf /usr/bin/curl
```

---

## Chapter 10: Systemd and Service Management

**Q1. Check the status of a service.**

```bash
systemctl status nginx
```

---

**Q2. Start a service.**

```bash
sudo systemctl start nginx
```

---

**Q3. Stop a service.**

```bash
sudo systemctl stop nginx
```

---

**Q4. Restart a service.**

```bash
sudo systemctl restart nginx
```

---

**Q5. Reload a service's configuration without restarting it.**

```bash
sudo systemctl reload nginx
```

---

**Q6. Enable a service to start automatically at boot.**

```bash
sudo systemctl enable nginx
```

---

**Q7. Disable a service from starting at boot.**

```bash
sudo systemctl disable nginx
```

---

**Q8. List all running services.**

```bash
systemctl list-units --type=service --state=running
```

---

**Q9. View the journal logs for a specific service.**

```bash
journalctl -u nginx
# Follow live:
journalctl -u nginx -f
```

---

**Q10. View the last 100 lines of system journal logs.**

```bash
journalctl -n 100
```

---

**Q11. View logs since the last boot.**

```bash
journalctl -b
```

---

**Q12. Filter journal logs by time range.**

```bash
journalctl --since "2024-01-01 00:00:00" --until "2024-01-02 00:00:00"
```

---

## Chapter 11: User and Permission Management

**Q1. Create a new user.**

```bash
sudo useradd -m -s /bin/bash newuser
```

---

**Q2. Set or change a user's password.**

```bash
sudo passwd newuser
```

---

**Q3. Add a user to a supplementary group.**

```bash
sudo usermod -aG sudo newuser
```

---

**Q4. Delete a user and their home directory.**

```bash
sudo userdel -r newuser
```

---

**Q5. Display the current user's UID, GID, and groups.**

```bash
id
```

---

**Q6. Switch to another user.**

```bash
su - newuser
```

---

**Q7. Run a command as root using sudo.**

```bash
sudo apt update
```

---

**Q8. Display the default permissions mask for new files.**

```bash
umask
```

---

**Q9. Set a restrictive umask so new files are only readable by the owner.**

```bash
umask 077
```

---

**Q10. Recursively change ownership of a directory.**

```bash
sudo chown -R newuser:newuser /path/to/directory
```

---

## Chapter 12: Archiving and Compression

**Q1. Compress a file with gzip.**

```bash
gzip file.txt
# Produces file.txt.gz
```

---

**Q2. Decompress a gzip file.**

```bash
gunzip file.txt.gz
```

---

**Q3. Compress a file with gzip while keeping the original.**

```bash
gzip -k file.txt
```

---

**Q4. Create a zip archive of a directory.**

```bash
zip -r archive.zip directory/
```

---

**Q5. Extract a zip archive.**

```bash
unzip archive.zip
```

---

**Q6. Compress a file with xz (higher compression ratio than gzip).**

```bash
xz file.txt
# Produces file.txt.xz
```

---

**Q7. Decompress an xz file.**

```bash
xz -d file.txt.xz
```

---

**Q8. Create a compressed tar archive using bzip2.**

```bash
tar -cjvf archive.tar.bz2 directory/
```

---

**Q9. List the contents of any archive without extracting.**

```bash
# tar:
tar -tvf archive.tar.gz
# zip:
unzip -l archive.zip
```

---

**Q10. Extract a tar.gz archive to a specific directory.**

```bash
tar -xzvf archive.tar.gz -C /path/to/destination/
```

---

## Chapter 13: Text Processing Extras (cut, tr, jq)

**Q1. Extract the second field from a colon-delimited file.**

```bash
cut -d':' -f2 /etc/passwd
```

---

**Q2. Extract characters 1 through 10 from each line.**

```bash
cut -c1-10 file.txt
```

---

**Q3. Convert lowercase letters to uppercase using tr.**

```bash
tr 'a-z' 'A-Z' < file.txt
```

---

**Q4. Delete all digits from a file using tr.**

```bash
tr -d '0-9' < file.txt
```

---

**Q5. Squeeze multiple consecutive spaces into a single space.**

```bash
tr -s ' ' < file.txt
```

---

**Q6. Parse a JSON file and extract a specific field with jq.**

```bash
# Given data.json: {"name": "Alice", "age": 30}
jq '.name' data.json
```

---

**Q7. Extract all values from a JSON array with jq.**

```bash
# Given data.json: [{"id":1},{"id":2}]
jq '.[].id' data.json
```

---

**Q8. Filter a JSON array by a condition with jq.**

```bash
# Print entries where age > 25
jq '.[] | select(.age > 25)' data.json
```

---

**Q9. Pretty-print a minified JSON string.**

```bash
echo '{"name":"Alice","age":30}' | jq '.'
```

---

**Q10. Count words, lines, and characters in a file.**

```bash
wc file.txt
# Just lines:  wc -l file.txt
# Just words:  wc -w file.txt
# Just chars:  wc -c file.txt
```

---

## Chapter 14: Firewall Management

**Q1. Check the current firewall status (firewalld).**

```bash
sudo firewall-cmd --state
```

---

**Q2. List all currently active firewall rules (firewalld).**

```bash
sudo firewall-cmd --list-all
```

---

**Q3. Allow a service through the firewall permanently (firewalld).**

```bash
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload
```

---

**Q4. Open a specific port through the firewall (firewalld).**

```bash
sudo firewall-cmd --permanent --add-port=8080/tcp
sudo firewall-cmd --reload
```

---

**Q5. Remove a port rule (firewalld).**

```bash
sudo firewall-cmd --permanent --remove-port=8080/tcp
sudo firewall-cmd --reload
```

---

**Q6. List all iptables rules.**

```bash
sudo iptables -L -n -v
```

---

**Q7. Block incoming traffic from a specific IP with iptables.**

```bash
sudo iptables -A INPUT -s 192.168.1.100 -j DROP
```

---

**Q8. Allow incoming traffic on port 443 with iptables.**

```bash
sudo iptables -A INPUT -p tcp --dport 443 -j ACCEPT
```

---

## Chapter 15: Environment Variables and Configuration

**Q1. Print the value of an environment variable.**

```bash
echo $HOME
# or:
printenv HOME
```

---

**Q2. List all environment variables.**

```bash
env
# or:
printenv
```

---

**Q3. Set a temporary environment variable for the current session.**

```bash
export MY_VAR="hello"
echo $MY_VAR
```

---

**Q4. Make an environment variable persist across sessions.**

```bash
echo 'export MY_VAR="hello"' >> ~/.bashrc
source ~/.bashrc
```

---

**Q5. Source a file to load its variables into the current shell.**

```bash
source ~/.bashrc
# equivalent shorthand:
. ~/.bashrc
```

---

**Q6. Pass an environment variable to a single command only.**

```bash
MY_VAR="hello" my_command
```

---

**Q7. Unset an environment variable.**

```bash
unset MY_VAR
```

---

## Chapter 16: Advanced Bash Scripting

**Q1. Use `set -euo pipefail` to make a script fail safely.**

```bash
#!/bin/bash
set -euo pipefail
# -e  exit on any error
# -u  treat unset variables as errors
# -o pipefail  catch errors inside pipes
echo "This is a safe script"
```

---

**Q2. Write a function in a shell script.**

```bash
#!/bin/bash
greet() {
  local name="$1"
  echo "Hello, $name!"
}
greet "World"
```

---

**Q3. Use a here document to pass multi-line input to a command.**

```bash
cat <<EOF
Line one
Line two
Line three
EOF
```

---

**Q4. Use a here document to write a multi-line file.**

```bash
cat <<EOF > config.txt
host=localhost
port=5432
db=mydb
EOF
```

---

**Q5. Check a command's exit code and handle failure.**

```bash
#!/bin/bash
if ! cp source.txt dest.txt; then
  echo "Copy failed" >&2
  exit 1
fi
```

---

**Q6. Loop over files matching a pattern.**

```bash
#!/bin/bash
for f in *.log; do
  echo "Processing $f"
  gzip "$f"
done
```

---

**Q7. Use a while loop to read a file line by line.**

```bash
#!/bin/bash
while IFS= read -r line; do
  echo "Line: $line"
done < file.txt
```

---

**Q8. Schedule a script to run every day at 2 AM using cron.**

```bash
# Run: crontab -e  then add:
0 2 * * * /home/user/backup.sh >> /var/log/backup.log 2>&1
```

---

**Q9. Use xargs to pass a list of files to a command.**

```bash
find . -name "*.log" | xargs rm -f
```

---

**Q10. Use tee to write output to both the terminal and a file simultaneously.**

```bash
ls -lh | tee output.txt
```

---

## Chapter 17: Docker and Containers

**Q1. Build a Docker image from a Dockerfile.**

```bash
docker build -t myapp:latest .
```

---

**Q2. Run a container from an image.**

```bash
docker run -d -p 8080:80 --name mycontainer myapp:latest
```

---

**Q3. List running containers.**

```bash
docker ps
# All containers including stopped:
docker ps -a
```

---

**Q4. Stop and remove a container.**

```bash
docker stop mycontainer
docker rm mycontainer
```

---

**Q5. View logs from a running container.**

```bash
docker logs mycontainer
# Follow live:
docker logs -f mycontainer
```

---

**Q6. Execute a command inside a running container.**

```bash
docker exec -it mycontainer bash
```

---

**Q7. Inspect details of a container (IP, mounts, env vars, etc.).**

```bash
docker inspect mycontainer
```

---

**Q8. Pull an image from Docker Hub.**

```bash
docker pull nginx:latest
```

---

**Q9. Remove unused containers, images, networks, and volumes.**

```bash
docker system prune -af
```

---

**Q10. Start services defined in a docker-compose.yml file.**

```bash
docker compose up -d
```

---

**Q11. Stop and remove services defined in docker-compose.yml.**

```bash
docker compose down
```

---

**Q12. View logs for a specific service in docker compose.**

```bash
docker compose logs -f web
```

---

## Chapter 18: Kubernetes (kubectl)

**Q1. List all pods in the current namespace.**

```bash
kubectl get pods
```

---

**Q2. List pods in all namespaces.**

```bash
kubectl get pods -A
```

---

**Q3. Describe a pod to see its events and configuration.**

```bash
kubectl describe pod my-pod
```

---

**Q4. View logs from a pod.**

```bash
kubectl logs my-pod
# Follow live:
kubectl logs -f my-pod
```

---

**Q5. Execute a command inside a running pod.**

```bash
kubectl exec -it my-pod -- bash
```

---

**Q6. Apply a Kubernetes manifest file.**

```bash
kubectl apply -f deployment.yaml
```

---

**Q7. Scale a deployment to 3 replicas.**

```bash
kubectl scale deployment my-deployment --replicas=3
```

---

**Q8. Update the image of a deployment.**

```bash
kubectl set image deployment/my-deployment mycontainer=myapp:v2
```

---

**Q9. Check the rollout status of a deployment.**

```bash
kubectl rollout status deployment/my-deployment
```

---

**Q10. Roll back a deployment to the previous version.**

```bash
kubectl rollout undo deployment/my-deployment
```

---

**Q11. Forward a local port to a pod port.**

```bash
kubectl port-forward pod/my-pod 8080:80
```

---

**Q12. Display CPU and memory usage for pods.**

```bash
kubectl top pods
```

---

**Q13. Delete a resource.**

```bash
kubectl delete pod my-pod
kubectl delete -f deployment.yaml
```

---

## Chapter 19: Cloud CLI Tools

**Q1. List all S3 buckets (AWS).**

```bash
aws s3 ls
```

---

**Q2. Copy a file to an S3 bucket (AWS).**

```bash
aws s3 cp myfile.txt s3://my-bucket/
```

---

**Q3. Sync a local directory to S3 (AWS).**

```bash
aws s3 sync ./local-dir s3://my-bucket/remote-dir/
```

---

**Q4. List EC2 instances (AWS).**

```bash
aws ec2 describe-instances --query 'Reservations[*].Instances[*].[InstanceId,State.Name,PublicIpAddress]' --output table
```

---

**Q5. List all resource groups (Azure).**

```bash
az group list --output table
```

---

**Q6. List all virtual machines (Azure).**

```bash
az vm list --output table
```

---

**Q7. Start a virtual machine (Azure).**

```bash
az vm start --resource-group myResourceGroup --name myVM
```

---

**Q8. List all GCP compute instances (gcloud).**

```bash
gcloud compute instances list
```

---

**Q9. SSH into a GCP compute instance (gcloud).**

```bash
gcloud compute ssh my-instance --zone us-central1-a
```

---

**Q10. List GCP storage buckets.**

```bash
gcloud storage buckets list
```

---

## Chapter 20: Miscellaneous Power Commands

**Q1. Start a new tmux session.**

```bash
tmux new -s mysession
```

---

**Q2. Detach from a tmux session (keeps it running).**

```bash
# Press Ctrl+B, then D
```

---

**Q3. Re-attach to an existing tmux session.**

```bash
tmux attach -t mysession
```

---

**Q4. List all tmux sessions.**

```bash
tmux ls
```

---

**Q5. Create a new screen session.**

```bash
screen -S mysession
```

---

**Q6. Detach from a screen session.**

```bash
# Press Ctrl+A, then D
```

---

**Q7. Re-attach to a screen session.**

```bash
screen -r mysession
```

---

**Q8. View command history.**

```bash
history
# Search history interactively:
# Press Ctrl+R and type a keyword
```

---

**Q9. Re-run the last command.**

```bash
!!
```

---

**Q10. Use xargs to delete files found by find.**

```bash
find . -name "*.tmp" | xargs rm -f
```

---

**Q11. Use xargs to run a command on each line of input with parallelism.**

```bash
cat urls.txt | xargs -P 4 -I{} curl -O {}
```

---

**Q12. Encode a string to base64.**

```bash
echo -n "hello" | base64
```

---

**Q13. Decode a base64 string.**

```bash
echo "aGVsbG8=" | base64 -d
```

---

**Q14. Generate a self-signed TLS certificate with openssl.**

```bash
openssl req -x509 -newkey rsa:4096 -keyout key.pem -out cert.pem -days 365 -nodes
```

---

**Q15. Inspect a TLS certificate.**

```bash
openssl x509 -in cert.pem -text -noout
```

---

**Q16. Trace system calls made by a process.**

```bash
strace -p 1234
# Trace a command from start:
strace ls -l
```

---

**Q17. Show filesystem inode usage (useful when "disk full" but du shows space).**

```bash
df -i
```

---

**Q18. Create a hard link and a symbolic link.**

```bash
# Hard link:
ln file.txt hardlink.txt
# Symbolic (soft) link:
ln -s /path/to/file.txt symlink.txt
```

---

**Q19. Display detailed metadata about a file (permissions, inode, timestamps).**

```bash
stat file.txt
```

---

**Q20. Use tee to append output to a log file while also printing to stdout.**

```bash
my_command | tee -a app.log
```
