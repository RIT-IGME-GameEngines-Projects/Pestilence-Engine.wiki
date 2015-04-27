Welcome to the Pestilence-Engine wiki!

# Pestilence Engine
## Goals
Pestilence is primarily designed for Strategy RPG games in the vein of Disgaea, Final Fantasy Tactics, or Fire Emblem. There are a few major gameplay features that will be supported by Pestilence: 
* Grid based voxel map / movement system
* Turn-based character / game action scheduling
* Player-controlled camera movement and rotation
* Movement AI

## Developer Tools
The Pestilence Engine will be designed first and foremost for accessibility of those who may use it - developers as well as artists, gameplay programmers, sound engineers, and UI artists. To that end: 

### Focused Tools 
## UI Parser
The UI Parser will be ablet o read in basic CSS and generate UI elements with it. This parser may or may not use the open source Webkit to do this. May also use [Awesomium](http://www.awesomium.com/).

### Font Rendering
We may use [OGLFT](http://oglft.sourceforge.net/) to render true-type text.

## AI Scheduler
The AI Scheduler will implement tactical decision-making and dynamic pathing through the grid-based environment. Since this is a turn-based game engine, the AI Scheduler will make initial decisions with changes and variations as the turn continues. 

## Sound Management
We plan to use OpenAL to implement basic BGM and sound effect functionality

## Assets Management

## Map Editor
