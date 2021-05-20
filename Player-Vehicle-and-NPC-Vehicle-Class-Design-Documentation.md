Assume all appropriate setters and getters unless otherwise stated.

# Superclasses

### Vehicle

Instance Variables:
* String name
    * The internal name of the vehicle
* float mass
    * The mass of the vehicle
* float maxSpeed
    * The maximum speed that the vehicle can move
    * Also can be used to specify maximum reverse speed?
* float rateAcl
    * The rate of acceleration when the vehicle accelerates
* float rateDcl
    * The rate of deceleration when the vehicle is not accelerating
* float rateBrakeDcl
    * The rate of deceleration when the vehicle brakes
* double turnRadius
    * The maximum turn radius of the front wheels

Methods: None planned

### VehicleEntity

Instance Variables:
* Vehicle vehicleType
    * The type of vehicle the entity is

Methods:
* void moveForward()
    * moves the vehicle forward
* void moveForwardTurn()
    * moves the vehicle forward while turning at the specified angle
    * possibly should be taking in params that specify turn angle?
* void moveReverse()
    * move the vehicle backward
* void moveTurnReverse()
    * moves the vehicle backward while turning at the specified angle
* void turnDrift()
    * moves car forward and drift turns

### NPCVehicleEntity extends VehicleEntity

Something something we'll define the intersections and streets as nodes and weighted paths and then use dijkstra's algorithm to make an easy way for the vehicles to try and navigate the city.

Instance Variables:
* bool willDrift
    * Whether the NPC will drift or not
* bool obeysStoplights
    * Whether the NPC will obey stoplights
* bool obeysSpeedLimits
    * Whether the NPC will obey speed limits
* bool willChasePlayer
    * Whether the NPC will pursue the player or not
* int recklessness
    * scale of 1-10 that will determine how reckless NPC is

* Vector3 startLoc
    * The location on this drive the NPC started at
* Vector3 desLoc
    * The location the NPC is driving to

Methods:
* update()
    * Calls navigate
* navigate()
    * finds the path to take and calls the appropriate methods to move that way

# Classes

### Player extends VehicleEntity

Instance Variables:
* int playerID
    * Identification number for the player (in case of future multiplayer expansion)
* Vector3 startLoc
    * The location the player is meant to start at 
* Vector3 desLoc
    * The location the player is meant to end at

Methods: 
* update()
    * On pressing of appropriate keybinds, runs the appropriate movement methods

### RivalNPC extends NPCVehicleEntity

Instance Variables: None planned

Methods:
* start()
    * sets up all locations and path to go down. Just basically gets ready

### CivilianNPC extends NPCVehicleEntity

Instance Variables: None planned

Methods: 
* start()
    * When game starts, given position and randomized path to go to.
* arriveDes()
    * Once arrives at destination, sets a short timer to wait and then gets assigned another destination
