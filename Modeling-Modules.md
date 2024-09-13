In this section, we will cover how to create and manage **Modules** in the system. **Modules** represent reusable components in a workflow and are defined using Nextflow scripts. Unlike steps, which are more rigid, modules are designed to be flexible and adaptable, allowing you to reuse them across different workflows.

# Accessing the Modules Section

You can access the **Modules** section in the following ways:

1. **Direct Link**:  
   Navigate directly to the **Modules** management page using the following link:  
   `<http://your_instance:your_port/cmdbuild/ui/#classes/m_module/cards>` 

2. **Navigation Menu**:  
   You can also access the **Modules** section via the main menu:  
   **Data Management** → **Analyses** → **List of Analysis Tools** → **Modules**

This will open the page where you can create, edit, and manage different modules used in the system.

# Adding a New Module

To create a new module, follow these steps:

1. **Click on "Add card"**:  
   In the top left corner of the **Modules** page, click the **Add card** button.

2. **Fill in the Details**:  
   You will be presented with the following fields to complete:

   - **Code**: Enter a unique identifier for the module (e.g., `my_module`).
   - **Description**: Provide a brief description of the module (e.g., `My Module`).
   - **json_params**: You can leave this field blank for now.
   - **script**: Specify the Nextflow script associated with this module (e.g., `my_module.nf`).
   - **multi_sample_input**: If this module processes multiple samples, check this box. Otherwise, leave it unchecked.
   - **Importable**: Ensure this is checked to allow data import for this module.
   - **custom_processing**: Leave this unchecked unless you are using a custom processing method.
   - **folder uuid**: Leave this field unchecked unless you need folder-based management.
   - **custom_config**: Leave this field blank for now.
   - **custom_script**: Leave this field blank unless you have a custom script for additional functionality.

3. **Save the Module**:  
   After filling in all required fields, click **Save** or **Save and close** to create the new module.

# Example Module Setup

Let’s go over an example of setting up a module:

1. **Code**: `my_module`
2. **Description**: `My Module`
3. **Script**: `my_module.nf`
4. **multi_sample_input**: Checked
5. **Importable**: Checked

# Next Steps

Once the module is defined, it can be reused across different workflows by linking it to various steps or analyses. Modules are a great way to streamline your workflow design, as they allow for flexible reuse of common operations without the need to redefine each step.

To explore additional possibilities with modules, review the predefined modules available in **Cohesive** and experiment with linking them to your analyses and steps.

By understanding how modules work, you can design more efficient and modular workflows that save time and effort.
