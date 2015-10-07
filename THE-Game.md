# What's that?

Let's start by saying that it is a school project.

This game is being made by students from the HE-ARC Neuchâtel, a school of applied science in Switzerland.

# More information about the game

## Story

We are in 4020, exactly 1500 years after the launch of "PHANES". 500 years ago, after the death of the last Empror, the human empire started to decay. A few years later a mechanical entity started to conquer the human's empire territory and destroying civilizations that they encountered. It took only a few months for this entity to take over the whole galaxian human empire. In an act of desperation, the last planet of scientist created "PHANES", this spaceship sized for a civilization is the ultimate hope to preserve to human specie from disappearing from the universe.

### Inside the vessel

To help humans survive, the spaceship is equipped of the tools to respond to their primary needs (eat, drink, sleep, etc..), however, the tools cannot function with human assistance. Moreover the tools generates resources for the entire community, meaning that all the resources made by humans on the vessel are shared to all other humans on the vessel.

### Outside the vessel

Despite the vessel cloaking, the vessel is subject to hostile attacks from the mechanical life form.
In response to this threat, the engineers made different space bot to combat and defend the vessel from intrusion and the destruction of PHANES and the last humans.

## Game type

It's a multiplayer turn-based strategy game. Each turn is the same for all players, the server manages the Tick of the game for everybody.

## Gameplay

Each player has a specific amount of action points reseted at each Tick of the server. The player can use those action points to take decisions and actions for the community or/and the spaceship.

### Inside the vessel

Resources and Community management.

- Global Resources
 - Energy: all actions using spaceship's tools are using energy
 - Food
 - Water
 - Time by turn: the time is manipulable

- Individual Resources
 - Action points: players have a specific amount of points to distribute between ticks
 - Reputation: points used for diplomatic actions
 - Inventory: storage
 - Physical state: life statistics

- Optional Actions
 - Make energy
 - Make food
 - Make water
 - Consume food
 - Consume water
 - Make space bots
 - Manipulate time: change the length of the tick

* Base actions: undergo of actions to each player
 * Hunger
 * Thirst
 * Random tick length modifications: events such as the spaceship goes close to a black hole.
 * Energy consumption by the spaceship

### Outside the vessel

Space engineering and combats in space.

* Enemies attack the spaceship at random delays.
* The community receive a notification when enemies approach. (x turn before arrival)
* Combats resolve instantly. (between two turns)
* Some type of unities are stronger against other. (not a transitive mechanism)
* Combat are collective, unities are put together. When a player decides to create a unit, the global resources of the community are used and the unit is deploy.

## Rules

## Frontend
(here will be a mockup of the interface)

- Shows the current global resources.
- Shows the current individual resources of the user.
- Shows the graph and statistics for previous turns for global resources.
- Shows the actions that can be done by the user.
- Shows the actions selected by the user.
- Interaction by the user on the actions (add, delete).
- Shows the profile of the user.
- Shows the global status of the Vessel.
- Shows the units protecting the Vessel.
- Shows the distance (number of turns) with the incoming enemies.
- Shows the latency between the server and client.

## Backend
(here will be a mockup of the interface if any)

- Restart server
- Force disconnection of a user (un-synchronization)
- Start / Stop / Restart global turn timer
- Give / Remove global resources
- Give / Remove individual resources of a user

# Storyboard

## The story repeat itself. A new start is in approach. Phanes is powering up...
![Solar power is the key to life...](http://i.imgur.com/ASWxfLB.jpg)

## Enough power has been gathered. Life can reboot...
![Clones are key to keep the humanity alive...](http://i.imgur.com/Ag2uOnB.jpg)

## It's time to wake up, human. It's time. Make your ancestors proud and continue to live!
![Hard to wake up...](http://i.imgur.com/oe3D3wW.jpg)

## Now it's time...
![Get up and Walk...](http://imgur.com/download/XDO3lDO/)