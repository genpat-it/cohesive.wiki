The **Applicant** refers to the entity requesting analyses. Typically, this is the organization to which the users belong.

1. **Applicants and Hierarchies**:
   - Applicants represent entities (typically organizations) that request analyses. These applicants can be structured hierarchically, where one applicant can be a **parent** of another applicant. This allows you to represent organizations with subdivisions, departments, or sub-organizations.

2. **Users and Groups**:
   - Users can be organized into **groups**. Groups represent sets of users who share similar roles or permissions within the system.
   - Each group can also be associated with one or more **species** (or categories) relevant to the analyses being performed. This allows the system to manage specific processes or data related to those species.

3. **Associating Users and Groups with Applicants**:
   - Each user, when placed into a group, can be associated with one or more applicants. This association ensures that users have access to the applicants they are responsible for or belong to.
   - Similarly, when a group is associated with specific species, users in that group will have access to analyses or processes tied to those species.

# Example of Applicant and Group Structure

Below is a simplified representation of how this structure would look:

```
Applicant Hierarchy:
  - Parent Applicant (Global Research Organization)
      - Child Applicant (Virus Research Department)
      - Child Applicant (Bacteria Research Department)

Users and Groups:
  - Group: Researchers (associated with species: Virus)
      - User: John Doe
          - Associated with: Virus Research Department (Child Applicant)
          
  - Group: Analysts (associated with species: Bacteria)
      - User: Jane Smith
          - Associated with: Bacteria Research Department (Child Applicant)
          
  - Group: Managers (associated with species: Virus, Bacteria)
      - User: Alice Johnson
          - Associated with: Global Research Organization (Parent Applicant)
```

This structure allows users in various groups to be associated with specific applicants and species, ensuring that the correct roles, access rights, and species-specific data are maintained for each applicant in the hierarchy.

# Create Applicants

To create or manage Applicants, you can use one of the following methods:

1. **Direct Link**:  
   You can access the Applicant Management page directly by using the following link:  
   `<http://your_instance:your_port/cmdbuild/ui/#classes/T_RICHIEDENTE/cards>`

   - Replace `your_instance` with your actual instance URL or IP address (e.g., `cohesive.izs.it`).
   - Replace `your_port` with the correct port number (if applicable).

   Once updated, the URL will take you directly to the **Applicant Management** page where you can create, edit, or manage applicants.

2. **Navigation Menu**:  
   Alternatively, you can navigate to the Applicants section using the following path in the left-hand menu:  
   **All items** → **Classes** → **Applicants**

Both methods will take you to the page where you can create, view, and manage applicants.

## Steps to Reproduce the Example

1. **Click the Add Card Button**:
   - In the top left of the **Applicant Management** page, click the **Add Card** button to create a new applicant.

2. **Create the Parent Applicant (Global Research Organization)**:
   - In the **Code** field, enter a unique identifier for the applicant, such as `GLOBAL_RESEARCH_ORG`.
   - In the **Description** field, enter the name of the applicant, like `Global Research Organization`.
   - Leave the **Father** field blank, as this is the parent organization.
   - Click **Save** or **Save and Close** to save this parent applicant.

3. **Create the Child Applicant (Virus Research Department)**:
   - Repeat the process by clicking the **Add Card** button again to create another applicant.
   - In the **Code** field, enter a unique identifier like `VIRUS_RESEARCH_DEPT`.
   - In the **Description** field, enter `Virus Research Department`.
   - In the **Father** field, search for and select the **Global Research Organization** created in step 2, making this a child applicant.
   - Fill out any additional fields as needed, then click **Save** or **Save and Close** to save the child applicant.

4. **Create the Child Applicant (Bacteria Research Department)**:
   - Once again, click **Add Card** to create a third applicant.
   - In the **Code** field, enter a unique identifier like `BACTERIA_RESEARCH_DEPT`.
   - In the **Description** field, enter `Bacteria Research Department`.
   - In the **Father** field, select the **Global Research Organization**, making this another child applicant.
   - Click **Save** or **Save and Close** to save this child applicant.

5. **Review the Applicant Hierarchy**:
   - Once saved, the applicants will appear in the list on the left side. You should now see:
     - **Global Research Organization** as a parent applicant.
     - **Virus Research Department** and **Bacteria Research Department** as child applicants linked to the parent.

This process will replicate the structure as shown in the diagram where the **Global Research Organization** is the parent, and the **Virus Research Department** and **Bacteria Research Department** are child applicants.
