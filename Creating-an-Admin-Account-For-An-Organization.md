In order to play THVO, players need to have information in Firebase. Just having authentication is not enough. 

To create an Admin User for a New Organization:

1. Pre-Requisites
- Has the Codebase
- Has a set up a Firebase

2. In the code folder
 - Go to `src/components/AdminHomeModule/CreateAdmin.mjs`

3. In the `CreateAdmin.mjs` script, edit the following values.
 ```
const adminUserEmail = "admin@email.com"
const adminUserRole = UserPermissions.Admin
const adminUserOrganization = "admin org"
const adminUserPassword = "admin1"
```
4. Run the script using the terminal.
 - Command: `node src/components/AdminHomeModule/CreateAdmin.mjs`
 - Once complete use the keyboard command: `crtl c` , to exit.



