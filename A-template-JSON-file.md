```json
{
  "presets": [
    {
      "name": "Preset Name",
      "description": "Short description shown below the preset name",
      "options": [
        {
          "name": "Option Name",
          "description": "Short description shown below the option name",
          "imagePath": "image.png",
          "enableMods": ["modid"],
          "disableMods": ["modid"],
          "modConfigs": {
            "modid": {
              "setting_key": "value"
            }
          },
          "gameSettings": {
            "renderDistance": "12",
            "entityShadows": "true",
            "fov": "90",
            "gamma": "0.5",
            "fullscreen": "false"
          },
          "enableResourcePacks": ["pack_name.zip"],
          "disableResourcePacks": ["pack_name"],
          "enableDataPacks": ["datapack_name"],
          "disableDataPacks": ["datapack_name"]
        }
      ]
    }
  ]
}
```