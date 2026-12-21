Linux Users and Groups

1. Linux User Types
- Root user: The superuser with administrative privileges.
- Standard user: A regular account with limited permissions.
- System user: An account generally used by services and background processes.

2. Users and Groups
- A user represents an individual account.
- A group allows multiple users to share permissions.
- Groups simplify permission management.

3. Important Commands
Command| Purpose
"whoami"| Displays current username
"id"| Displays UID, GID and group memberships
"groups"| Displays group memberships
"sudo"| Executes commands with elevated privileges
"getent"| Retrieves entries from system databases
"adduser"| Creates a user
"groupadd"| Creates a group
"usermod"| Modifies user account settings

4. Practical Commands
sudo adduser socuser
sudo groupadd security
sudo usermod -aG security socuser
id socuser
groups socuser
getent passwd socuser
getent group security

5. Important Concepts
- UID: User ID.
- GID: Group ID.
- "-aG": Appends a user to supplementary groups.
- "sudo": Allows authorized users to execute administrative commands.
6. Practical Learning

Created a test user named "socuser", created a group named "security", and added the user to that group.
