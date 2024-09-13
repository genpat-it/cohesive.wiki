# Analysis Types

**`Data Management`**  
This task should be performed in the **Data Management** section.

In this section, you will learn how to create, manage, and assign **Analysis Types** to specific workflows. **Analysis Types** are essential for organizing and categorizing the various types of analyses that can be executed within the system. They define the processes, tests, or sequences of actions that are applied to data within a particular workflow.

## Accessing the Analysis Types Section

You can access the **Analysis Types** section in the following ways:

1. **Direct Link**:  
   Navigate directly to the **Analysis Types** management page by using the following link:  
   `<http://your_instance:your_port/cmdbuild/ui/#classes/T_ESAME_ACCERTAMENTO/cards>`

2. **Navigation Menu**:  
   You can also access the **Analysis Types** section through the main menu:  
   **Data Management** → **Analyses** → **List of Analysis Types**

This will open the page where you can create, edit, and manage different analysis types used in the system.

## Adding a New Analysis Type

To create a new analysis type, follow these steps:

1. **Click on "Add card"**:  
   In the top left corner of the **List of Analysis Types** page, click the **Add card** button.

2. **Fill in the Details**:  
   You will be presented with the following fields to complete:

   - **Code**: Enter a unique identifier for the analysis type (e.g., `Analysis1`).
   - **Source**: `BIOINFONAS`.
   - **Description**: Provide a brief description of the analysis type (e.g., "My First Analysis").
   - **Notes**: Add any additional notes or details that may be useful for future reference (optional).

3. **Save the Analysis Type**:  
   After filling in all required fields, click **Save** to create the new analysis type. Alternatively, click **Save and close** to create the analysis type and return to the main page.

## Why Analysis Types Are Important

**Analysis Types** are critical to the overall functioning of the system, as they define the workflows and data transformations that need to be applied to different datasets. They help standardize how data is processed, categorized, and visualized. Assigning specific analysis types ensures that the correct tools, pipelines, and resources are allocated for a given sample or study.

By defining analysis types, you can control the system's behavior in handling various datasets, making it easier to execute different workflows based on the analysis needs.

## Exercise: Creating New Analysis Types

Create two analysis types for the two tools previously described:

1. **Tool 1 Analysis**:
   - **Code**: `tool_1_analysis`
   - **Source**: Select `BIOINFONAS` or the appropriate source.
   - **Description**: Provide a description such as "Analysis for Tool 1".
   - **Notes**: Optionally, add details for future reference.

2. **Tool 2 Analysis**:
   - **Code**: `tool_2_analysis`
   - **Source**: Select `BIOINFONAS` or the appropriate source.
   - **Description**: Provide a description such as "Analysis for Tool 2".
   - **Notes**: Optionally, add details for future reference.

After creating these analysis types, ensure that they appear in the **List of Analysis Types** and are ready to be associated with workflows.