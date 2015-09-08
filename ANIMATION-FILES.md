
Animation files are loaded into the Animation Library as long as they're in the correct directory. They are retrieved by their filename (minus the .txt). All animation nodes are executed in nodes. Combined nodes must be used to have concurrently running animations on the same target.

###MOVEMENT NODE
    #M | End (Vector3) | Duration (float)
    #M | Start (Vector3) | End (Vector3) | Duration (float)

###SHIFT NODE
    #S | End (Vector3) | Duration (float)

###ROTATION NODE
    #R | End (Vector3) | Duration (float)

###SCALE NODE
    #L | End (Vector2) | Duration (float)

###DELAY NODE
    #D | Duration (float)

###COMBINED NODE
    #C
    Other Nodes
    #END
