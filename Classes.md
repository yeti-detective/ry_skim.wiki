# I believe I will need the following classes to complete this project
* Game, *holds all other classes, processes physics operations, gravity, inertia, etc*
* World, *defines the barriers, walls, ground, etc, holds Sonic and Ghosts & knows their positions*
* Sonic, *Movement is dictated by user input, Game physics, and interaction with World*
* Ghost, *Ghosts' movement is dictated by some degree of randomness (Math.rand) and some other rules I will make up later*
* Controller, *the class that takes user input & transmits it to Sonic as velocity values*