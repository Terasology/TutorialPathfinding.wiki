# Implementation
This function deals with Implementation details of the Pathfinding System we have set up.

## Walkable Blocks
Walkable Blocks are those blocks on which characters can walk on. More formally, these are blocks with atleast two penetrable blocks above them (mostly air blocks).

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
