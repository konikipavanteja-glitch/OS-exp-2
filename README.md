File Permissions, Process Commands and Shell Scripting
Tasks:
1.	Inspect and change file permissions and ownership using ls -l, chmod (symbolic and octal), chown and umask, and explain the effect on read, write and execute access.

Aim: To inspect and modify file permissions and ownership using ls -l, chmod (symbolic and octal), chown and umask, and understand their effect on read, write and execute access.

1. Introduction to Linux File Permissions
Linux is a multi-user operating system. File permissions provide security by controlling which users can read, modify or execute files and directories.
Linux divides users into three categories.
Category	Symbol	Description
User/Owner	u	The user who owns the file.
Group	g	Users belonging to the file's associated group.
Others	o	All other users.
All	a	User, group and others combined.

Types of File Permissions
Permission	Symbol	Octal Value	Effect on File	Effect on Directory
Read	r	4	View file contents.	List directory entries.
Write	w	2	Modify file contents.	Create, delete or rename entries, generally with execute permission.
Execute	x	1	Execute the file as a program or script.	Enter or traverse the directory.
No permission	-	0	Access is not granted by that permission.	Access is not granted by that permission.

            
                 2. File Permission Commands
S.No.	Command	Main Purpose	Syntax
1	ls -l	Displays detailed file information, including permissions and ownership.	ls -l [filename]
2	chmod (Symbolic)	Changes permissions using letters and symbols.	chmod [category][operator][permission] filename
3	chmod (Octal)	Changes permissions using numerical values.	chmod octal_value filename
4	chown	Changes the owner or group of a file or directory.	chown owner:group filename
5	umask	Controls default permissions for newly created files and directories.	umask [mask_value]


Create a Directory for the Practical Session
Open the Ubuntu terminal in VS Code and execute:

cd ~
mkdir -p OSLab/Session03
cd OSLab/Session03

Create a sample file:
echo "Welcome to Operating Systems Lab" > file1.txt

Syntax: ls -l [filename]

Example: ls -l file1.txt

Sample Output:
-rw-r--r-- 1 husna husna 33 Nov 24 19:30 file1.txt


Field	Value	Description
File type	-	Regular file
Owner permissions	rw-	Read and write
Group permissions	r--	Read only
Others permissions	r--	Read only
Hard link count	1	Number of hard links
Owner	husna	File owner's username
Group	husna	Associated group
File size	33	Size in bytes
Modification date	Nov 24 19:30	Last modification date and time
Filename	file1.txt	Name of the file

chmod – Change File Permissions
Description: The chmod command stands for Change Mode. It is used to modify the read, write and execute permissions of files and directories.
There are two methods to change permissions:
•	Symbolic method (using letters and symbols)
•	Octal method (using numbers)

A. Symbolic Method
Syntax:
chmod [category][operator][permission] filename
Category	Operator	Permission
u – User	+ Add permission	r – Read
g – Group	- Remove permission	w – Write
o – Others	= Assign exact permissions	x – Execute
a – All		

Examples
Command	Description
chmod u+x file1.txt	Adds execute permission to the owner.
chmod u-w file1.txt	Removes write permission from the owner.
chmod g+w file1.txt	Adds write permission to the group.
chmod o-r file1.txt	Removes read permission from others.
chmod a+x file1.txt	Adds execute permission to everyone.
chmod a-w file1.txt	Removes write permission from everyone.
chmod u=rwx file1.txt	Assigns all permissions to the owner.
chmod g=rx file1.txt	Assigns read and execute permissions to the group.
chmod o= file1.txt	Removes all permissions from others.
chmod u=rw,g=r,o=r file1.txt	Assigns specific permissions to all categories.

Practical Execution
Step 1: Set initial permissions.
chmod 644 file1.txt
ls -l file1.txt

Output:
-rw-r--r--

Step 2: Add execute permission to the owner.
chmod u+x file1.txt
ls -l file1.txt

Output:
-rwxr--r--

Step 3: Add write permission to the group.
chmod g+w file1.txt
ls -l file1.txt

Output:
-rwxrw-r--
Step 4: Remove read permission from others.
chmod o-r file1.txt
ls -l file1.txt

Output:
-rwxrw----

B. Octal Method (Numerical Method)
In the octal method, each permission is represented using a numerical value.
Permission	Symbol	Value
Read	r	4
Write	w	2
Execute	x	1
No permission	-	0

