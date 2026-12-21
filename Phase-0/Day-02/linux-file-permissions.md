Linux File Permissions

1. Permission Types

Linux has three basic permissions:

Symbol| Permission| Meaning
r| Read| View file contents
w| Write| Modify file contents
x| Execute| Run a file

2. Permission Categories
- User (u): File owner.
- Group (g): Users belonging to the file's group.
- Others (o): All other users.

3. Numeric Permissions
Permission| Number
Read (r)| 4
Write (w)| 2
Execute (x)| 1
rwx| 7
rw-| 6
r-x| 5
r--| 4

Examples:
- 755 = rwxr-xr-x
- 644 = rw-r--r--
- 700 = rwx------

4. Important Commands
Command| Purpose
"chmod"| Change permissions
"chown"| Change owner
"chgrp"| Change group ownership
"umask"| Set default permission restrictions
"ls -l"| View file permissions

5. Practical Commands
touch test.txt
chmod 755 test.txt
chmod 700 test.txt
chmod o+r test.txt
sudo chown socuser:security test.txt
sudo chgrp security test.txt
umask
ls -l test.txt

6. Understanding umask
Umask controls which permissions are removed from default permissions when creating files and directories.

For a common umask of 0022:
- New files: 644
- New directories: 755

7. Security Importance

Proper file permissions help prevent unauthorized reading, modification, and execution of files.
