# Bugs during conversion
## SwinGameSDK not working

1. The case sensitive bugs that occurred from converting VB to C# e.g VK_ESCAPE instead of vk_ESCAPE
2. Removing redundant code after conversion e.g. throw new followed by break; (remove break)
3. Missing method contexts. e.g GameFont(). Should be GameResources.GameFont()
4. Incorrect use of indexing. e.g _menuStructure[menu](i) instead of _menuStructure[menu][i]
5. Missing implementation in switch case and duplicate switch case
6. Missing the access to SwinGameSDK
7. Missing initialization of the variable
8. Incorrect implementation of the interface
9. Missing or incorrect modifier to the methods. eg. static

# Resolved bugs

## Lim Jia Lok Resolved Bugs

1. Fixed the case sensitive bugs that occurred from converting VB to C#
 
Bugs in DeploymentController class
![VK2](https://user-images.githubusercontent.com/48543482/55854762-3ee71900-5b98-11e9-9d44-876a08f86dbe.PNG)

Fixed
![VK](https://user-images.githubusercontent.com/48543482/55854761-3e4e8280-5b98-11e9-94a3-e1b35bb210f3.PNG)


 
Fixed case sensitive in SeaGrid

2. Removing redundant code after conversion e.g. throw new followed by break; (remove break)
 
Redundant code in AIHardPlayer class
 
Fixed
3. Missing method contexts. e.g GameFont(). Should be GameResources.GameFont()
Adding in 
using static HighScoreController;
using static MenuController;
using static DeploymentController;
using static DiscoveryController;
using static UtilityFunctions;
using static EndingGameController;
using static GameResources; 

for MenuController class, UtilityFunctions class
4. Fix incorrect use of indexing
 
Fixed the indexing bug in MenuController class.

5. Fix the acess to SwinGameSDK
Adding ‘using SwinGameSDK;’ to some classes.

6. Fix missing initialization of the variable
 
Initialise the fillColor variable in UtilityFunction class

7.  Fix incorrect implementation of the interface
 

8. Fix missing or incorrect modifier to the methods
 


9.  Fix missing implementation in switch case and duplicate switch case (Requires revisit)
 