The permissions are calculated by adding their corresponding values.
Octal Value	Calculation	Permission	Meaning
0	0	---	No permission
1	1	--x	Execute only
2	2	-w-	Write only
3	2 + 1	-wx	Write and execute
4	4	r--	Read only
5	4 + 1	r-x	Read and execute
6	4 + 2	rw-	Read and write
7	4 + 2 + 1	rwx	Read, write and execute

Syntax:
chmod octal_value filename

 
Common Octal Permissions
Command	Owner	Group	Others	Permission Output
chmod 777 file1.txt	Read, Write, Execute	Read, Write, Execute	Read, Write, Execute	-rwxrwxrwx
chmod 755 file1.txt	Read, Write, Execute	Read, Execute	Read, Execute	-rwxr-xr-x
chmod 754 file1.txt	Read, Write, Execute	Read, Execute	Read	-rwxr-xr--
chmod 644 file1.txt	Read, Write	Read	Read	-rw-r--r--
chmod 600 file1.txt	Read, Write	None	None	-rw-------
chmod 700 file1.txt	Read, Write, Execute	None	None	-rwx------
chmod 444 file1.txt	Read	Read	Read	-r--r--r--
chmod 000 file1.txt	None	None	None	----------



Effect of Read, Write and Execute Permissions

A. Read Permission (r)
Remove read permission from the owner.
chmod 200 file1.txt
cat file1.txt

Output:
cat: file1.txt: Permission denied
Restore read permission:
chmod u+r file1.txt
cat file1.txt

Output:
Welcome to Operating Systems Lab

B. Write Permission (w)
Assign read-only permission.
chmod 444 file1.txt
echo "New Line" >> file1.txt

Output:
bash: file1.txt: Permission denied
Restore write permission to the owner:
chmod u+w file1.txt
echo "New Line" >> file1.txt
cat file1.txt
Output:
Welcome to Operating Systems Lab
New Line

C. Execute Permission (x)
Create a simple shell script.
echo -e '#!/bin/bash\necho "Welcome to OS Lab"' > hello.sh
Remove execute permission:
chmod 644 hello.sh
./hello.sh

Output:
bash: ./hello.sh: Permission denied
Add execute permission:
chmod u+x hello.sh
./hello.sh

Output:
Welcome to OS Lab

Explanation: Execute permission allows the shell script to be executed directly using ./hello.sh.
These permission-denied demonstrations should be performed as a normal user, without sudo.

chown – Change File Ownership
Description: The chown command stands for Change Owner. It is used to change the owner and group associated with a file or directory.
Syntax:
chown [options] owner:group filename

Examples
Command	Description
sudo chown root file1.txt	Changes the owner to root.
sudo chown root:root file1.txt	Changes both owner and group to root.
sudo chown :root file1.txt	Changes only the group to root.
sudo chown $USER file1.txt	Changes the owner to the current user.
sudo chown $USER:$(id -gn) file1.txt	Changes owner and group to the current user and primary group.
sudo chown -R root:root Test	Changes ownership of a directory and its contents recursively.
Practical Execution
Step 1: Check current ownership.
ls -l file1.txt

Sample Output:
-rw-r--r-- 1 husna husna 42 Nov 24 19:30 file1.txt
Step 2: Change the owner and group to root.
sudo chown root:root file1.txt
ls -l file1.txt
Output:
-rw-r--r-- 1 root root 42 Nov 24 19:30 file1.txt
Step 3: Restore the original user's ownership.
sudo chown $USER:$(id -gn) file1.txt
ls -l file1.txt

Output:
-rw-r--r-- 1 husna husna 42 Nov 24 19:30 file1.txt

Additional Commands
Command	Purpose
whoami	Displays the current effective username.
id	Displays user ID, group ID and group membership.
id -gn	Displays the current primary group name.
groups	Displays the groups to which the user belongs.
echo $USER	Displays the username variable.
Note: Changing file ownership generally requires administrator privileges. Therefore, sudo is used.

8. umask – Default File Permissions
Description: The umask command stands for User File Creation Mask. It determines which permission bits are removed when new files and directories are created.
Syntax:
umask [mask_value]

