# Game Design Document

>**Game Design Document Outline**

*A game design document is a blueprint from which a game is to be built.  As such, every single detail necessary to build the game should be addressed.  The larger the team and the longer the design and development cycle, the more critical is the need.  For your purpose, the intent is to capture as much as possible of your design.  I want you to think big…bigger than what you are able to develop.  I also want you to be clear about what the software delivers and what the design entails.  My recommendation is that you define the ultimate game and then clarify what it is that you have developed.  If you are finding it too difficult to do that, you may produce too documents.*

## Overview

### Game Concept
Players play as monarchs of competing empires, trying to gain more fame than each other through various aspects of their kingdoms, represented by a dice-based worker placement system
### Genre
Turn-based strategy
### Target Audience
Enjoyers of strategy and problem-solving, who like to plan ahead, have those plans disrupted, and have to think on their feet to recover
### Game Flow Summary

(How does the player move through the game.   Both through framing interface and the game itself.)

Players have time to think through each individual turn, only submitting a turn once all 6 dice are placed, before moving on to the next turn
### Look and Feel

(What is the basic look and feel of the game?  What is the visual style?)

Relatively simplistic graphics, pixel art, static background, fantastical aesthetic

## Gameplay and Mechanics

### Gameplay
Pass-and-play, turn-based structure. One player decides where to place all of their dice, submits their moves, then passes to the next player to do the same
#### Game progression
Points and resources will accumulate or decline over the course of multiple turns, certain actions can be used to improve your luck in future turns
#### Objectives

(What are the objectives of the game?)

Ending the game (after a pre-determined number of turns) with more points than your opponent
### Mechanics

(What are the rules to the game, both implicit and explicit.  This is the model of the universe that the game works under.  Think of it as a simulation of a world, how do all the pieces interact?  This actually can be a very large section.)

Certain slots will only accept certain kinds of dice, or certain numbers. Generally, higher numbers will be better, so it's best to use lower numbers on actions that don't care. Each die can only be used once per turn, and each die must be used each turn.
#### Objects

(How to pick them up and move them?)

The dice have a simple drag-and-drop system which will snap them into a nearby dice slot or back to their original position if a slot is not available
#### Actions

(including whatever switches and buttons, are used, interacting with objects, and what means of communication are used.)

All actions are taken by having dice in specific slots. Some simply generate resources that can be used on other actions. Some expend resources to gain points, usually with some other drawback, some allow you to manipulate your dice next turn, for some more control, and some are competitions between you and the other player, with the higher die value getting to steal something from the loser
#### Economy

(What is the economy of the game? How does it work?)

The majority of ways to gain points rely on having resources. Resources start at 0 and can only be gained through a few select actions. If you do not have enough resources to complete an action, it will simply do nothing and return your dice to you for your next turn
### Game Options

(What are the options and how do they affect gameplay and mechanics?)

Players may decide how many turns they want the game to last before starting (between 5 and 50). This gives certain actions more value in some games than in others, and allows for variable game length.

## The Story, Setting, and Character

### Story and Narrative

(Includes back story, plot elements, game progression, and cut scenes.  Cut scenes descriptions include the actors, the setting, and the storyboard or script.)

Minimal. Players are monarchs, their kingdoms are new, they are trying to be famous. Further development could introduce a more in depth story, but for now it is all very abstract
### Game World
Basic fantasy medieval world. kinda Song of Ice and Fire vibes
## Interface

### Visual System

(If you have a HUD, what is on it?  What menus are you displaying? What is the camera model?)

HUD in the top left corner always displays the current turn number, and the current points and resources of both players (added up after both players' turns have been taken, to simulate simultaenous turns)
### Control System

(How does the game player control the game?   What are the specific commands?)

Only a mouse and left click is needed. Only controls are dragging and dropping dice, and pressing buttons to reroll, adjust dice values, or submit actions
### Audio, Music, Sound Effects
None at the moment. The goal would be very epic adventurous music, to add a sense of grandeur, but also some tension to the game
### Help System
All actions have simple labels next to them naming them and explaining what they do
## Game Art

(Key assets, how they are being developed.  Intended style.)

Intended style is pixel art. Dice and die-type symbols are non-diegetic, and have bright, contrasting colors to pop out from the fantasy world in the background (which does not exist yet)

[Gameplay Demonstration](https://youtu.be/sLX8FPbfifw)

Source: [cs.unc.edu](http://wwwx.cs.unc.edu/Courses/comp585-s11/585GameDesignDocumentTemplate.docx)
