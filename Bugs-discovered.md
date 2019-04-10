# Bugs discovered

1. The case sensitive bugs that occurred from converting VB to C# e.g VK_ESCAPE instead of vk_ESCAPE
2. Removing redundant code after conversion e.g. throw new followed by break; (remove break)
3. Missing method contexts. e.g GameFont(). Should be GameResources.GameFont()
4. Incorrect use of indexing. e.g _menuStructure[menu](i) instead of _menuStructure[menu][i]
5. Missing implementation in switch case and duplicate switch case
6. Missing the access to SwinGameSDK
7. Missing initialization of the variable
8. Incorrect implementation of the interface
9. Missing or incorrect modifier to the methods. eg. static
10. Redundant code that prevents implementation

# Resolved bugs

## Lim Jia Lok Resolved Bugs

**1. Fixed the case sensitive bugs that occurred from converting VB to C#**
<br/>
<br/>
* Bugs in DeploymentController class
![VK2](https://user-images.githubusercontent.com/48543482/55854762-3ee71900-5b98-11e9-9d44-876a08f86dbe.PNG)
<br/>
<br/>

* Fixed
![VK](https://user-images.githubusercontent.com/48543482/55854761-3e4e8280-5b98-11e9-94a3-e1b35bb210f3.PNG)
<br/>
<br/>

* Fixed case sensitive in SeaGrid
![case sensitive](https://user-images.githubusercontent.com/48543482/55854767-3f7faf80-5b98-11e9-9d68-6efb334f3e48.PNG)
<br/>
<br/>


**2. Removing redundant code after conversion e.g. throw new followed by break; (remove break)**
 <br/>
<br/>
* Redundant code in AIHardPlayer class
![remove redundant](https://user-images.githubusercontent.com/48543482/55854759-3e4e8280-5b98-11e9-8ecf-6743dfd5877e.PNG)
 <br/>
<br/>

* Fixed
![remove2](https://user-images.githubusercontent.com/48543482/55854760-3e4e8280-5b98-11e9-8a42-41e408910ca0.PNG)
<br/>
<br/>


**3. Missing method contexts. e.g GameFont(). Should be GameResources.GameFont()**
<br/>
<br/>
Adding in 
<br/>
<br/>
* using static HighScoreController;
* using static MenuController;
* using static DeploymentController;
* using static DiscoveryController;
* using static UtilityFunctions;
* using static EndingGameController;
* using static GameResources; 
<br/>
<br/>
for MenuController class, UtilityFunctions class

<br/>
<br/>

**4. Fix incorrect use of indexing**
 
<br/>
<br/>
* Fixed the indexing bug in MenuController class.
![array fix](https://user-images.githubusercontent.com/48543482/55854763-3ee71900-5b98-11e9-85fa-6fe4a1a98fd5.PNG)

<br/>
<br/>

**5. Fix the access to SwinGameSDK**
<br/>
<br/>
Adding ‘using SwinGameSDK;’ to some classes.
<br/>
<br/>

**6. Fix missing initialization of the variable**
<br/>
<br/>
 
* Initialise the fillColor variable in UtilityFunction class
![initilaise](https://user-images.githubusercontent.com/48543482/55854756-3db5ec00-5b98-11e9-9494-568130f62910.PNG)
<br/>
<br/>

**7.  Fix incorrect implementation of the interface**
![interface](https://user-images.githubusercontent.com/48543482/55854757-3db5ec00-5b98-11e9-83a4-cc2fe0dc6e3d.PNG)



**8. Fix missing or incorrect modifier to the methods**
 ![Capture](https://user-images.githubusercontent.com/48543482/55854764-3ee71900-5b98-11e9-88a3-82242a73c92c.PNG)
 


**9.  Fix missing implementation in switch case and duplicate switch case (Requires revisit)**
![imple](https://user-images.githubusercontent.com/48543482/55854754-3db5ec00-5b98-11e9-88d3-db111ade3664.PNG)

## Aldalton Choo Resolved Bugs

**1. Bugs that I have fixed in HighScoreController file by deleting .Item as in the current context it is not used to access the index in C# and also adding in the files being used at the top.**
![Fix bugs in HighScoreController](https://user-images.githubusercontent.com/48203082/55857364-7e653380-5b9f-11e9-82fe-b70360a526ba.PNG)

**2. Bugs that I have fixed in Discovery Controller by adding the necessary files that is being used by the DiscoveryController file.**
![Fix Bugs in Discovery Controller](https://user-images.githubusercontent.com/48203082/55857423-b7050d00-5b9f-11e9-80d4-957d4579cd5b.PNG)

**3. Bugs that I have fixed in EndingGameController by adding the necessary files that is being used by the EndingGameController file**
![Fix Bugs in EndingGameController](https://user-images.githubusercontent.com/48203082/55857450-c84e1980-5b9f-11e9-8edc-e1a1b216a7a7.PNG)

**4. Bugs that I have fixed in GameLogic by adding the necessary files that is being used by the GameLogic file.**
![Fix Bugs in GameLogic](https://user-images.githubusercontent.com/48203082/55857497-e451bb00-5b9f-11e9-9d67-1faabb72f314.PNG)

**5. Fixed bugs in AI player file by adding the parentheses at the end of SwinGame.WindowCloseRequested to call the method properly.**
![Bug fix in AllPlayer file](https://user-images.githubusercontent.com/48203082/55857523-f6cbf480-5b9f-11e9-9850-1e58aa890152.PNG)

**6. Fixed bugs in player file by removing the .Item as in the current context it is not used to access the index in C#**
![Error in player cs file](https://user-images.githubusercontent.com/48203082/55857576-0b0ff180-5ba0-11e9-9f59-e8ee4b454476.PNG)

**7. Fixed Bugs in ship file by adding an (int) in front of _shipName because we are trying to convert a string into an int into _sizeOfShip.**
![Bug fix in ship file](https://user-images.githubusercontent.com/48203082/55857670-4b6f6f80-5ba0-11e9-8c40-f85ebe8f8929.PNG)

## Marc Chai Resolved Bugs

**1. I have fixed in the bug in GameController file where references for functions cannot be found by adding the necessary files needed to reference other classes.**

![image](https://user-images.githubusercontent.com/39506889/55859719-35b07900-5ba5-11e9-8bd5-0d4f652b9009.png)
![image](https://user-images.githubusercontent.com/39506889/55859811-67294480-5ba5-11e9-86b5-30c22bb0fc23.png)

**2. I have fixed the _Ships object initialiser by changing it to static.**
![image](https://user-images.githubusercontent.com/39506889/55860170-3564ad80-5ba6-11e9-9195-dd0465e7d9c5.png)

**3. I have fixed the bug in SeaGrid that was hindering its implementation in other classes by removing the row and col getters.**
![image](https://user-images.githubusercontent.com/39506889/55860422-c6d41f80-5ba6-11e9-8ce0-a5026f6cb713.png)

**4. I have fixed the bug in SeaGridAdapter where the declaaration of TileView was bugged because of the row and col that were previously in SeaGrid.**
![image](https://user-images.githubusercontent.com/39506889/55860531-0ac72480-5ba7-11e9-8b09-427f7c43b2f0.png)

# Unresolved bugs

## Team Unresolved Bugs

**1. SwinGameSDK not working and throwing exceptions when trying to run the program.**
![image](https://user-images.githubusercontent.com/39506889/55861309-aefd9b00-5ba8-11e9-92e4-43c65214578e.png)

## Marc Chai Unresolved Bugs

**1. Score boards not showing and board not functioning properly when clicking on a specific grid.**

**2. Same sound effects for both AI and players.**







