**`Data Management`** This task should be performed in the **Data Management** section.

**Sources** represent key entities in the system. They refer to the origins of the data used in the analyses. A **Source** can represent a **database**, an **informative system**, or a **web service**. The concept of a **Source** is crucial because it participates in the partitioning of data visibility within the system. This means that different sources can control access and visibility of data across different applicants or groups, ensuring proper data segregation and security.

# Important Considerations

- **Sources** are **mandatory**. At least one **Source** must exist in the system as it represents the data's origin.
- **Default Source (G1)**: There is a default **Source** in the system with the code `G1`. **All applicants operating on COHESIVE should have the source with the code `G1` assigned to them** in order to fully utilize all the functionalities offered by the system. This source is crucial for ensuring complete integration with the system's features and services.

# Creating a Source

1. **Access the Source Section**:
   - You can navigate to the Source section either by using the navigation menu:  
     **Others** → **Sources**, or by using a direct link like:  
     `<http://your_hostname:your_port/cmdbuild/ui/#classes/T_FONTE/cards>`

2. **Add a New Source**:
   - Click the **Add Card** button to open the form for creating a new source.

3. **Fill in the Required Fields**:
   - **Code**: Enter a unique code for the source (e.g., `COHESIVE`).
   - **Description**: Provide a description, such as `COHESIVE platform`.
   - **Informative System**: (Leave blank)
   - **Orally**: (Leave blank)
   - **Notes**: Add any additional information relevant to this source.

4. **Save the Source**:
   - After entering the information, click **Save** or **Save and Close** to create the new source in the system.

# Why Sources are Important

A **Source** can represent a **database**, an **informative system**, or a **web service**. The concept of a **Source** plays a crucial role in the system because it is responsible for **partitioning the visibility of data**. Each source can define who can access the data associated with it. This ensures that the right applicants or groups have the appropriate access to the data while maintaining proper security and segregation between different datasets.

# Exercise

Try to insert all the Sources described in the [Visibility model](./4.-Visibility-Model).