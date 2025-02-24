# Marble Quick Menu
- Collect all the frequently used scripts in one place, and you can create your own submodules and add it into the menu.
---
## Currently Avaliable Submodules

### Objects

#### OneClickBackup.py
- Backup all your selected objects with a suffix names "\_BAK\_{TIMESTAMP}" and move them to a new **EXCLUDED** collection.

### Export

#### VRCArmatureExporter.py
- List all the armatures in the scene, and you can export the armature you clicked to a `.FBX` file compatible with VRChat.
- `.FBX` files export settings reference: https://creators.vrchat.com/avatars/creating-your-first-avatar/#step-3---get-the-model-into-your-project

### Debug

#### SendError.py
- Just send an error message to you.

#### iamnotMQMmodule.py
- An example of what will happen if the `.py` file doesn't contain the `MQM_META` info.

## Create Your Own Submodules

- In current version you can add operators and submenus in your submodule to the Marble Quick Menu.

### Metainfo
- Your submodules should contain a metainfo dict names `MQM_META` with the following keys:
    ```Python
    MQM_META = {
    "name": __name__,
    # Name of the submodule, can be __name__ or any string.

    "category": "Objects",
    # Category in the menu to put the menu items. You can define any categories and it will be created automatically.

    "version": "0.0.1",
    # Version. Only shown in the Addon Preferences.

    "desc": "Backup selected objects",
    # Description. Only shown in the Addon Preferences.

    "classes": ["MQM_OT_backup_selected"],
    # List of classes to register.

    "menu_items": [
        "MQM_OT_backup_selected"
    ]
    # List of menu items to add to the menu. Only supports operators and submenus in current version.

    }
    ```