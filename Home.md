# Welcome to the Modpack Presets Wiki!


example json file

```json
{
  "presets": [
    {
      "name": "Performance Mode",
      "options": [
        {
          "name": "Low Graphics",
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
            "particles": "MINIMAL"
          }
        },
        {
          "name": "Medium Graphics",
          "enableMods": [
            "Shadermod",
            "GraphicsMod"
          ],
          "disableMods": [],
          "modConfigs": {},
          "gameSettings": {
            "renderDistance": "12",
            "particles": "DECREASED"
          }
        }
      ]
    },
    {
      "name": "Game Modes",
      "options": [
        {
          "name": "Creative Mode",
          "enableMods": [
            "worldedit",
            "buildingtools"
          ],
          "disableMods": [
            "hungeroverhaul",
            "hardcoremode"
          ],
          "modConfigs": {},
          "gameSettings": {}
        },
        {
          "name": "Hardcore Survival",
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
            "difficulty": "HARD"
          }
        }
      ]
    }
  ]
}
```