**`Data Management`** This task should be performed in the **Data Management** section.

In this section, you will learn how to add a newly created module to the dashboard. This will allow end users to easily access and run analyses using this module from the main interface.

# Accessing the Menu Configuration for Modules

You can add the module to the dashboard in two ways:

1. **Direct Link**:  
   Navigate directly to the **Menu Analysis** management page using the following link:  
   `<http://your_instance:your_port/cmdbuild/ui/#classes/m_menu_analysis/cards>` 

2. **Navigation Menu**:  
   You can also access the **Menu Analysis** section via the main menu:  
   **Data Management** → **Analyses** → **Menu Analysis**

# Adding the Module to the Dashboard

## Step 1: Add the Module to the Menu

1. **Click on "Add card"**:  
   In the top left corner of the **Menu Analysis** page, click the **Add card** button.

2. **Fill in the Details**:
   
   - **Code**: Enter a unique identifier for the menu entry (e.g., `my_module`).
   - **Title**: Enter the title that will appear in the dashboard (e.g., `MyModule`).
   - **Description**: Provide a brief description of the module (e.g., `My Module`).
   - **Hierarchy**: Define the hierarchy or breadcrumb structure (e.g., `/my_collection/my_module`). This determines how the module is organized in the dashboard.
   - **Order**: Set the order in which this module will appear on the dashboard. For example, use `1` to have it appear at the top or leave it blank, and it will be placed at the end.
   - **Parent**: Select the parent collection under which this module will appear (e.g., `My Collection`).
   - **Module**: Select the corresponding module you created earlier (e.g., `my_module_description`).
   - **Analysis**: Leave this field blank for now, as we are configuring a module, not a specific analysis.
   - **JSON Settings**: Leave this field as the default unless you have specific customization for filters or icons.
   
3. **Save the Menu Entry**:  
   After completing the details, click **Save** to create the new menu entry. This will add the module to the dashboard under the selected collection.

# Conclusion

By following these steps, you have successfully added a module to the dashboard, linked it to the appropriate steps, and configured the necessary relations. This allows the module to be visible and executable by end users in the **Cohesive** system.