# Relations between Applicants

**`Data Management`**  
This task should be performed in the **Data Management** section.

In this section, you will learn how to create and manage relationships between different applicants. These relationships are crucial in representing the hierarchical or functional connections between organizations, departments, or subdivisions.

## Accessing the Relations between Applicants Section

You can access the **Relations between Applicants** section by following these steps:

1. **Direct Link**:  
   You can access the **Relations Management** page directly by using the following link:  
   `<http://your_instance:your_port/cmdbuild/ui/#classes/R_RICHIEDENTE_RELAZI/cards>`

2. **Navigation Menu**:  
   Alternatively, navigate to the **Relations between Applicants** section using the following path in the left-hand menu:  
   **Data Management** → **Others** → **Relations between Applicants**

This will bring you to the page where you can create, view, and manage the relationships between applicants.

## Creating a New Relationship between Applicants

To create a new relation between applicants, follow these steps:

1. **Click on "Add Card"**:  
   - In the top-left corner of the **Relations between Applicants** page, click the orange **Add Card** button to open the form for creating a new relationship.

2. **Fill in the Details**:  
   You will be presented with the following fields:
   
   - **Code**: Enter a unique identifier for the relationship (optional).
   - **Applicant**: Select the **parent applicant** (the main organization or department).
   - **Applicant**: Select the **child applicant** (the organization or department that is functionally or hierarchically connected to the parent).
   - **Relation Type**: Choose the type of relationship between the applicants (e.g., hierarchical, functional, etc.).

   ![Creating a new relation between applicants](./images/add-card-relation-applicant.png)

3. **Save the Relationship**:  
   After filling in all required fields, click **Save** or **Save and close** to save the relationship.

## Example

Let’s walk through an example of creating a relation between two applicants:

1. **Parent Applicant**:  
   - Select **Global Research Organization** as the parent applicant.

2. **Child Applicant**:  
   - Select **Virus Research Department** as the child applicant.

3. **Relation Type**:  
   - Choose **Departmental** as the relationship type.

Once saved, this will establish a connection between the **Global Research Organization** and the **Virus Research Department**, indicating their departmental relationship within the system.

## Managing Existing Relationships

On the **Relations between Applicants** page, you will see a list of all existing relationships. You can:

- **Edit** an existing relationship by clicking on it and selecting **Modify Card**.
- **Delete** a relationship by clicking on it and selecting **Delete Card**.
  
The relationships between applicants help maintain a structured and organized representation of how different entities within the system are connected, aiding in better data management and access control.

---

## Exercise

Try to create the relations between applicants as described in the [Organization Hierarchy](./Organization-Hierarchy). Ensure that each applicant is properly linked to its respective parent or department.

