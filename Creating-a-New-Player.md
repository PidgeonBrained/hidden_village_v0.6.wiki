Creating a new Player is easy with the built-in Admin Module. Players will need accounts created through here in order to log in to THVO, as this is what creates all the necessary database information utilized by the source code.

### Getting Started

1. **Create an Admin Account:** Ensure that you have created an [Admin Account](https://github.com/T0rt13/hidden_village_v0.5/wiki/Creating-an-Admin-Account-For-An-Organization).

2. **Run the Program:** Execute the following command in the terminal:
    ```bash
    npm run dev
    ```

3. **Log in:** Use the admin account information you used when creating the Admin account.

4. **Click Start.**

5. **Navigate to Admin:** Click on "Admin" on the left sidebar.

6. **View Players:** Here you can see all the players currently in your organization.

7. **Add New User:**
   - Click "Add New User" on the top right.
   - Enter an email and user role:
     - Admin
     - Developer
     - Teacher
     - Student (Students are only allowed to play games.)

8. **Set Default Password:** The default password is 'welcome'.

9. **User Login:** New users should be able to log in with their email and the password 'welcome'.

10. **Password Change:** Currently, the only way to change a user's password is in the Firebase Console:
    - Go to the Authentication Menu.
    - Find the user and click the three dots.
    - Choose "Reset Password."
