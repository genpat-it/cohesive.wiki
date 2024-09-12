**`Data Management`** This task should be performed in the **Data Management** section.

# Associating Users with Applicants

This section will guide you on how to associate `Users` with `Applicants` (organizations) in the system. This association defines which `Applicants` the `Users` are responsible for or belong to, and the `Role` they have within that `Applicant`.

## Accessing the Applicant-User Relationship Section

To associate users with `Applicants`, follow these steps:

1. **Direct Link**:  
   Access the **Applicant-User Relationship** page directly using the following link:  
   `<http://your_instance:your_port/cmdbuild/ui/#classes/R_RICHIEDENTE_USER/cards>`

2. **Navigation Menu**:  
   Alternatively, navigate to the **Applicant-User Relationship** section via the left-hand menu:  
   **Others** → **Applicant-User Relationship**

This will take you to the **Applicant-User Relationship** page, where you can create and manage relationships between users and applicants.

## Adding a New Applicant-User Relationship

To add a new relationship between a `User` and an `Applicant`, follow these steps:

1. **Click "Add Card"**:
   - On the **Applicant-User Relationship** page, click the **Add Card** button (top left).

2. **Fill in the Required Fields**:
   - **User**: Select the user you want to associate with an applicant.
   - **First Applicant**: Choose the applicant (organization) that requests samples. This applicant will be able to see the samples uploaded by the user.
   - **Second Applicant**: Select the applicant (organization) the user belongs to. The user can upload samples through this organization.
   - **Role**: Assign a role to the user, which determines their access level within that applicant (e.g., manager, analyst).

3. **Save the Relationship**:
   - After completing the fields, click **Save** or **Save and Close** to confirm the new relationship.

Once saved, the user will be associated with the selected applicants. The user can upload samples through their **Second Applicant** (the organization they belong to), and the **First Applicant** (the organization requesting the samples) will have visibility over those samples.

## Managing Applicant-User Relationships

From the **Applicant-User Relationship** page, you can also:
- View existing associations.
- Modify or delete relationships if necessary.

To modify a relationship, right-click on the row of the existing relationship and select **Modify**.

# Exercise

Replicate the scenario described in the [Visibility Model](./Visibility-Model) by associating `Users` with their respective `Applicants` and assigning the appropriate roles.

> **Tip 1**: For each user, the **First Applicant** should be the `One Health` organization (the organization making the requests), and the **Second Applicant** should be the specific organization or department the user belongs to.
> **Tip 2**: If an applicant has multiple sources, repeat the association process for the same user and role, ensuring that each source is linked to the correct user and applicant combination.