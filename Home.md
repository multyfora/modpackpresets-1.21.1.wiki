# Welcome to the Modpack Presets Wiki!


example json file

```json
{
  "presets": [
    {
      "name": "Performance Mode",
      "description": "Optimize performance for different hardware tiers",
      "options": [
        {
          "name": "Low Graphics",
          "description": "Disables shaders, max performance",
          "imagePath": "GraphicsShowcase.png",
          "enableMods": [],
          "disableMods": [
            "Shadermod",
            "GraphicsMod"
          ],
          "modConfigs": {},
          "gameSettings": {
            "renderDistance": "8",
            "entityShadows": "false",
            "gamma": "1.0"
          },
          "enableResourcePacks": [],
          "disableResourcePacks": [],
          "enableDataPacks": [],
          "disableDataPacks": []
        },
        {
          "name": "Medium Graphics",
          "description": "Balanced performance and visuals",
          "enableMods": [
            "Shadermod",
            "GraphicsMod"
          ],
          "disableMods": [],
          "modConfigs": {},
          "gameSettings": {
            "renderDistance": "12",
            "entityShadows": "true",
            "gamma": "0.5"
          },
          "enableResourcePacks": [],
          "disableResourcePacks": [],
          "enableDataPacks": [],
          "disableDataPacks": []
        }
      ]
    },
    {
      "name": "Game Modes",
      "description": "Switch between creative building and hardcore survival",
      "options": [
        {
          "name": "Creative Mode",
          "description": "Building tools enabled, survival mechanics disabled",
          "enableMods": [
            "worldedit",
            "buildingtools"
          ],
          "disableMods": [
            "hungeroverhaul",
            "hardcoremode"
          ],
          "modConfigs": {},
          "gameSettings": {},
          "enableResourcePacks": [],
          "disableResourcePacks": [],
          "enableDataPacks": [],
          "disableDataPacks": []
        },
        {
          "name": "Hardcore Survival",
          "description": "Full survival experience with difficulty mods",
          "enableMods": [
            "hungeroverhaul",
            "hardcoremode",
            "realisticpain"
          ],
          "disableMods": [
            "worldedit"
          ],
          "modConfigs": {},
          "gameSettings": {
            "fullscreen": "true"
          },
          "enableResourcePacks": [],
          "disableResourcePacks": [],
          "enableDataPacks": [],
          "disableDataPacks": []
        }
      ]
    }
  ]
}
```