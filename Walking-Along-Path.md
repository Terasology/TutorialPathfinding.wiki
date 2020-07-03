# Walking Along Path

## MoveToAction

This is the behavior node that makes a character move from the current position to the target position as stored in the character's MinioMove component. It has a processDirect function that makes a beeline to the target position. If it gets stuck, it starts jumping up in an effort to try and get itself unstuck. 


## MoveAlongPathNode

This is a decorator node that iteratively sets the child's movecomponents target to the next point in the path. It is used when the paths are complex with many path segments. It is used in conjunction with a move_to node (described above) as so: 

    ` sequence: [`
                        `set_target_to_followed_entity,`
                        `find_path,`
                        `{`
                            `move_along_path: {`
                                `child: {`
                                    `move_to: {}`
                                `}`
                            `}`
                        `}`
                    `]`

This node returns success only on the successful completion of all the segments of the path.
