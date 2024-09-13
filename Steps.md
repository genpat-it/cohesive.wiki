**`Data Management`** This task should be performed in the **Data Management** panel.

In this section, we will go over how to create and manage **Steps** within the system. **Steps** represent individual processes or actions in a workflow and are defined using Nextflow scripts. Each step corresponds to a specific tool and can process data through a sequence of operations.

# Adding a New Step

To create a new step, follow these steps:

1. **Click on "Add card"**:  
   In the top left corner of the **Steps** page, click the **Add card** button.

2. **Fill in the Details**:  
   You will be presented with the following fields to complete:

   - **Code**: Enter a unique identifier for the step (e.g., `step_1`).
   - **Description**: Provide a brief description of the step (e.g., `Step_1`).
   - **json_params**: You can leave this field blank for now.
   - **script**: Define the Nextflow script that will be used to process this step (e.g., `tool_1.nf`).
   - **multi_sample_input**: If this step handles multiple samples, check this box. Otherwise, leave it unchecked.
   - **Analysis**: Select the relevant analysis type for this step (e.g., `"Analysis 1"` previoulsy created in [Analysis-Types](./Analysis-Types)).
   - **Method**: Select the corresponding tool for this step (e.g., `Tool 1` previoulsy created in [Tools](./Tools)).
   - **Importable**: Ensure this is checked to allow data import for this step.

3. **Save the Step**:  
   After filling in all required fields, click **Save** or **Save and close** to create the new step.

# Example Steps

## Example 1: Step 1 - Using Tool 1

1. **Code**: `step_1`
2. **Description**: `Step 1`
3. **Script**: `tool_1.nf`
4. **Analysis**: `Analysis 1`
5. **Method**: `Tool 1`
6. **Importable**: Checked

## Example 2: Step 2 - Using Tool 2 Version 1

1. **Code**: `step_2_ver_1`
2. **Description**: `Step 2 Version 1`
3. **Script**: `tool_2_ver_1.nf`
4. **Analysis**: `Analysis 2`
5. **Method**: `Tool 2 Ver 1`
6. **Importable**: Checked

# Exercise

Create the Step 2 Version 2.

# Next Steps

Once steps are defined, you can associate them with specific **Analysis Types** and **Methods** to create a coherent workflow. These steps will be executed based on the defined Nextflow script for each step, ensuring consistency and automation in data processing.