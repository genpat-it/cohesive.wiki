**`Data Management`** This task should be performed in the **Data Management** section.

In this section, you will learn how to create and manage relationships between different applicants. These relationships are crucial in representing the hierarchical or functional connections between organizations, departments, or subdivisions.

Additionally, relationships between applicants allow for **data visibility** between applicants, particularly those with the **G1 source**. This enables applicants with the **G1 source** to share visibility with other applicants—whether they are part of the same hierarchy or not—or even with applicants that have a different source. This visibility sharing is critical when data must be accessible across different departments or organizations, regardless of their source or hierarchical structure.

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
     **Note**: The dropdown menu will only display applicants that have the **G1 source** assigned to them. This is why having the **G1 source** for at least one applicant is crucial in the system.
   - **Applicant**: Select the **child applicant** (the organization or department that is functionally or hierarchically connected to the parent).
   - **Relation Type**: Choose the option **"RELAZIONE FRA RICHIEDENTI PER DEFINIRE IL PROFILO UTENTE"** (this should be translated into English in the future).

3. **Save the Relationship**:  
   After filling in all required fields, click **Save** or **Save and close** to save the relationship.

## Managing Existing Relationships

On the **Relations between Applicants** page, you will see a list of all existing relationships. You can:

- **Edit** an existing relationship by clicking on it and selecting **Modify Card**.
- **Delete** a relationship by clicking on it and selecting **Delete Card**.

The relationships between applicants help maintain a structured and organized representation of how different entities within the system are connected. **This also ensures proper data visibility** for applicants, particularly with **G1 source visibility** extending across applicants, whether they are part of the same hierarchy or have different sources, allowing seamless data management and access control.

# Exercise

Replicate the scenario described in the [Visibility Model](./Visibility-Model) by creating relationships between the top-level `Applicant` and all its subordinate `Applicants` that have additional sources beyond the source of the parent applicant.

> **Tip**: For example, create a relationship between the `ONE_HEALTH` applicant and the `HUMAN_HEALTH` applicant, as `HUMAN_HEALTH` has an additional source (besides the `G1` source already present in `ONE_HEALTH`). Follow this pattern for other applicants that include more sources than their parent.

