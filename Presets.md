# Presets

"presets" is a list of presets all of which can have a name and a set of options

```json
"presets": [
  {
    "name": "something",
    "options" []
  },
  { 
    "name": "something else",
    "options" []
  }

]
```

# Name
"name" takes a string that will show up as the name of a preset or an option in game
```json
"name": "a preset name"
```

# Options
"options" is a list that allows to specify options that will be changed with the preset

```json
"options": [
        {
          "name": "Option name",
          "imagePath": "image.png",
          "enableMods": [
            "ModName"
          ],
          "disableMods": [
            "AnotherModName"
          ],
          "modConfigs": {},
          "gameSettings": {
            "renderDistance": "8"
          }
        },
        {
          "name": "Another Option Name",
          "imagePath": "",
          "enableMods": [],
          "disableMods": [],
          "modConfigs": {},
          "gameSettings": {}
        }
      ]
```

# Image Path
"imagePath" lets you specify a tooltip image to the preset
when you first run the game a preset_images folder will appear in the config folder, put a png or jpg image there and specify it in the path
```json
"imagePath": "image.png"
```

# Enable/Disable Mods
"enableMods" and "disableMods" are lists that let you define what mods to toggle for the preset option
```json
"enableMods": [
  "modName",
  "anotherModName"
]
```

# Mod Configs
"modConfigs" is a nested object that lets you change mod configs
```json
"modConfigs": {
  "optifine": {
    "renderDistance": "8",
    "maxFps": "60",
    "clouds": "false"
  },
  "jei": {
    "maxColumns": "9",
    "maxRows": "6"
  }
}
```

# Game Settings
"gameSettings" is an object that lets you change vanilla minecraft settings
```json
"gameSettings": {
  "renderDistance": "16",
  "particles": "MINIMAL"
}
```