Default Base Permissions
Type	Base Permission	Symbolic Representation
File	666	rw-rw-rw-
Directory	777	rwxrwxrwx
Regular text files are normally created without execute permission.

Check Current Umask
umask

Sample Output:
0022
To display the mask in symbolic form:
umask -S

Output:
u=rwx,g=rx,o=rx

Common Umask Values
Umask	New File Permission	New Directory Permission
000	666 (rw-rw-rw-)	777 (rwxrwxrwx)
002	664 (rw-rw-r--)	775 (rwxrwxr-x)
022	644 (rw-r--r--)	755 (rwxr-xr-x)
027	640 (rw-r-----)	750 (rwxr-x---)
077	600 (rw-------)	700 (rwx------)
Practical Execution
Step 1: Save the original umask value.
original_umask=$(umask)

Step 2: Set umask to 022.
umask 022
touch sample1.txt
mkdir Folder1
ls -ld sample1.txt Folder1

Sample Output:
drwxr-xr-x 2 husna husna 4096 Nov 24 19:30 Folder1
-rw-r--r-- 1 husna husna    0 Nov 24 19:30 sample1.txt

Step 3: Set umask to 077.
umask 077
touch sample2.txt
mkdir Folder2
ls -ld sample2.txt Folder2

Sample Output:
drwx------ 2 husna husna 4096 Nov 24 19:30 Folder2
-rw------- 1 husna husna    0 Nov 24 19:30 sample2.txt

Step 4: Restore the original umask.
umask "$original_umask"

Note: The umask command affects newly created files and directories only. It does not change the permissions of existing files. Use new filenames when repeating this experiment.

9. Difference Between chmod, chown and umask
Feature	chmod	chown	umask
Full form	Change Mode	Change Owner	User File Creation Mask
Purpose	Changes permissions	Changes ownership	Controls default permissions
Existing files	Yes	Yes	No
Newly created files	No automatic effect	No automatic effect	Yes
Administrator privileges	Usually not required for the owner	Generally required to change owner	Not required
Example	chmod 755 file1.txt	sudo chown root file1.txt	umask 022






Complete Practical Execution
Execute the following commands one by one in the Ubuntu terminal in VS Code.

# Create practical directory
cd ~
mkdir -p OSLab/Session03
cd OSLab/Session03

# Create a file
echo "Welcome to Operating Systems Lab" > file1.txt

# Inspect file permissions
ls -l file1.txt

# Symbolic permissions
chmod 644 file1.txt
chmod u+x file1.txt
ls -l file1.txt

chmod g+w file1.txt
ls -l file1.txt

chmod o-r file1.txt
ls -l file1.txt

# Octal permissions
chmod 755 file1.txt
ls -l file1.txt

chmod 644 file1.txt
ls -l file1.txt

chmod 600 file1.txt
ls -l file1.txt

# Test read permission
chmod 200 file1.txt
cat file1.txt

chmod u+r file1.txt
cat file1.txt

# Test write permission
chmod 444 file1.txt
echo "New Line" >> file1.txt

chmod u+w file1.txt
echo "New Line" >> file1.txt
cat file1.txt

# Test execute permission
echo -e '#!/bin/bash\necho "Welcome to OS Lab"' > hello.sh

chmod 644 hello.sh
./hello.sh

chmod u+x hello.sh
./hello.sh

# Check ownership
whoami
id
ls -l file1.txt

# Change ownership
sudo chown root:root file1.txt
ls -l file1.txt

# Restore ownership
sudo chown $USER:$(id -gn) file1.txt
ls -l file1.txt

# Check and save default permissions
umask
original_umask=$(umask)

# Change umask
umask 022
touch sample1.txt
mkdir Folder1
ls -ld sample1.txt Folder1

umask 077
touch sample2.txt
mkdir Folder2
ls -ld sample2.txt Folder2

# Restore original umask
umask "$original_umask"

Result
Thus, Linux file permissions and ownership were studied using ls -l, chmod, chown and umask. The effects of read, write and execute permissions were demonstrated using symbolic and octal methods in the Ubuntu terminal.

Note: No Python programming is required for this task. All commands are intended for Ubuntu WSL in VS Code. The outputs shown are illustrative and may vary depending on the system, username and existing permissions.

