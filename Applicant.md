The **Applicant** refers to the entity requesting analyses. Typically, this is the organization to which the users belong.

It is important to create at least one Applicant and associate users with it to ensure proper management of requests and analyses.

To create or manage Applicants, go to the following link:

[Applicant Management](http://{{your_instance}}:{your_port}/cmdbuild/ui/#classes/T_RICHIEDENTE/cards)

# Explanation:

1. **Applicants and Hierarchies**:
   - Applicants represent entities (typically organizations) that request analyses. These applicants can be structured hierarchically, where one applicant can be a **parent** of another applicant. This allows you to represent organizations with subdivisions, departments, or sub-organizations.

2. **Users and Groups**:
   - Users can be organized into **groups**. Groups represent sets of users who share similar roles or permissions within the system.

3. **Associating Users and Groups with Applicants**:
   - Each user, when placed into a group, can be associated with one or more applicants. This association ensures that users have access to the applicants they are responsible for or belong to.

4. **Example Use Case**:
   - **Parent Applicant**: "Global Organization"
   - **Child Applicant**: "Department A"
   - **User**: John Doe
   - **Group**: Analysts

   In this case, John Doe, who is part of the "Analysts" group, can be associated with **Department A**. This ensures that John Doe has the permissions and responsibilities associated with Department A's analyses.

# Diagram (Text Representation):

Below is a simplified representation of how this structure would look:

```
Applicant Hierarchy:
  - Parent Applicant (Global Organization)
      - Child Applicant (Department A)
      - Child Applicant (Department B)

Users and Groups:
  - Group: Analysts
      - User: John Doe
          - Associated with: Department A (Child Applicant)
      - User: Jane Smith
          - Associated with: Department B (Child Applicant)
          
  - Group: Managers
      - User: Alice Johnson
          - Associated with: Global Organization (Parent Applicant)
```

This structure allows users in various groups to be associated with specific applicants, ensuring that the correct roles and access rights are maintained for each applicant in the hierarchy.

