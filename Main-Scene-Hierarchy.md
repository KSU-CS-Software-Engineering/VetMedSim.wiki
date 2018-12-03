``This page describes the architecture used to construct the main Clinic scene in Unity. It will explain the use of
sprites and the Unity tile engine to construct the game's playable space, and the way the scene is organized.

### Scene Hierarchy
The following is the directory organization of the Clinic scene. Individual objects are omitted to show the structure
and preserve the shelf life of this page.

<details>
    <summary>Clinic Scene</summary>
    <ul>
        <li>
            <details>
                <summary>Rooms</summary>
                <ul>
                    <li>
                        <details>
                            <summary>Waiting Room 1</summary>
                            <ul>
                                <li>Comfy Chairs</li>
                                <li>Reception Desk</li>
                            </ul>
                        </details>
                    </li>
                    <li>
                        <details>
                            <summary>Waiting Room 2</summary>
                            <ul>
                                <li>Comfy Chairs</li>
                                <li>Reception Desk</li>
                            </ul>
                        </details>
                    </li>
                    <li>
                        <details>
                            <summary>Kennel</summary>
                            <ul>
                                <li>
                                    Kennel Row Upper
                                    <ul>
                                        <li>Top Kennels</li>
                                        <li>BottomKennels</li>
                                    </ul>
                                </li>
                                <li>
                                    Kennel Row Lower
                                    <ul>
                                        <li>Top Kennels</li>
                                        <li>BottomKennels</li>
                                    </ul>
                                </li>
                            </ul>
                        </details>
                    </li>
                    <li>
                        Hallway
                    </li>
                    <li>
                        Surgery Room
                    </li>
                    <li>
                        Laboratory
                    </li>
                    <li>
                        Exam Room
                    </li>
                </ul>
            </details>
        </li>
        <li>
            <details>
                <summary>Floor Grid</summary>
                <ul>
                    <li>Floor Tilemap</li>
                </ul>
            </details>
        </li>
        <li>
            <details>
                <summary>Walls Grid</summary>
                <ul>
                    <li>Walls Tilemap</li>
                </ul>
            </details>
        </li>
        <li>
            <details>
                <summary>Wall Tops Grid</summary>
                <ul>
                    <li>Wall Tops Tilemap</li>
                </ul>
            </details>
        </li>
    </ul>
</details>

### Tile Palettes
There are two palettes used for the tilemaps; _Walls Palette_ and _Floor Palette._  _The Walls Palette_ includes both the sprites for the _Walls Tilemap_ and _Wall Tops Tilemap._  The _Floor Palette_ holds the sprites from a few different sheets and includes the tiles for the indoor floors as well as the outdoor grass and paths.  


### Rooms
The scene hierarchy is broken up into individual rooms to make editing and clear and encapsulated.  Certain rooms have child objects grouped into sub-directories so that certain foreground/background logic can be applied to allow the player to walk both behind and in front of them.  

### Prefabs
Each object in the scene has a prefab.  Most of these prefabs have associated colliders; those which don't are items which are likely to only be set on top of other objects (e.g. stacks of papers, beakers.)  