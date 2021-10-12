Sébastien Gorman 300023785				          Team 14 – Dungeoneer Project

### SEG4105 – Deliverable 1


# Introduction

The objective of this deliverable is to write a pitch based on the Shape Up process that is used by the developing team at Basecamp. This pitch will start by describing a problem that is currently present in our project. Then, I will present an appetite that will demonstrate why we should be eager to take on this problem and prioritize it over other tasks. Afterwards, I will go into details on how I plan on resolving this problem by coming up with a detailed solution. Next, I will point out a few rabbit holes that we will need to avoid putting time on and declare as out of scope for this pitch. Finally, I will point out a big No Go related to the solution brought up during this pitch.
The problem

As a very quick reminder, our game is a turn-based roguelike made with the Unity Engine. In any roguelikes, it is a staple for the player to be able to fight back some kind of enemy to progress further in the game. We have made some good progress so far, but our combat system is still lacking some key features that are mandatory for the game to be playable. We already have enemies with sprites and health bars, and we even have some AI logic that tells them to move towards the player, but our combat system makes them seem more like pawns in a game of chess than an actual challenge for the player to figure out a clever way to beat. We also have a semi-working card system, but it is not linked to any combat yet and it needs to be expanded. We definitely need to find better ways to expand on our combat system to include more ways to attack and defend against enemies. This is a core aspect of the selling point of our game, and will be required to force our players to find new innovative ways to improve at our game. It is also necessary for players to even want to get better at the game to begin with. This is a major point that will allow our game to be replayable without feeling repetitive and boring.

# The appetite

The appetite part of my pitch is strongly linked with the urgency and importance of the problem mentioned above. I already went into it a little bit during the definition of the problem, but expanding our combat system is a major part of what will make our game fun for the players. It should be one of our big selling points. 

In the point of view of us as developer, this task should be very fun to work on, as it involves a lot of creativity and diversity. However, I understand that just saying “expand the combat system” can sound like a very daunting task that could be endless, but this is why I have come up with two small batch projects that should each require about 1-2 week of work that will give us an excellent starting point of achieving this goal of making our combat system fun and intriguing. I want to make it very clear that my goal here is to give us a good starting point of which we will be able to expand even further in the future once our game is playable. I will revisit this subject in the rabbit holes.

# Solution

1.	Melee Combat

As you already know, we have a mana system, but it is possible for the player to be either out of mana or simply not want to waste any mana for an “overkill” during a turn. We do have an implementation of a melee attack in our game, but it is not very fluid and fun to use as an end user. As you know, our melee attack is very simple, if you are standing on a square adjacent to an enemy, it will melee attack you next turn. I suggest that this should be changed to make it so the player only takes damage if they are still standing on an adjacent square to an enemy by this next turn. This way, the player has a way of avoiding damage from an enemy. Also, as you know, enemies move and attack only when the player also moves/attacks. Don’t worry, I am not about to tell you that this should be change, I want this to remain a big part of our game and I want our combat system to be adapted to this turn-based system. However, I do think that if a player and an enemy both attack each other on the same turn, and the player’s attack would have killed the enemy, the enemy should not inflict any damage to the player.

2.	Card System

In the beginning of our project, we decided that using a card system would not only go well with our grid system and our turn-based system, but that the combination of those three elements would be our MVPs that define what our game is and why it is different from anything else currently on the market. Now, we have a nice grid system that allows characters to move on a 2D grid, we also have a nice turn-based system that only lets enemies move when the player also does, but we never really went into enough details on how our card system would be implemented to work with those other two systems. Our cards themselves are already cool, with a mana cost, power level, three different types and a rarity level. We also made a nice template that makes it easy to generate new cards directly in Unity without writing any additional code by just making new prefabs. Our deck system is also making good progress, nothing to change there for this pitch. The problem is that only our healing card type is able to have an actual effect with the game. Here is what I am suggesting for the other two types of cards.

2.1 Attack Card

