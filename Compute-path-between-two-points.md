## Pathfinder
The pathfinder class provides a nice interface to calculate paths based on hierarchical pathfinding.

You will now learn how to find the path between two points in the terrain. 

Open up PathTestingSystem.java located in systems package of TutorialPathfinding. Navigate to `endPath(Activated event, Entityref player)`. 
``` java
 @ReceiveEvent(components = {PathEndComponent.class})
    public void endPath(ActivateEvent event, EntityRef entityRef) {
        // logger.error(entityRef.toFullDescription());
        Vector3f endPathPosition = event.getInstigatorLocation();
        logger.error("path end at {}", (endPathPosition).toString());
        logger.error("path start at {}", (startPathPosition).toString());

        if (pathfinderSystem == null) {
            setup();
            logger.error("Pathfinder system is null here");
        }

        if (pathfinderSystem == null) {
            logger.error("pathfinder is null again");
        }
        
        //code goes here
     }
 }
```
`startPathPosition` here stores the location at which you activated item 1. endPathPosition stores the location at which you activated item 2. We will now compute the path between these two points. The first step would be to find the Walkable Blocks at the start and end positions. We can do that once the pathfinderSystem system by calling a `pathfinderSystem.getBlock(location). `
Add these two lines to the function. 

``` java
WalkableBlock startwalkableBlock = pathfinderSystem.getBlock(startPathPosition);
WalkableBlock endWalkableBlock = pathfinderSystem.getBlock(endPathPosition);
```
