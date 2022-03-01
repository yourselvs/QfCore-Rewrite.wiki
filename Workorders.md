# Commands
* `/workorder` `/wo`
  * Both of these commands display the interface to complete workorders
* `/wo reload`
  * Reloads workorders from config file
* `/wo list [category (optional)]` 
  * Lists workorders that are loaded into the system
  * Adding a category parameter filters to workorders that have that category/subcategory
  * Categories can include
    * Nobility
    * Tradesman
    * Clergy
    * Soldier

Both of these commands open up the workorder interface.

# Interfaces

![image](https://user-images.githubusercontent.com/14335486/156106188-991dbdc2-c9bf-40c0-8534-e2f884269fe4.png)

Work orders appear with their icons. Below are the status of the workorder
* **White** means the workorder is available, player doesn't have materials
* **Green** means the workorder is available, player has materials
* **Red** means the workorder is unavailable because the user completed it recently

# Config files

### config_workorders.yml

Object structure: workorder.[workorder name].[workorder property]
Workorder properties:
| **Property Name** | **Contents**                                         |
|-------------------|------------------------------------------------------|
| name              | Text, allows color codes                             |
| descr             | Text, allows color codes                             |
| active            | "none" \| "all"                                      |
| icon              | Material name                                        |
| reward            | Money: "$#,###"                                      |
| coolId            | Text, unique id for this workorder, start with "wo-" |
| coolTime          | Time: "##h ##m"                                      |
| category          | Text                                                 |
| subcategory       | Text                                                 |
| reqMat            | List of "# [Material name]"                          |
| reqDescr          | List of strings, allows color codes                  |


