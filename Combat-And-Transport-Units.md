Any game will have some form of combat and transport units that are suitable for resource management. We will use the combat and transport units common in the BattleTech Universe in the following descriptions of the general combat/transport unit definition and mechanics.
# Defining Combat And Transport Units
## Unit Classes
In the BattleTech Universe (BTU for short), classes of combat and transport units can be broadly grouped into categories such as
* BattleMech
* DropShip
* Capital Ship
* Aerospace

and so on. 

The Unit Classes are fully definable at the league level; there are no inherent Unit Classes in the NBT League System.

## Unit Types
These classes can further be broken down into 
* Light BattleMechs
* Medium BattleMechs
* Heavy BattleMechs
* Assault BattleMechs

and
* Assault DropShip
* Aerospace DropShip
* 'Mech DropShip

and so on.

As with Unit Classes, Unit Types are fully configurable at the league level; there are no inherent Unit Types in the NBT League System.

## Unit Templates
Each instance of a combat or transport unit in a league is made from a Unit Template. This template is defined very generally, and has only 5 properties: 

* short name (abbreviation) - required
* display name - required
* unit type - required
* default exp - optional (not used by all leagues)
* default movement (i.e. speed, agility, etc) - optional (not used by all leagues)

Specific templates of a Light Battlemech might be "Jenner", "KitFox", and so on. Templates are defined entirely by the league admin; there are no combat unit types, classes or templates inherent to any league. 

## Unit Instances
These are what teams actually use, move around, purchase, etc. Each instance is tracked individually, so it is possible to specify particular units to use in a given battle. It is also possible to track a unit through its lifetime (sales, theft, damage/repair, and so on). 

Each unit instance is an instance of a particular template, and at any given time has a single owner (or no owner, for units that are up for sale at factories or in open markets). Additionally, a unit instance has its own values for experience and movement/speed/agility, which is useful in games that use those values.

## Transport Units
Transport Units differ from "regular" units (combat or otherwise) in that they are able to "carry" other units from place to place. In this way, as complex a system/hierarchy of transport units as desired is possible. For example, in BTU, JumpShips carry DropShips, which themselves carry the actual combat units used in battle. 

Transport units should be marked with their movement capabilities (for instance, in BTU, JumpShips are inter-system-capable and DropShips are intra-system-capable). Additionally, transport units should be marked with limitations on their transfer abilities (for instance, in BTU, DropShips should only be able to transfer carried units to and from a planet's surface when they are on the surface). These should be indicated with properties (below) associated with the units. 

## Unit Instance Location
For units that are "on board" a transport unit, their location is transitively identified by the location of their outermost transport unit (in the BTU JumpShip/DropShip example, a 'Mech on board a DropShip which itself is on board a JumpShip, will have an implied location to match that of the outermost transport, the JumpShip). For units not on board another unit, their location is absolutely determined directly.

## Template Properties

Separate from this classification, properties can be defined and associated with each unit type. For instance, a property "Tonnage" might be defined and associated with the "BattleMech" type, and "Jenner" may have a value of 35 for this property, and "KitFox" may have a value of 30 for this property. Properties can be required or optional, and the semantic meaning of each is understood by, and used in, logic modules specific to that league. There is no limit to the number of properties that can be defined for unit types, but they should each be known and understood by the league code. 