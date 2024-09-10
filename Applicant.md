
The **Applicant** refers to the entity requesting analyses. Typically, this is the organization to which the users belong.

It is important to create at least one Applicant and associate users with it to ensure proper management of requests and analyses.

To create or manage Applicants, go to the following link:

[Applicant Management](http://{{your_instance}}:{your_port}/cmdbuild/ui/#classes/T_RICHIEDENTE/cards)

# Explanation:

1. **Applicants and Hierarchies**:
   - Applicants represent entities (typically organizations) that request analyses. These applicants can be structured hierarchically, where one applicant can be a **parent** of another applicant. This allows you to represent organizations with subdivisions, departments, or sub-organizations.

2. **Users and Groups**:
   - Users can be organized into **groups**. Groups represent sets of users who share similar roles or permissions within the system.
   - Each group can also be associated with one or more **species** (or categories) relevant to the analyses being performed. This allows the system to manage specific processes or data related to those species.

3. **Associating Users and Groups with Applicants**:
   - Each user, when placed into a group, can be associated with one or more applicants. This association ensures that users have access to the applicants they are responsible for or belong to.
   - Similarly, when a group is associated with specific species, users in that group will have access to analyses or processes tied to those species.

4. **Example Use Case**:
   - **Parent Applicant**: "Global Research Organization"
   - **Child Applicant**: "Virus Research Department"
   - **User**: John Doe
   - **Group**: Researchers (associated with **Virus** species)
   
   - **Child Applicant**: "Bacteria Research Department"
   - **User**: Jane Smith
   - **Group**: Analysts (associated with **Bacteria** species)

   In this case, John Doe, who is part of the "Researchers" group, can be associated with the **Virus Research Department**, and his group is linked to the **Virus** species. Similarly, Jane Smith, who belongs to the "Analysts" group, is associated with the **Bacteria Research Department** and has access to analyses related to **Bacteria** species. This setup ensures that both users have the correct permissions and access to the data and analyses relevant to their field of research.

# Diagram:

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
