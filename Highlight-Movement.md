# Table of Contents
* [Description](https://github.com/gac-research-club/adefagia-dev/wiki/Highlight-Movement#Description)
* [Properties](https://github.com/gac-research-club/adefagia-dev/wiki/Highlight-Movement#Properties)
* [Public Method](https://github.com/gac-research-club/adefagia-dev/wiki/Highlight-Movement#Public-Method)
## Description
This class contains methods for handling all types of highlight movements when the robot is on moving or attacking.
## Properties
|Parameter|Description|
| ------------- |-------------|
|quadMove|Quad prefab when the robot is on moving.|
|quadAttack|Quad prefab when the robot is on attacking.|
|_tempHighlight|List of temporary highlight patterns. |
|_quad|The quad which will be spawned.|

## Public Method
|Name|Description|
| ------------- |-------------|
|Awake|Awake method to create _tempHighlight list of gameObject types.|
|SetSurroundMove|Method to create a three-by-three highlight pattern.|
|SetTankRow|Method to create a triangle-type highlight pattern.|
|SetDiamondSurroundMove|Method to create a diamond-type highlight pattern.|
|ThreeFrontRow|Method to create three grids highlight pattern in front of the robot.|
|GridHighlight|Method to instantiate quads from x and y coordinate and add them into the _tempHighlight list. |
|CleanHighlight|Method to destroy quads in _tempHighlight and clear the _tempHighlight list.|