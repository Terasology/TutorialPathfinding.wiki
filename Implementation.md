# Implementation
This function deals with Implementation details of the Pathfinding System we have set up.

## Walkable Blocks
Walkable Blocks are those blocks on which characters can walk on. More formally, these are blocks with at least two penetrable blocks above them (mostly air blocks).

    `if (block.isPenetrable()) {`

                        `airMap[offset]++;`

                    `} else {`

                        `if (airMap[offset] >= 2) {`

                            `WalkableBlock walkableBlock = new WalkableBlock(blockPos.x, blockPos.z, blockPos.y);`

                            `map.cells[offset].addBlock(walkableBlock);`

                            `map.walkableBlocks.add(walkableBlock);`

                        `}`

                        `airMap[offset] = 0;`

                    `}`

This is the relevant code that can be found in WalkableBlockFinder.java. Offset here represents the position of the block inside a NavGraphChunk. More on this later

## Navgraph Chunk

The Terasology world is divided into various chunks each having dimensions of (16 x 32 x 16). A NavgraphChunk represents an actual chunk but contains pathfinding relevant information such as all the WalkableBlocks and floors it contains. Each NavGraphChunk is 2D array of NavGraphCells. 

### NavGraphCell

A NavGraphCell is the smallest entity that we deal with in terms of Pathfinding. It is essentially a list of all the WalkableBlocks at some x and z position.

## Sweeps
Sweeps represent blocks that are lined next to each other without any holes or corners. 

    ` if (leftNeighbor != null) {`

                `sweep = sweepMap.get(leftNeighbor);`

            `} else {`

                `sweep = new Sweep();`

                `sweeps.add(sweep);`

            `}`

This comes from findSweeps() in FloorFinder.java. If the left neighbour of the current block is Walkable, (since we iterate from left to right and it has already been processed), we can just set the current block's sweep as the left neighbour's, otherwise, we create a new Sweep for this block and move on. 

## Floors