Attack type cards should have three basic characteristics: a damage number, a range, and a radius. With this combination, we can do small spells that travel far and only hit one square, to spells that his enemies surrounding the player, to any combination of those core concepts. Here are a few examples of spells following this formula:
![3 Attack Examples](https://cdn.discordapp.com/attachments/801615495794262056/897357316318445628/unknown.png)
 
PLAYER = orange

RANGE = green

RADIUS = red

SQUARES HIT = blue

As you can see in these 3 examples, the values for range and radius would be (from left to right)

![3 Examples Graph](https://cdn.discordapp.com/attachments/801615495794262056/897357382580056075/unknown.png)
	
Then, from these, using the grid system, we can detect which squares are being hit (similar to the already existing pouches). As for damage, it would simply be a question of expanding our logic of the melee attack’s damage depending on the squares hit if an enemy is standing on them.

2.2	Shielding Cards

Shielding cards need something to differentiate them from healing cards. I suggest that we implement a new mechanic called armor (I know, really thought about the name for a while). The idea would be to start with shielding cards being able to only do one thing, add to your armor number. The armor itself could be added as a bar just like the health and mana bars. Armor would be a flat amount of damage mitigation on every damage taken. Therefore, let’s say you have 5 armor, and you get hit a 10, your health would go down by 5. To not make this completely overpowered, the complexity would come from the fact that armor goes down by one every turn. Therefore, the skill expression would come from analysing the board, trying to guess how much damage you would take from doing a certain move set (meaning a certain amount of moves planned ahead) and determining when you should armor up depending on when you are about to get hit. The closer you armor up before taking damage, the more damage you mitigate, but you need to choose to armor up instead of using an attack card or melee attack that turn. This would also encourage players to not “waste” turns running away from enemies all the time, which could be viewed as less skill expressive, and instead actually think of a move set that would be more optimal even if it is shorter by armoring up and taking the enemies face on sometimes.

Here is an example of what would generally be considered a “smart” way to use an armor-type card. Note that this simulation is not 100% exact to what would happen in the real game and is a simplification to explain by point. It would honestly be hard to create a 100% realistic simulation of what would be considered a perfect move set with an armor-up, which honestly just proves how this implementation adds a lot of complexity and skill-expression in our game even if it sounds like a very simple concept.

![Shielding Simulation](https://cdn.discordapp.com/attachments/801615495794262056/897357407095754792/unknown.png)
 
PLAYER = orange

PLAYER PATH = purple

ENEMY = red

ENEMY PATH (Circle is melee attack from enemy) = dark red

GOOD TIME TO ARMOR UP BEFORE TAKING DAMAGE = yellow

# Rabbit Holes

One of the things that I think should be ruled out as out of scope for this 3 to 4-week cycle is any expansion to the three basic characteristics of attack cards. Inherently, attack cards are the only ones that can directly interact with enemies. Therefore, it is easy to come up with new cool ideas of how we can diversify the ways that the player can fight off enemies and add complexity and original ways to do so. A few examples that come up to my mind are damage over time, like burns or poisons, spells that would travel over multiple turns, spells that can be casted at different ranges depending on the player’s choice, like throwing a knife either 1 to 6 squares away, or spells that don’t follow a radius but a specific shape like a horizontal line. These ideas should all be kept and talked about during our design meetings but are not required for our combat system to be functional and complete enough for a launch. Also, I think that it would be very valuable to wait for player feedback and suggestions before possibly ending up with a system that is too complex and cluttered and would require too much work to revise, or even retract certain mechanics due to player frustration (which is exactly what we want to avoid by using the Shape Up process). This whole idea can also apply to the shielding cards for now.

Another big rabbit hole would be to try to add new weapons to our equipables items that would change the way that the melee attack system works. Think of halberds that would extend your range of attack, or maybe a spiky-chained ball that would attack all enemies in every direction. This would add a lot of work and should be kept for after the work of this pitch is completed. Also, it involves work on the equipment system which is not ready to accommodate this kind of modification.

# No Go(s)

No attack mechanic, no matter how original it might seem, should work without respecting our current turn-based system and grid system. This would not only cause a coding nightmare, but also break on 3 MVPs combination that describe what our game has to offer that distinguishes us from any other similar game on the market. Our game’s combat complexity comes with the thought process that is required before moving to plan your moves ahead and manage your resources for the future, similar to a game of chess. This has already been set in stone with our stakeholders and we are not going to go against it any time soon.
