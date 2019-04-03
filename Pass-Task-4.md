# Meeting Agenda
Date/Location: 28/3/19 at 15:30 at Swinburne University of Technology in A302

## Information Updates/Reminders
* The next two weeks are going to be about understanding the
legacy Battleship code base so that we can plan for the work to
fix and improve it.
* Everyone should be able to use git, github wiki’s and Trello.
Ask for help if that’s a problem.
* We’ll be using toggl.com to keep track of time.
* The Programming Help Desk (Room E620) is available to help us with
programming for this unit.

## General Items

* Each of the members have to download the code and make sure it can run on their machine

* Each member require a github account

* Required to create wiki page to record the details


## Decisions Needed
* None (only general items requiring Actions this week)
* Everyone needs to download the old code and make sure they can
run it.
* Need a Trello board created for this project and team. Actions
and other details will be posted there. Columns used need to be
decided. Someone needs to create and invite other team members.
* Need a Toggl team project to track the time the team uses.
Someone needs to create and invite team members (using email
addresses). We need to decide what activities to track.
* Need a github account for this project. (Project from last task
can be used if suitable.) Existing code base can be added.
* Need github wiki pages to document project details.
* Need to find and list functional issues. What works the way it
should and what does not? Put on wiki.
* Need a list of all the files, and what each file is for
(description). Decide where this is stored. Put in wiki
* Are some files (code or resources) not being used or not needed?
Create a list and share on wiki.
* What tools we can use to convert VB code to C# code? Someone (or
several) people should investigate and report back next meeting so
we can decide and then do the work of converting.
* What coding standards should we used for the project? Need
someone (or several) people to investigate and report back at the
next meeting so that we can decide.
* Are there any obvious TODO, BUG or FIXME comments in the code
base that we should know about? Someone should check and report.
* How much of the code has been documented, and once converted
what needs to be done. Someone should investigate and report.
* A list should be created to keep track of extensions ideas and
new features that could be added (not bugs to fix). The work
should not be done at this stage.

# Meeting Minutes
Date/Location: 28/3/19 at Swinburne University of Technology in A302

Attendees: Marc Chai, Lim Jia Lok, Aldalton Choo

Start Time: [2:30 p.m.]

End Time: [3:30 p.m.]

## Decisions
* None (only general items requiring Actions this week)
* AC, MC and LL needs to download the old code and make sure they can
run it.
* LL will create a Trello board created for this project and team. Actions
and other details will be posted there. Columns used is decided by LL.
* AC will create a Toggl team project to track the time the team uses.
AC will invite team members (using email
addresses). Activities tracked will be decided by each individual group members based on the task assigned to them.
* AC, LL and MC will create a github account for this project. (Project from last task
can be used if suitable.) Existing code base can be added.
* MC will create the github wiki pages to document project details.
* LL will find and list functional issues. What works the way it
should and what does not and put it on wiki.
* AC will list all the files, and what each file is for
(description). Decide where this is stored. Put in wiki
* AC will decide if some files (code or resources) not being used or not needed?
Create a list and share on wiki.
* What tools we can use to convert VB code to C# code? AC and LL will investigate and report back next meeting so
we can decide and then do the work of converting.
* What coding standards should we used for the project? MC will investigate and report back at the
next meeting so that we can decide.
* How much of the code has been documented, and once converted
what needs to be done.LL will investigate and report.
* LL will create a list to keep track of extensions ideas and
new features that could be added (not bugs to fix). The work
should not be done at this stage.

## Actions
* 28-3 Marc will create a new GitHub page and invite the other members
* 28-3 Lim Jia Lok will create a trello board and invite the other members
* 28-3 Aldalton will create a Toggl page and invite the other members
* 01-3 Marc will be researching the coding standards
* 02-4 Marc will create a wiki page to record any findings
* 02-4 Aldaton will remove any unneeded files
* 02-4 Lim Jia Lok will be testing to run the game
* 02-4 Lim Jia Lok will be checking the functionality of the game and list missing functionality
* 02-4 Lim Jia Lok will be checking for bugs of the game and list the bugs
* 03-4 Aldalton will be researching tools needed to convert VB code to C# and Lim Jia Lok will be coverting the VB code to C# code
* 03-4 All members have to report on their findings in the wiki.


# Coding Standards
* Class names and method names use PascalCasing

* Method arguments and local variables use camelCasing

