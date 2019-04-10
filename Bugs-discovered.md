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

##Lim Jia Lok Resolved Bugs
