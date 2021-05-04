Assume all appropriate setters and getters unless otherwise stated.


# Superclasses

### MapNode

Instance Variables:
* ArrayList<MapPath> outPaths
    * Outgoing paths from the nodes
* Vector3 nodeLocation
    * This is the location of the node.

//Unity is Y vertical

Methods: None Planned

### MapPath
//MatPat 

Instance Variables:
* MapNode nodeA
    * This is the first node used by this.
* MapNode nodeB
    * This is the second node used by this.
* boolean directional
    * Is this a directional path or not.
* float weight
    * This is the weight that represents the cost of using this path.
* float speedLimit
    * This is the speed limit on this path.

Methods: 
* MapPath(MapNode a, MapNode b, boolean dir, float weight, float speedLimit)


# Classes: 

### Street
Instance Variables: None planned

Methods:
*HighwayRamp(MapNode a, MapNode b, float weight, float limit)
    * super(false, a, b, weight, limit)  

### Highway
Instance Variables: None planned

Methods:
*HighwayRamp(MapNode a, MapNode b, float weight)
    * super(true, a, b, weight, <Highway speed limit>)  

### HighwayRamp
Instance Variables: None planned

Methods:
*HighwayRamp(MapNode a, MapNode b, float weight)
    * super(true, a, b, weight, <Ramp speed limit>)  