* Hungarian notation and SCREAMING CAPS should not be used

* Abbreviations should be avoided unless commonly used (such as ID,XML,FTP, etc)

* Abbreviations that are 3 characters or more should use PascalCasing

* Avoid underscores unless it is to prefix static variables with underscore (_customerId)

* Class names should be nouns 

* Source files should be named according to their main classes

* Namespaces should be organised with a clear structure

* Curly braces can either be in the same line OR vertically aligned throughout the code, as long as it is consistent

* Static variables should be at the very top of the class, with all member variables below it

* Singular names should be used for enumerations

* Enumeration names should not have any suffixes or prefixes

## List of files and descriptions

All these files can be found in the battleships file downloaded from blackboard:

  bin file contains:

    nothing 
    
  lib file contains:

    1. godly file

    2. mac file

    3. sdl13 file

    4. win file
    5. cygpath file

    6. Swingame.dll (application extension)

    7. Swingame.dll (Microsoft access database)


  Resources file contains:

    1. animations file (contains the animation required for the battleship game)

    2. bundles file (contains the bundles file needed to load the game like splash animation for startup and images)

    3. fonts file (contains the fonts used by the battleship game)

    4. images file (contains the images used by battleship game)

    5. panels file (contains the panels used by battleship game)

    6. sounds file (contains the sounds used by battleship game)

    7. highscores file (text document, contains all the highscores made by players playing the game)

    8. SwinGame.icns (ICNS File)

    9. SwinGame (Icon file)

  Src file contains:

    1. Model file (contains VB files created in visual basic language to create models used by battleship game)

    2. DeploymentController.vb (VB file - project item file created in Visual Basic language)

    3. DiscoveryController.vb (VB file - project item file created in Visual Basic language)

    4. EndingGameController.vb (VB file - project item file created in Visual Basic language)

    5. GameController.vb (VB file - project item file created in Visual Basic language)

    6. GameLogic.vb (VB file - project item file created in Visual Basic language)

    7. GameResources.vb (VB file - project item file created in Visual Basic language)

    8. GameState.vb (VB file - project item file created in Visual Basic language)

    9. HighScoreController.vb (VB file - project item file created in Visual Basic language)

    10. MenuController.vb (VB file - project item file created in Visual Basic language)

    11. UtilityFUnctions (VB file - project item file created in Visual Basic language)

    
   tmp file contains:

    nothing
    
   .gitignore file (it is used to tell git to ignore which files to avoid commiting transient files)

   build.sh (used to trigger build process)

   clean.sh (used to trigger clean process)

   contributors (text document- contains the names of contributors who created the battleship game)

   out (text document- shows the IDE used and version used and also where the save file is)

   README ( Contains the instruction needed to run the battleship game)

   run.sh (used to trigger run process)

## Finding non-related files to battleship and deleting them

* Bin file found in battleship file is not related because it is empty and is deleted

* tmp file found in battleship file is not related becuase it is empty and is deleted

## Known Bugs
1. Play buttons disappear 
* During the ship placement phase, the play button disappears sometimes

2. The arrow button is incorrect
* During the ship placement phase, when clicking on the button that says points to the right, it moves the ship to the left instead.

3. The board is out of bounds
* When clicking beyond the board at the top in the ship placement, it still places the ship. Therefore, it can be infer that the board is out of bound at the top. The other side are all alright.

4. The board is not functioning properly when clicking on a specific grid
* When clicking a specific grid on the board, the ship will not be placed at the exact same location where it is clicked but be put 3 grid below or above it.

5. The Y coordinates are wrongly labelled
* The Y coordinates are wrong as when clicking at the coordinate (0,0), it gives out (0,9) instead.

6. No scores for the player
* There is no score screen when playing the game

## Functionality issues / missing

1. No surrender and quit button in the playing interface
* It is unclear how to surrender or quit. This because there are no prompts in the playing screen and can only quit or surrender when pressing escape button

2. Different colours for the AI
* In the preview board for the AI, it was unclear whether it was your own board or the AI. The AI should get a different colour board or when shooting colour the grid differently than the player

3. No highlights for the difficulty chosen
* When choosing difficulty, it does not highlight the current difficulty and chosen difficulty, making it confusing which difficulty is chosen.

4. Different sound effect for both AI and player
* When shooting the grid, the sound effect that plays are the same for both players. Thus, it is confusing on who is shooting as there is no difference in the sound effect.


