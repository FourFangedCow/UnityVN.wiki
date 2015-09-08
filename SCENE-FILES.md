
Scene files are loaded by the Scene Manager via a static variable called SceneToLoad. They are retrieved by their filename (minus the .txt).

###CHARACTER
    #CHARACTER
    ID 		| Identification (String)
    Name 	| Full Name (String)
    Sprite  | Sprite Directory (String)
    PosVec 	| Position and Facing (Vector3, bool)
    #END
Characters must be placed at the top of the file. Only ID, Name, and Sprite are required. If on position is given, the character should default be created off screen (not yet implemented).

###TEXT NODE
    #T | Identification (String)
    The text that should appear when the character is speaking.
A text node uses the text manager to display text as if a character is speaking. The Identification is used to determine the name of the character and the text displayed is written below. The text may be on multiple lines.

###ANIMATION NODE
    #A | Identification (String) | Animation Name (String)
Plays the given animation on the character specified by the Identification.

###SPRITE NODE
    #S | Identification (String) | Sprite Name (String)
Switched the character give by the Identification to the sprite given.

###NEW SCENE NODE
    #N | Scene Name (String)
Switches the current scene to the new scene given by Scene Name. This reloads the level.

###BACKGROUND NODE
    #???
Nothing yet. This is in, though.

###END NODE
    #END
Ends the block. Mostly for debugging, but could be useful in other circumstances.

