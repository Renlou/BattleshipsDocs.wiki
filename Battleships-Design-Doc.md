# Welcome to the BattleshipsDocs wiki!

## Team and Title Details
Note who is in your team and the title of the game.
Team consists of three members: Rubens Lourenco, Luke Badawy, Nicole Mitrov, and the title of the game is Battleships

## Overview of the gameplay.
Battleships is all about a constant sea battle between massive destructive ships. The war has been getting more and more intense throughout the years and it’s up to the players to put an end to it. Facing another player or the computer, the user will be able to use instincts and luck in order to win. 

Target Platform: PC

The visual style follows arcade graphics, with focus on slick, simple sprites. The sounds are simple, but punchy enough to give the player some sense of immersion. The explosions and water sounds are a big part of the game and take priority over any other sound.

## Game screens and flow.
[[images/flowchart.png]]

## User Interface
For any of the screens you have noted, describe the details. Be particular about the
in-game interaction the player does. Note visual changes and sounds that would be
played.
Title Screen:

At the title screen the title music will start playing immediately once the player loads in. the player will from here be able to navigate to the game, or options and even quit if they decided. There will not be much player interaction on this page other then clicking buttons to navigate to different sections of the game.

Preparation screen:

This screen will have the user prepare where there battleships are and which direction they are facing. the games real background music will start playing at this point. the player will first need to click on a grid section in order to place there ship at that location, then once this has been done they can right click to rotate the ship respective of the grid at 90 degrees. after all ships have been placed a small 10 second timer will trigger and the game will begin shortly after it hits 0.

Win lose screen:

this screen will be prompted by the user winning or losing, it will display "you win" in big letters if you win and "you lose" if you lose. it will also play music relevant to winning and losing. from this screen the player will either have the option to start again or quit

Battle screen:

this is the screen where the two players battle, the player can only see his ships on the grid unless one of the enemy ships has been hit by on of his projectiles, then an X will appear in that location until each section of the ship has been hit, then it will appear for the other player as being destroyed. there will also be a pause button in this screen if the player needs a break. Furthermore the grid will have coordinates, for example, A8 or D17.

High Scores Screen:

the high score screen will display a list of high scores from all previous battles. it will be displayed at the end of every game or can be brought up from the main menu 

## Gameplay
Describe the mechanics or rules of the game. For example, what is the result of a
player move, what is a legal move, and so on. Think about what events occur
during game play, and what would be needed (such as rules, images or sounds).
The game is played on four grids, two for each player. The grids are typically square – usually 10×10 – and the individual squares in the grid are identified by letter and number. On one grid the player arranges ships and records the shots by the opponent. On the other grid the player records his/her own shots.

Before play begins, each player secretly arranges their ships on their primary grid. Each ship occupies a number of consecutive squares on the grid, arranged either horizontally or vertically. The number of squares for each ship is determined by the type of the ship. The ships cannot overlap (i.e., only one ship can occupy any given square in the grid). The types and numbers of ships allowed are the same for each player. These may vary depending on the rules or how it is coded.
the result of one player moving is means another players turn is triggered, in order to sink an enemy ship all sections of the ship must be marked with an X. At this point and explosion sound effect will play

## Assets:
List what assets are needed. This includes images and sounds. There is no need
for actual images, just a clear list of what is needed. 
* Battleship sprite 
* A grid texture for the background
* Explosion sounds
* splash sounds for a miss
* water sounds as ambient sounds
* title screen image
* Menu music (BG music)
* in game background music to add tension

