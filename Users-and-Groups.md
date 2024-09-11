**`Administration`** This task should be performed in the **Administration** panel.

In this section, you will learn how to access the **Users** page and associate them with the appropriate groups.

# Accessing the Users Section

You can access the **Users** section by using one of the following methods:

1. **Direct Link**:  
   You can access the **Users Management** page directly by using the following link:  
   `<http://your_instance:your_port/cmdbuild/ui/#administration/users>`

   This will take you directly to the **Users** page, where you can manage system users.

2. **Navigation Menu**:  
   Alternatively, you can navigate to the **Users** section using the following path in the left-hand menu:  
   **Administration** → **Users** → **Users**

# Associating a User with Groups

While adding or editing a user ([Users](./Users)), you can associate the user with one group:

1. **Default Group**:  
   - This is the group that the user will belong to primarily and will inherit the group’s permissions.
   - **Note**: If no **Default Group** is selected, the system will prompt the user to choose a group at login.

   **Important**: The **Multigroup** option should be avoided, as the system does not fully manage multiple group memberships effectively. Users should only be assigned to one group to ensure proper functionality.

# Saving the User

After assigning the user to a group and filling out all required fields, click **Save** or **Save and add** to create the user and assign the group.

By following these steps, you will be able to add new users and associate them with the appropriate group, ensuring they have the correct access to system features based on their group permissions.

# Exercise

Try to reproduce the example described in the [Visibility model](./Visibility-Model) by associating the `Users` with `Groups`.