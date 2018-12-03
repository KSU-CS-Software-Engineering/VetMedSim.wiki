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



### Rooms