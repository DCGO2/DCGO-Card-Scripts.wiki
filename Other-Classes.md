The below are other useful to know classes and functions, though you will **NEVER** update or make changes to these classes knowing what they are and what is in them is VERY useful.

## Attack Process
Handles the attack process from declaring targets to end of attack actions.

## Auto Processing
Handles auto processes such as rule checks, effect timings/activations, end of turns, etc.

## Card Controller
Contributes many functions used throughout for various effects, focused around controlling a specific card (destroying, battle, security check, trashing, etc)

## Card Effect Commons
Various functions commonly used from other classes, could be used on individual cards.

## Card Effect Factory
Various functions commonly used by other classes, that chain together multiple Card Effect Common functions

## Card Source
Functions and properties that represent an individual card within the game

## Game Context
Properties of game context such as players, list of permanents, memory, etc.

## Game Manager
Holds important properties for the game for use within scripts

## Permanent
Functions and properties that represent an individual stack within the game

## Player
Functions and properties that represent an individual player within the game

## Select Attack Effect
Effect to select a target to attack and declare the attack via effect

## Select Card Effect
Function to select an individual card and perform specified action (Selectable from Trash/Security/Deck)

## Select Hand Effect
Function to select an individual card in hand and perform specified action

## Select Permanent Effect
Function to select an individual Stack and perform specified action (Selectable from Battle Area)

## Turn State Machine
Controller for the turn, proceeding through phases, effect timings during each, ending turn