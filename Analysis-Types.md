**`Data Management`** This task should be performed in the **Data Management** section.

In this section, you will learn how to create, manage, and assign **Analysis Types** to specific workflows. **Analysis Types** are crucial in categorizing the various types of analyses that can be run within the system. They help to define what kind of data processing, tests, or sequences of actions should be executed for each type of analysis.

## Accessing the Analysis Types Section

You can access the **Analysis Types** section in the following ways:

1. **Direct Link**:  
   You can navigate directly to the **Analysis Types** management page by using the following link:  
   `<http://your_instance:your_port/cmdbuild/ui/#classes/T_ESAME_ACCERTAMENTO/cards>`

2. **Navigation Menu**:  
   You can also access the **Analysis Types** section via the main menu:  
   **Data Management** → **Others** → **List of Analysis Types**

This will open the page where you can create, edit, and manage different analysis types used in the system.

## Adding a New Analysis Type

To create a new analysis type, follow these steps:

1. **Click on "Add card"**:  
   In the top left corner of the **List of Analysis Types** page, click the **Add card** button.

2. **Fill in the Details**:  
   You will be presented with the following fields to complete:
   
   - **Code**: Enter a unique code to identify the analysis type (required).
   - **Source**: Select the relevant [Source](./Sources) associated with this analysis type.
   - **Description**: Provide a brief description of the analysis type (e.g., "Whole Genome Sequencing", "Viral Strain Analysis", etc.).
   - **Notes**: Add any additional notes or details that are useful for future reference (optional).

3. **Save the Analysis Type**:  
   After filling in all required fields, click **Save** to create the new analysis type. Alternatively, click **Save and close** to create the analysis type and return to the main page.

## Why Analysis Types Are Important

**Analysis Types** are critical to the overall functioning of the system, as they define the workflows and data transformations that need to be applied to different datasets. They help standardize the way data is processed, categorized, and visualized within the system. Assigning specific analysis types ensures that the right tools, pipelines, and resources are allocated for a given sample or study.

# Exercise

Try to create a new analysis type in the system following the instructions provided above.

1. Access the **Analysis Types** section.
2. Click on **Add card**.
3. Fill in the following details:
   - **Code**: `my_analysis`
   - **Source**: Select any relevant source from the list (e.g., `G1`).
   - **Description**: Enter a description such as `Custom Analysis for Testing`.
   - **Notes**: Optionally, add any further details or specifications.

4. Save the new analysis type and confirm that it appears in the **List of Analysis Types**.

This exercise will help you understand how to manage and create new analysis types for workflows within the system.

