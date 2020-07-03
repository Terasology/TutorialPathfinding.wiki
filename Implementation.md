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
