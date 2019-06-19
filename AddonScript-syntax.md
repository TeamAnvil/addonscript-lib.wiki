AddonScript uses the JSON format.

```
{
  "name": "Example Addon", //The name of the addon
  "id": "exampleaddon", //The id of the addon
  "type": "addon", //The type of the addon (for instance addon, mod, plugin or resourcepack)
  "extScript": "http://example.com/example.json", //External AddonScript (optional, can be used for external updates)
  "versions": [
   //Place version components here for specific versions
  ],
  "contributors": [
   //Place contributor components here for addon contributors
  ],
  "repositories": [
   //Place repository components here for maven repositories
  ]
}
```
