## Design Notes
Brain dump of gameplay

## How to win
* Destroy enemies (destroying all of their town centers & people)
* maybe others?

## Entities 
Entities is any object in the game.  A unit is a moveable object (general, worker, etc.).
* Town Center
  * Actions:
    * Create Units
    * Hold Units
  * Properties
    * Attackable (can be attacked by an Army General); If the Town Center is housing an Army General, defensive army is bigger
    * Defend (has a defense radius to any Units near by that get attacked, depending on the distance can send army units for battle screen)
    * Can house at most one Army General at a time
    * Has max total number of units it can house 
  * Resources:
    * Population (depending on population count, impacts cap of units you can create)
    * Gold (creating anything costs gold)
    * Food (must gather/farm food for population, as population rises the consumption rate goes up)
    * Material (creating anything costs material -- is this redundant w/ gold?)
* Army General
  * Actions:
    * Can lead a number of units (used for attacking/defending)
    * Move on meta map
    * Attack other Entities
  * Properties
    * Attackable (can be attacked by an Army General)
    * Defend (has a defense radius to any Units near by that get attacked, depending on the distance can send army units for battle screen)
  * Resources:
    * Max number of units it can lead/house
    * Gold (for bartering?)
    * Food (required to feed the army, can only carry so much; earns points to increase capacity)
    * Materials (weapon repair? building camps; ditto of food)
* Merchant
  * Actions:
    * Trade between Town Centers (certain merchants are better at trading certain resources; trading happens automatically? if so, resources should be 'generated' and not actually 'traded'/swapped)
    * Move on the meta map
  * Properties
    * Attackable (no battle screen, they would just get killed, cost the Army General action points)
* Worker
  * Actions:
    * Build Town Center
    * Build roads (roads cost less action points to move on, where as rough terrain cost many action points)
    * Move on the meta map
    * Take Resources from Town Center (used to build new Town Centers)
  * Properties
    * Attackable (no battle screen, they would just get killed, cost the Army General action points)
    * If housed in town center, increases production of resources
  * Resources
    * Gold (holds X amount of gold/material in order to build a Town Center)
    * Material
* Army Units (Knight/Calvary, Archer/Long distance, Dwarf/Infantry)
  * Actions (Battle field units)
    * Housed in either Town Center or Army General

## Unit Creation
* Only Town Centers can create units
* Town Centers have a max capacity of units it can hold based on its population
* To create a unit costs Gold, Material - amounts vary depending on unit
* Army General, Merchant, Worker may leave Town Center.  Army Units may only leave if housed by an Army General
* Only one Army General may be in a Town Center at once
* Town Center can have Army units without an Army General
* Population grows with each turn (rate of growth is impacted by Resources)

## Resource Management
* Acquired by
  * Trade (Merchants trading between Town Centers) - Earns Gold, Material, Food (Depends on the size of Town Center, but should be large earnings as it takes more turns to complete)
  * Pillage (Army Generals attacking other Town Centers) (the bigger the Town Center, the better the spoils)
  * Housing Workers (give little production per unit)
   
