**`Data Management`** This task should be performed in the **Data Management** section.

In this section, we will explain how to extend the **Dashboard UI** by adding a new **collection** that will contain **Steps** and **Modules**. This will allow users to organize workflows more efficiently and display them on the main dashboard of the analysis UI.

# Steps for Adding a New Collection

To add a new collection and link it to your steps or modules in the analysis dashboard, follow these instructions:

# 1. Accessing the **Menu Analysis** Section

1. **Direct Link**:  
   You can navigate directly to the **Menu Analysis** page by using the following link:  
   `<http://your_instance:your_port/cmdbuild/ui/#classes/m_menu_analysis/cards>`

2. **Navigation Menu**:  
   Alternatively, access the **Menu Analysis** section through the main menu:  
   **Data Management** → **Others** → **Menu Analysis**

# 2. Adding a New Collection

1. **Click on "Add card"**:  
   In the top left corner of the **Menu Analysis** page, click the **Add card** button.

2. **Fill in the Details**:  
   You will be presented with the following fields to complete:

   - **Code**: Enter a unique code to identify the collection.
   - **Title**: Provide a title for the collection.
   - **Hierarchy**: Define the path for the collection.
   - **Order**: Set the order in which this collection will appear on the dashboard (e.g., `1` if you want the collection to appear at the top or in a prominent position on the dashboard breadcrumb), or leave blank and it will be placed at the end of the list.
   - **JSON Settings**: Define any settings for the collection. You can use settings like:
     ```json
     {
       "quick_filter": false,
       "icon": "iconic iconic-box",
       "img_path": "./img/visual/pipeline.svg"
     }
     ```
   - **Parent**: Choose whether this collection is nested under another parent collection.
   - **Module**: Define the module.
   - **Analysis**: Define the step.
   - **Wiki Page**: You can link this collection to a related wiki page (optional).

3. **Save the Collection**:  
   After filling in all the details, click **Save** to add the new collection.

# 3. Example: Creating `my_collection`

Let’s take a practical example where you want to create a collection named `My Collection` that will organize a series of steps and modules.

1. Click **Add card** in the **Menu Analysis** section.
2. Fill in the following details:
   - **Code**: `my_collection`
   - **Title**: `My Collection`
   - **Hierarchy**: `/my_collection`
   - **Order**: Leave blank (it will be placed at the end of the dashboard list).
   - **JSON Settings**: 
     ```json
     {
       "quick_filter": false,
       "icon": "iconic iconic-box",
       "img_path": "./img/visual/pipeline.svg"
     }
     ```
   - **Parent**: Leave blank unless you want this collection to be a sub-collection.
   - **Module**: Leave blank for now.
   - **Analysis**: Leave blank for now.
   - **Wiki Page**: Optionally, link to a wiki page describing this collection.

3. **Save** the collection. The new collection `My Collection` will now appear on the dashboard UI, ready to host **Steps** and **Modules**.

# 4. Linking Steps and Modules to the Collection

Once your new collection is created, you can now add the steps and modules that will be displayed under it. Steps and modules will be visible in the new **collection** on the dashboard UI.

# Steps to Add Steps/Modules to the Collection:

1. Navigate to **Data Management** → **Others** → **Menu Analysis**.
2. Click **Add card** to add new steps or modules under your new collection.
3. Define each step/module and associate it with the collection.

By following these steps, you can organize your **Steps** and **Modules** into logical collections, making them easier to access and run from the **Dashboard UI**.

---

By adding this **Dashboard Extension**, users will have a more organized and user-friendly interface where they can access specific steps and modules within the system, improving workflow efficiency and accessibility.
