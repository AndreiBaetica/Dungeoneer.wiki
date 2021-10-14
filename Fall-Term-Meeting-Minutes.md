# Oct 14 2021 Andrei, Ross, Seb, Carlos

SEG4105 Pitches Presentation

Pitch 1 Inventory System

The Current inventory system is functional enough for the demo, so this is not entirely needed. Also, it could involve having to rewrite some old code which we would rather prioritize adding what we are still missing in the project for our first launch in 1 month.
The appetite is correct for the workload, small batch
The solution is attractive
Entices and keeps users engaged in the game
Might require a little bit of reworking existing code
This is not quite the right time as there are other better features we will need to work on to have a demo ready by the end of the semester.
The right people are currently unavailable for this work, as we will need all hands on deck for pitches 2 and 4.


Pitch 2: Loot System

The problem will add more content and incentive to our game
Adding lootable cards will positively contribute to the gameplay loop
The appetite makes sense, this is worth spending 3 weeks on, small batch
The solution is attractive and works with our current architecture and plan
Since this is an important issue and we need a demo of the product by the end of the term, the time is right for us.
Our group members/developers are available for this.

Pitch 3: N/A

Pitch 4: Combat System

Problem is important and core to our product
The current system is too barebones to have in the final version
This will fulfill our requirements and allow us to surpass our MVP
Appetite makes sense, small batch works best for us and for this problem
We do not have the time to devote 6 weeks to this sole issue, but it is definitely worth 3 weeks
Solution is simple but effective and will add more than enough to appease users
Since this is an important issue and we need a demo of the product by the end of the term, the time is right for us.
Our group members/developers are available for this.



=====


Q and A

Ross Presents Pitch 1:

Question:
Will the player be able to expand their inventory size midway through the game?

Answer:
No, that is out of scope for this problem at the time.

Question:
Will the player be able to Rotate items in the inventory

Answer: 
No, it will be easier to manage the inventory management difficulty if we keep the items static.


Question: Would we need to add more items to our collection before working on this?
Answer: Yes, and that would involve more dev time to make sure that those items are usable, which would extend the time needed to finish this pitch.


Andrei Presents Pitch 2:

Question:
Will we also be able to loot potions as well as cards?

Answer:
Yes, potions will be easy to add to the loot pool

Question: Will adding more lootable cards be included in this workload?

Answer:
Yes, we will include adding additional cards in our DOD


Question:
Will the player be able to discard the looted cards they pick up?

Answer:
Yes after the player has added a certain amount of cards to their deck they will be able to discard cards

Seb presents Pitch 4:

Question: would it be better to have armour just work as additional health that ticks down over time?
Answer: No, it’d be too easy to abuse. A damage reduction buff on the other hand promotes planning your route ahead of time and is more flexible for unique tactical opportunities.

Asked the questions at the top of the doc, see above for summary.



.=====

Winning Pitch

Pitch 2 and 4 are our winners, we will use small batches and dedicate half of the time to each


***

# Oct 6 2021 Andrei, Ross, Seb, Carlos

* Closing sprint 13 : https://github.com/AndreiBaetica/Dungeoneer/projects/18

* This past sprint we focused a lot on our project structure and testing.

   *  We've completed the issue to decouple game logic from individual scenes: https://github.com/AndreiBaetica/Dungeoneer/issues/149

   *  Have beefed up our test suit and CI with more unit tests that cover more edge cases: https://github.com/AndreiBaetica/Dungeoneer/issues/152

* Populating and Assigning Issues to members for sprint 14 : https://github.com/AndreiBaetica/Dungeoneer/projects/21

  * The goal this sprint is to get us closer to a demo release, which means having at least a vertical slice of the game playable.


***

# Sept 22 2021 Andrei, Ross, Seb, Carlos

* Merged [#134](https://github.com/AndreiBaetica/Dungeoneer/issues/134) Save/Load functionality issue

![Image of save load](https://media.discordapp.net/attachments/801615495794262056/890359980174225459/unknown.png?width=810&height=328)

* Merged [#122](https://github.com/AndreiBaetica/Dungeoneer/issues/122) Card Art issue

![Card art](https://media.discordapp.net/attachments/801615495794262056/890359875316645928/unknown.png)


* Sprint retro and planning for next sprint : https://github.com/AndreiBaetica/Dungeoneer/projects/18

* Our next goals:
  * Get main menu working completly (including exit game and exit to menu)
  * Decouple the game UI from the game scenes
  * Add card deck 
  * Create test cases for player stats and attacks


***

# Sept 17 2021 Andrei, Ross, Seb, Carlos

## Progress Update

* Game scene and player UI
![](https://media.discordapp.net/attachments/801615495794262056/888493128640765954/unknown.png?width=810&height=461)

* Created player cards, level generation. Top right image is a generated level, the graphs are example levels generated by our algorithm 
![](https://media.discordapp.net/attachments/801615495794262056/888493457134469171/image.png?width=810&height=451)

## Meeting

* Discussed usable sound assets from asset pack that we purchased, these sounds will be incorporated into the game at a later date. Andrei will look more into what we have available to us.

* Discussed Player Card attack ticket [#123](https://github.com/AndreiBaetica/Dungeoneer/issues/123), raycasting will need to be used for hit detection on the players attacks for this ticket. Ross will look into how we used ray casting last term and build on that.

* Seb is working on [#129](https://github.com/AndreiBaetica/Dungeoneer/issues/129), currently working on shuffle logic and screen for cards. 

* PR for [#120](https://github.com/AndreiBaetica/Dungeoneer/issues/120) is being reworked by Sebastien also 

* Carlos has made good progress on [#134](https://github.com/AndreiBaetica/Dungeoneer/issues/134), demo'd current state. Branch just needs to be cleaned up and PR should be out by next week

***

# Sept 10 2021 Andrei, Ross, Seb, Carlos

* Discussion about save functionality
  * save after you finish each floor or at home area
  * will generate a new level when you load a save so saving mid level is not a function

  * save will save your inventory, health, mana, money, unlocks, and whether you are in the home area or what dungeon level you are on

***

# Sept 8 2021 Andrei, Ross, Seb, Carlos

* Regruoping after a break in August

* created tickets and projects for needed features
  * merchant system, audio, menu system
* arranged new meeting times 
  * standups Tuesday at 6:00pm, Friday at 2:00pm
* everyone has work that they can start on
* created goals and timelines for this semester
  * Apply to have game on Steam before November presentation
  * Have game up and user downloads and feedback by December presentation

***


