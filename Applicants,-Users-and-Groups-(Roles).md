**`Data Management`** This task should be performed in the **Data Management** section.

# Associating Users with Applicants

This section will guide you on how to associate users with `Applicants` (organizations) in the system. This association defines which `Applicants` the `Users` are responsible for or belong to, and the `Role` they have within that `Applicant`.

## Accessing the Applicant-User Relationship Section

To associate users with `Applicants`, follow these steps:

1. **Direct Link**:  
   You can access the **Applicant-User Relationship** page directly by using the following link:  
   `<http://your_instance:your_port/cmdbuild/ui/#classes/R_RICHIEDENTE_USER/cards>`

2. **Navigation Menu**:  
   Alternatively, you can navigate to the **Applicant-User Relationship** section using the following path in the left-hand menu:  
   **Others** → **Applicant-User Relationship**

This will take you directly to the **Applicant-User Relationship** page, where you can create and manage relationships between users and applicants.

## Adding a New Applicant-User Relationship

To add a new relationship between a `User` and an `Applicant`, follow these steps:

1. **Click "Add Card"**:
   - At the top left of the **Applicant-User Relationship** page, click the **Add Card** button.

2. **Fill in the Required Fields**:
   - **User**: From the dropdown, select the user you want to associate with an applicant.
   - **Applicant**: From the dropdown, select the applicant (organization) that the user will be associated with.
   - **Role**: Optionally, assign a role to this user for the selected applicant. The role determines the user's access level within that applicant (e.g., manager, analyst, etc.).

3. **Save the Relationship**:
   - After filling out all required fields, click **Save** or **Save and Close** to confirm the new applicant-user relationship.

Once saved, the user will now be associated with the selected applicant, and their role will define the level of access they have to the applicant’s data.

## Managing Applicant-User Relationships

From the **Applicant-User Relationship** page, you can also:
- View existing associations.
- Modify or delete relationships if necessary.

To modify a relationship, right-click on the row of the existing relationship and select **Modify**.

# Exercise

Try to reproduce the example described in the [Visibility model](./Visibility-Model) by associating the `Users` with `Applicants` and assigning them their corresponding roles.
