
Animation files are loaded into the Animation Library as long as they're in the correct directory. They are retrieved by their filename (minus the .txt). All animation nodes are executed in nodes. Combined nodes must be used to have concurrently running animations on the same target.

###MOVEMENT NODE
    #M | End (Vector3) | Duration (float)
    #M | Start (Vector3) | End (Vector3) | Duration (float)
Absolute movement between two points. If only one point is given, it uses the target's original location as the start location.

###SHIFT NODE
    #S | End (Vector3) | Duration (float)
Relative movement from the target's starting position to another position based on the vector given.

###ROTATION NODE
    #R | End (Vector3) | Duration (float)
Rotation given in x, y, z format.

###SCALE NODE
    #L | End (Vector2) | Duration (float)
Scale given in the x, y format.

###DELAY NODE
    #D | Duration (float)
Pauses the queue for a specified duration.

###COMBINED NODE
    #C
    Other Nodes
    #END
Runs all combined nodes simultaneously. Delay nodes do nothing inside combined nodes. Must end the combined node with #END.