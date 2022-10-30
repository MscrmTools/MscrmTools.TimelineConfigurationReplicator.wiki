Welcome to  Timeline Configuration Replicator documentation!

This tool is aimed to ease the replication of a timeline control configuration from one form to other forms in a Microsoft Dataverse environment.

# Load tables
You can load tables globally or from a specific solution

![image](https://user-images.githubusercontent.com/10774317/198873127-3c6cb3f5-0ad7-4f20-940b-329505f83079.png)

# Set the source Timeline control configuration

![image](https://user-images.githubusercontent.com/10774317/198873185-6507ff8d-779f-46ea-b8c0-52fd9309df2e.png)


## Select the source form
In the table list, select a table and click on the button **Set as source**. This will load all forms for that table in the source forms selection list
Select a form in the list. The list indicates if a Timeline control is present on the form

## Select the source configuration
When you have selected the form, you can see the Timeline controls and select one of them.
The configuration is displayed on the right.
You can modify it if you want but there won't be any validation for your changes so use it carefully

# Set the target Timeline controls configuration

![image](https://user-images.githubusercontent.com/10774317/198873213-f3ac3dbf-9a2a-478b-aca9-580a4b35c902.png)


## Select a target form
Select a table on the Table list. It will show all forms for that table.
Select a form. It will show all Timeline controls for that form
Double click on the Timeline control to add it to the selection

Repeat the same process to add other Timeline controls from several tables and forms

## Update selected Timeline controls
Once the Timeline controls selection contains items, you can use the button **Update selected timelines**

## Publish changes
Once you've updated Timeline controls successfully, you can use the button **Publish tables** to publish changes
