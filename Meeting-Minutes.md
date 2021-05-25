### May 19 2021 Andrei, Ross, Seb

* Card visual design
  * Images posted in concept art page

Changes needed:

nameplate metal border -- add surface details

image border -- U shaped ornate metal border, thin, metal holders for gems

description -- make concave

background -- add tint depending on card type, ornate indents

gems -- larger, closer to centre

***

### May 19 2021 Simeon, Andrei, Ross, Seb, Carlos

*Sprint Retro, sprint planning, backlog grooming.

***

### May 5 2021 Andrei, Ross, Seb, Carlos

* discussed level generation
  * rooms will be premade and exits will be donoted by codes that can be checked to see if they line up
  * tree architecture
  * https://github.com/AndreiBaetica/Dungeoneer/issues/110
  * drawings: 
  * ![<Image not loading>](https://media.discordapp.net/attachments/801615495794262056/839657614119927838/unknown.png)
  * ![<Image not loading>](https://media.discordapp.net/attachments/801615495794262056/839658854199590932/unknown.png)


* cleaned issue board

Sprint Retro

Andrei
* finished dynamic lighting and effects spikes

***

### April 29 2021 Andrei, Ross, Seb

Summer Planning

Summer MVP

* Create our basic gameplay loop
   * generate 4 basic rooms, then the boss room, then send the player to the home base
   * enemies powering up
   * a boss
* equipables
* card system template
* title screen
* options
* game over screen


Standup

Andrei

* looking at particle systems and dynamic lighting
* leaving sprite normalmaps for later as they are time consuming

Seb

* working on pouch collision bug
* will work on creating a template for the cards

Ross

* Out for this sprint as away from computer

Carlos

* Testing merge tool


***

### April 21 2021 Andrei, Ross, Seb, Simeon (Stakeholder)

* Sprint retro & Sprint planning
* Planned day-long meeting next week to discuss gameplay and art direction

***

### April 14 2021 Andrei, Ross, Seb, Martin Brisson (Stakeholder)

* Discussed progress so far.
* Agreed on continuing to meet once a month during the summer (next meeting May 26th).
* Gave us game suggestions that we should take a look at for inspiration for specific mechanics.
* Gave us an idea for an energy system that could add more skill expression in the game. (arc the lad twilight of the spirits, valkyria chronicles)
* Made us rethink our whole skill vs exploration aspects of the game and the impact that each aspect would have on the final product.
* Agreed to have an official meeting soon to talk about this skill vs exploration subject in depth and come up with a plan that will be required to pursue further development of the dungeon side of the game and it's random generation of the rooms.

***

### April 6 2021 Andrei, Ross, Seb, Carlos

* Discuss architecture to recreate our archiutecture diagram
* Came together to knowledge transfer the architecture of what we've been working on

***

### April 5 2021 Andrei, Ross, Seb, Carlos

Standup

Andrei
* PR for gameloop soon
* No time to import blue guy sprite, we will use the bandit sprite for both AI and player for demo
* will work on populate map afterward to set up scenes for presentation

Carlos
* continue looking into merging tool

Seb
* windows user got corrupted :(
* PR comments have been addressed today, PR to be merged today

Ross
* wrote up and updated repo wiki
* working on github actions CI integration

Plans before sprint end
* Github release
* updated architecture diagram
* update sprites for demo
* merge sebs and andries prs

***

### Mar 31 2021 Andrei, Ross, Seb, Carlos, Martin Brisson (stakeholder)

* Met with second stake holder
* brought theme up to date with our project and progess
* recieved feedback and scheduled another meeting

***

### Mar 30 2021 Andrei, Ross, Seb, Carlos

Standup

Andrei
* Working on the gamemanager/game loop system
* Ran into unity architecture issues, needs more research

Ross
* Cleaning up the repos
* Adding to the wiki in prep for end of semester
* Creating more tickets to clean repo, add more testing, writup more wiki, add readmes

Seb
* Finished the ineventory system
* drag and drop items
* items can stack, can be deleted, or used

Carlos
* Working on implementing smart merge tool for unity scenes


***

### Mar 25 2021 Andrei, Ross, Seb, Carlos

* Knowledge transfer on attaching models to game objects
* Refined backlog
* Group PR merge conflict fixing

***

### Mar 24 2021 Andrei, Ross, Seb, Carlos, Simeon(stakeholder)

Meeting with stakeholder

* Sprint RetroSpective 
* Demo progress of past sprint
* Sprint planning meeting

***

### Mar 23 2021 Andrei, Ross, Seb, Carlos

* Discussed sprint progress
* Discussed Timer architecture
* Merged in AI
* Merged in Gridsystem(merge conflicts)
* Preparing to merge inventor

* discussed artsyle and camera (various character style prototypes pictured)
![<Image not loading>](https://media.discordapp.net/attachments/801615495794262056/824074825067790336/image.png?width=1089&height=676)

***

### Mar 18 2021 Andrei, Ross, Seb, Carlos

* Discussed ticket priority and planning for presentation prototype 
* Discussed sprint progress
* Seb demoed inventory progress
 ![](https://media.discordapp.net/attachments/789961804016386121/822217382331678770/unknown.png?width=1365&height=676)

***

### Mar 16 2021 Andrei, Ross, Seb, Carlos
Weekly Standup

Andrei
* Continued making 3D models. almost done with it.

Currently working on:

* Looking for a way to create the merchants’ tent without having too many polygons which creates performance problems.
* Will start working on the player attack once the 3D models are done.

Seb

* Finished creating the chest object. It now has a collision range, and the player can interact with it by left clicking it if they are on the neighbouring squares. 

Currently working on:

* Will make the UI for the chest inventory.
* Planning on implementing the inventory logic for the player and the chest. Going to require adding the logic to transfer items from one to the other.

Ross

Currently working on:

* Finish the barrel 3D model that will be used for the chest object.
* Finish the building’s roofs models.
* Want to finish up with the grid system (clean up)
* Going to investigate using circle ci to start doing some unit testing.

Carlos

* Made code for the turn controller used for the player and the enemies. (Similar to the timer system ticket).
* Showed demo of the ai following the player.

Currently working on:

* Planning on creating a pull request if his branch will be up to date and not conflicting with master.

***

### Mar 14 2021 Andrei, Ross, Simeon (stakeholder)
Stakeholder meeting

 * Introduced Siomeon to project, and explained goals for the next month.
 * Simeon will be joining sprint retrospective meetings from now on.

***

### Mar 11 2021 Andrei, Ross, Seb, Carlos (late)
Weekly standup

Ross
* Ross is helping out with asset creation.
* Almost done visual grid system.
* Will implement timer system.

Seb
* Wil continue implementing inventory systems.

Andrei
* Will take one more week to finish asset creation.
* Will implement attack functionality afterwards.

Carlos
* Will finish first AI ticket today.
* Will implement damage indicator after.

Architecture discussion:

Grid system:
We will use this for two things only: Random level generation and the visal display of a grid around the player. All in world interactions will use raycasting to check positioning.

Inventory:
Abstract inventory, extend for implementation for player inventory and storage (chests, corpses, etc.). Inventory will be a component for each game object that has one.

Player:
Separate movement and player stats into separate classes.

***

### Mar 03 2021 Andrei, Ross, Sebastien, Carlos
Weekly Standup

Seb
* Inventory mostly done, but it needs a real-world implementation to test properly. Will work on adding a chest that the player can interact with. Will likely take rest of sprint.

Ross
* Continuing work with grid system, binding grid to player object, and improving rendering of player.

Andrei
* Vertical movement system done. Spending rest of sprint making 3D assets.

Carlos
* Implemented base AI behaviour. PR in a day or two from now.

General Discussion
* Improve PR reviewing
* Discussed details of inventory management
* Discussed potential stakeholders

***

### Feb 24 2021 Andrei, Ross, Sebastien
Weekly Standup

Ross
* Created PR for Base Grid System
* Will continue working though gridsystem tickets
   * matching player movement to grid
   * drawing the grid on the map

Andrei
* PR for terrain will be out today, including terrain and textures
* Learning 3D modeling
* Taking Verticality movement ticket

Seb
* Inventory System is amost done
* Planning to start card design afterwards

Carlos
* _official warning given to carlos about project participation so far_

General 
* Disussion on lighting/day night cycle
* Discussion on how the player will interact with grid

ScreenShot of Current Build
![<Image not loading>](https://media.discordapp.net/attachments/801615495794262056/814262247748665384/unknown.png)

***

### Feb 17 2021 Andrei, Ross, Sebastien, Carlos(late)
Weekly Standup

Andei
* Completed Grass, sand, dirt textures for first map
* Holding off on merging until we have a terrain to put them on
* Rest of sprint: Finalize terrain, and take remaining time to learn 3d modelling for next sprint

Ross
* Worked on Grid System ticket
* Rest of sprint: Continue working on grid system, as it turns out to be a larger ticket than anticipated

Seb
* Finished mana bar 
* pushing back work on status effects until we have a use for them in game
* Rest of sprint: work on inventory system

Carlos
* Will contnue working on AI ticket this sprint
* Rest of sprint: Complete the timer system ticket

General Discussion 
* Need to investigate unity movement system https://docs.unity3d.com/ScriptReference/Input.html
* Grid System vs ray casting 
  * use ray casting for hitbox detection and have combat/enemies/ai on the grid system
* Switched to two-week sprints instead of one-week

***

### Feb 10 2021 Ross, Sebastien, Andrei, Carlos(late)
Weekly Standup

Ross
* Completed Sprite Issue
* Created Grid System Epic/Project Board
* Started work on grid system ticket

Sebastien
* Completed UI HP Bar issue
* making mockup UI screen
* Creating tickets for UI elements in UI project board
* Will continue working through UI tickets

Andrei
* Discussed texture rendering and style
* Researched texture making and HDRP rendering
* Start ticket to create first level textures

Carlos
* Continuing working on AI Ticket
* AI moves with player at the moment
* AI needs to pathtrace to player

General
* We discussed the UI designs
* Discussed grid system
  * How it will impact movement
  * How we can use it to render the minimap


***

### Feb 3 2021 Ross, Andrei, Carlos
Weekly Standup

Ross
* Working on Sprite import ticket
* Using unity sprite 2D package
* Tesing out basic sprite animation

Andei
* Working on First Level Epic
* Creating first 3D Level
* Learning and Using 3D terrain, meshes, etc in Unity
* Tentative estimate of one month to epic completion

Carlos
* Assigned AI Ticket has not been started yet
* Committed to finishing AI Ticket by end of week

Sebastien (slack update)
* Working on UI Ticket
* Implementing basic UI, inclusing a health bar linked to player health

General Discussion
* Discussed using Unity Shader Graph Package for advanced lighting later in the project
* Further discusses art direction
* Discussed the option to switch from Kanban to Sprints

***

### Jan 30 2021 Sebastien, Ross, Andrei
* Discussed Gameplay
* Discussed initial goal of project
  * initial level that will teach the player the game
>   Starting Area / Tutorial:
>-	Movement
>-	Attack
>-	Deck
>-	Abilities
>-	Monsters
>-	Drops
>-	Inventory system
>-	Gear system
>-	Stats system
>-	Simple fetching quest (to unlock key and advance to dungeons)
>-	Ready to access the dungeon.
>Dungeon: Randomly Generated levels
>Push aside dungeon until the tutorial lobby area is done.

* Added more project boards to oraganize issues into epics


***

### Jan 26 2021 Sebastien, Ross, Andrei, Carlos(late)
* Hammered out inital requirements.
* Addressed ticket created by TA.
* Fixed repository as our .gitignore was too aggressive and causing build issues.

***

### Jan 21 2021 Sebastien, Ross, Andrei, Carlos(late)
* Created Kanban boards.
* Assigned Issues.
* Discussed movement system/look system. The player's facing is taken into account. When he tries to move in a direction he is not facing, he first rotates (this does not make the timer tick), and on the second button press moves. If he is already facing the correct direction, he moves on the first button press.
* found task for Carlos.

***

### Jan 20 2021 Sebastien, Ross, Andrei
* Successful import of the project to our computers.
* Sorted out initial git issues.
* tested initial movement system. Works.
* created Issues to work on.
* distributed tasks to work on.

Screenshot of initial build
![](https://media.discordapp.net/attachments/801615495794262056/801975237939691570/unknown.png)

***

### Jan 19 2021 Sebastien, Ross, Andrei, Carlos
* Discussed Initial goals
  * Base grid system to be started and worked on this week
  * Initial goal of player movement, basic enemy movment on a grid system
* UI Design talk, drafts
![](https://media.discordapp.net/attachments/789961804016386121/801222693563138078/unknown.png?width=1199&height=676)
![](https://media.discordapp.net/attachments/789961804016386121/801231035143946250/image_1.png?width=1118&height=676)

***

### Jan 13 2021 Sebastien, Ross, Andrei
* Talked about game design.
  * Player progresses through each level/floor.
  * Difficulty Increases each level/floor.
  * Player needs to fight a boss either (ideas).
    * At the end of each floor.
    * Every 5th floor.
    * Random Bosses.
  * Player will always start the run off with base stats.
     * Player gets stronger as they complete floors, reset when game over.
  * Player will unlock new cards as they complete runs.

* Discussion on 2D vs 3D .
  * Grid based and turn based combat.
      * 1 - turn system, enemies make a move when you do, similar to mystery dungeon style games.
      * Enemies AI - will constantly have next move queued up, will react to player actions.
  * 2d Sprites on a 3d map.
      * 3d map will be spilt by a grid overlay in which player can move on.

* Inspirations

[Fire Emblem](https://gamesites.nintendo.com.au/fire-emblem-awakening/fire-emblem-awakening/gameplay-battles-coop.html) - Grid based combat on a 3d World

 ![](https://media.discordapp.net/attachments/789961804016386121/799031514293075998/gameplay-img5.png)

[Slay the Spire](https://store.steampowered.com/app/646570/Slay_the_Spire/) - Card based combat

![](https://cdn.geekwire.com/wp-content/uploads/2018/02/SlayTheSpire-2018-01-26-15-03-54-16-630x354.jpg)

[Octopath Traveller](https://store.steampowered.com/app/921570/OCTOPATH_TRAVELER/) - 2d sprites on a 3d world - dynamic lighting and effects

![](https://media.discordapp.net/attachments/789961804016386121/799033273221120031/octopath_traveler_prequel_mobile.png)

***

### Dec 19 2020 Sebastien, Ross, Andrei
* Introductions.
* Agree on development using the Unity Engine.
* Went over Project Proposal.
* Started Idea Brainstormming. Nothing set in stone yet, more TBD in next meeting.


***
