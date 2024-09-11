**`Administration`** This task should be performed in the **Administration** panel.

In this section, you will learn how to access the **Users** page, add a new user, and associate them with the appropriate groups.

# Accessing the Users Section

You can access the **Users** section by using one of the following methods:

1. **Direct Link**:  
   You can access the **Users Management** page directly by using the following link:  
   `<http://your_instance:your_port/cmdbuild/ui/#administration/users>`

   - Replace `your_instance` with your actual instance URL or IP address (e.g., `cohesive.izs.it`).
   - Replace `your_port` with the correct port number (if applicable).

   This will take you directly to the **Users** page, where you can create and manage system users.

2. **Navigation Menu**:  
   Alternatively, you can navigate to the **Users** section using the following path in the left-hand menu:  
   **Administration** → **Users** → **Users**

# Adding a New User

To add a new user, follow these steps:

1. **Click on "Add User"**:
   - In the top-left corner of the **Users** page, click the blue **Add User** button.

2. **Fill in the User Information**:
   - You will be taken to a form where you can enter the following information:
     - **Username**: Enter a unique username for the user (required).
     - **Email**: Provide the user’s email address (optional but recommended).
     - **Language**: Select the preferred language for the user interface.
     - **Initial Page**: Optionally specify the initial page the user will see after logging in.
     - **Service**: Indicate if this user is a service account.
     - **Active**: Ensure the **Active** checkbox is selected if the user account should be active.

3. **Set a Password**:
   - In the **Password** section, you can set an initial password for the user.
   - You also have the option to require the user to change their password upon first login by selecting the **Change password at first login** checkbox.

4. **Assign Groups**:
   - In the **Groups** section, select a **Default Group** from the dropdown menu. This is the primary group the user will belong to.
   - **Multigroup**: Although this option is visible, **it should not be used** as it is not fully managed by the system.  
   - Only assign the user to one default group for proper system functionality.

   **Note**: If no **Default Group** is selected, the system will prompt the user to choose a group at login.

5. **Save the User**:
   - Once all required fields are filled out, click **Save** or **Save and add** to save the user and continue adding more users.

# Associating a User with Groups

While adding or editing a user, you can associate the user with one group:

1. **Default Group**:  
   - This is the group that the user will belong to primarily and will inherit the group’s permissions.
   - **Note**: If no **Default Group** is selected, the system will prompt the user to choose a group at login.

   **Important**: The **Multigroup** option should be avoided, as the system does not fully manage multiple group memberships effectively. Users should only be assigned to one group to ensure proper functionality.

By following these steps, you will be able to add new users and associate them with the appropriate group, ensuring they have the correct access to system features based on their group permissions.