2.	Monitor and control processes using ps, top, kill, jobs, bg and fg, and write a shell script that uses variables, conditions and loops to automate a file-management
Aim: To monitor and control processes using Linux commands and automate file management using a shell script with variables, conditions and loops.
Software: Ubuntu WSL Terminal in VS Code.

1. Process Management Commands
Command	Description	Syntax	Example
ps	Displays active processes.	ps [options]	ps -ef
top	Monitors processes, CPU and memory usage in real time.	top [options]	top
kill	Sends a signal to terminate or control a process.	kill PID	kill 2500
jobs	Displays running and suspended jobs in the current shell.	jobs [options]	jobs -l
bg	Resumes a suspended job in the background.	bg %job_id	bg %1
fg	Brings a job to the foreground.	fg %job_id	fg %1

2. Practical Execution
A. ps – Display Processes
ps
ps -e
ps -ef
ps aux

•	ps: Displays current terminal processes.
•	ps -e: Displays all processes.
•	ps -ef: Displays detailed process information.
•	ps aux: Displays processes with CPU and memory usage.

B. top – Monitor Processes

Key	Purpose
q	Exit
P	Sort by CPU usage
M	Sort by memory usage
k	Send a signal to a process

C. kill – Terminate a Process
Create a background process:
sleep 300 &

Sample output:
[1] 2500

Here, 1 is the Job ID and 2500 is the PID.

ps
kill 2500
ps
Use the actual PID displayed in your terminal.

D. jobs, bg and fg
Execute:
sleep 300
Press Ctrl + Z to suspend the process.
jobs

Output:
[1]+ Stopped    sleep 300
Resume the process in the background:
bg %1
jobs

Output:
[1]+ Running    sleep 300 &
Bring the process to the foreground:
fg %1
Press Ctrl + C to terminate the process.
Use the actual Job ID displayed by jobs.

Important Shortcuts
Symbol / Shortcut	Purpose
&	Starts a background process.
Ctrl + Z	Suspends a foreground process.
Ctrl + C	Interrupts a foreground process.
$!	Returns the PID of the last background process.
$$	Returns the current shell PID.

3. Shell Scripting
A shell script is a collection of Linux commands stored in a file to automate tasks.
Component	Syntax / Example
Interpreter	#!/bin/bash
Variable	name="Student"
Access variable	echo "$name"
Condition	if [ condition ]
For loop	for i in 1 2 3
File existence	[ -f "$file" ]
Directory existence	[ -d "$dir" ]

4. Shell Script to Automate File Management
Task: Automatically create a backup directory and copy all .txt files into it using variables, conditions and loops.

Step 1: Create sample files
mkdir -p Source
touch Source/file1.txt
touch Source/file2.txt
touch Source/file3.txt
touch Source/file4.csv

Step 2: Create a shell script
code file_management.sh

Step 3: Write the program
#!/bin/bash

source="Source"
backup="Backup"
count=0

if [ ! -d "$backup" ]
then
    mkdir "$backup"
    echo "Backup directory created"
fi

for file in "$source"/*.txt
do
    if [ -f "$file" ]
    then
        if cp "$file" "$backup/"
        then
            echo "Copied: $file"
            count=$((count+1))
        fi
    fi
done

echo "Total files copied: $count"
Save the file using Ctrl + S.

Step 4: Execute the script
chmod +x file_management.sh
./file_management.sh

Step 5: Expected Output
Backup directory created
Copied: Source/file1.txt
Copied: Source/file2.txt
Copied: Source/file3.txt
Total files copied: 3

Step 6: Verify the output
ls Backup
file1.txt  file2.txt  file3.txt

5. Program Explanation
Statement	Purpose
source="Source"	Declares the source directory variable.
backup="Backup"	Declares the backup directory variable.
count=0	Initializes the counter.
if [ ! -d "$backup" ]	Checks whether the backup directory does not exist.
mkdir "$backup"	Creates the backup directory.
for file in "$source"/*.txt	Iterates through text files.
if [ -f "$file" ]	Checks whether the file exists as a regular file.
cp "$file" "$backup/"	Copies the file.
count=$((count+1))	Increments the counter.
fi	Ends the condition.
done	Ends the loop.

Note: The script copies only .txt files and retains the original files. Repeated execution overwrites backup files with matching names.

Result
Thus, Linux processes were monitored and controlled using process management commands, and a shell script was developed using variables, conditions and loops to automate file-management operations.























