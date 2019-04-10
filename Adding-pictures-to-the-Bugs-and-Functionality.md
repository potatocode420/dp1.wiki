## Known Bugs (Added Picture)
1. Play buttons disappear 
* During the ship placement phase, the play button disappears sometimes
![Play](https://user-images.githubusercontent.com/48543482/55861701-7d390400-5ba9-11e9-915e-7f4705cd8eda.png)


2. The arrow button is incorrect
* During the ship placement phase, when clicking on the button that says points to the right, it moves the ship to the left instead.
![Arrow](https://user-images.githubusercontent.com/48543482/55861647-61356280-5ba9-11e9-9220-28d6484a99fa.png)


3. The board is out of bounds
* When clicking beyond the board at the top in the ship placement, it still places the ship. Therefore, it can be infer that the board is out of bound at the top. The other side are all alright.
![Bound](https://user-images.githubusercontent.com/48543482/55861650-62668f80-5ba9-11e9-9b75-60391c9b75ba.png)



4. The board is not functioning properly when clicking on a specific grid
* When clicking a specific grid on the board, the ship will not be placed at the exact same location where it is clicked but be put 3 grid below or above it.
![Grid](https://user-images.githubusercontent.com/48543482/55861668-6abeca80-5ba9-11e9-8beb-9634576a9f98.png)


5. The Y coordinates are wrongly labelled
* The Y coordinates are wrong as when clicking at the coordinate (0,0), it gives out (0,9) instead.
![Coordinate](https://user-images.githubusercontent.com/48543482/55861654-64305300-5ba9-11e9-9d91-dc3eee6b0a56.png)


6. No scores for the player
* There is no score screen when playing the game
![Score](https://user-images.githubusercontent.com/48543482/55861705-7f02c780-5ba9-11e9-8b47-ae9a7ad61763.png)


## Functionality issues / missing (Added Picture)

1. No surrender and quit button in the playing interface
* It is unclear how to surrender or quit. This because there are no prompts in the playing screen and can only quit or surrender when pressing escape button
![Surrender](https://user-images.githubusercontent.com/48543482/55861713-82964e80-5ba9-11e9-9070-62eb480576ba.png)



2. Different colours for the AI
* In the preview board for the AI, it was unclear whether it was your own board or the AI. The AI should get a different colour board or when shooting colour the grid differently than the player
![AI](https://user-images.githubusercontent.com/48543482/55861643-5e3a7200-5ba9-11e9-9112-e11edfcc7dd9.png)



3. No highlights for the difficulty chosen
* When choosing difficulty, it does not highlight the current difficulty and chosen difficulty, making it confusing which difficulty is chosen.
![Difficulty](https://user-images.githubusercontent.com/48543482/55861662-6692ad00-5ba9-11e9-82bd-183719dca67a.png)


4. Different sound effect for both AI and player
* When shooting the grid, the sound effect that plays are the same for both players. Thus, it is confusing on who is shooting as there is no difference in the sound effect.
