On this page, I will be explaining how the NPC system works in City Rampage.

The NPCs in City Rampage are divided into two categories: Civilians and Police. Both function in similar ways, but have slightly different behaviors and other values. 

Managers.
Both the civilians and police are controlled by their respective managers, NpcCivManager and NpcCopManager. These managers handle spawning the initial civilians and police at the start of the game and keep track of the total number of civilians or police in the scene so they can spawn new ones as needed. The civilians and police themselves are set up as prefabs that these managers instantiate.
The NpcCopManager also holds data fields for managing the star level of the player based on the crimes they commit because the star level has a major impact on the behavior of the police NPCs. 

Spawn Scripts.
The spawning of civilians and police are controlled by the spawning scripts connected to each manager. These scripts randomly choose locations to spawn NPCs and then check their validity, removing the location if it is invalid and finding a new one. A valid location is one that is within the map bounds, is on the concrete - as opposed to in the middle of the street - and is not inside of a building or other structure.

Walk Scripts.
Each individual civilian and police have a NpcCivMoveWalk and NpcCopMoveWalk script respectively that controls their behavior. These scripts have the same foundation. They check in front of the NPC via a raycast to ensure the NPCs are not walking into buildings, trees, cars, or anything else in the scene. And they also check in front at a downwards angle to via another raycast to detect what ground the NPC is about to walk on. If either the forward or angled raycast return that there is an invalid path in front of the NPC, either by having an object in the way, or by having an invalid ground type in front of them, the script checks the left, right, and back directions to see if they are valid and randomly chooses a valid direction to turn to. NPCs always walk forward, and their direction and movement are controlled by turning them towards valid directions using the LookAt() function.
The NpcCivMoveWalk script has a function to look away from the player, and any time the player shoots in close proximity to the NPCs, they enter their frightened state, using this function which makes them run away from the player. After a set timer, if they are far enough away from the player, they will return to their normal state.
The NpcCopMoveWalk script inversely has a function to look at the player and uses this to chase the player when the star level is high.

Death Scripts.
Each individual civilian and police have a NpcCivDeath and NpcCopDeath script respectively that contains their current health value. Each time a bullet or car hits one of them, this health is reduced. When the health value goes below 0, the individual dies. When an NPC dies, they are removed from the list of active NPCs in their manager, and they fall to the ground, spawning blood and turning off their collider. They also call the proper function in the NpcCopManager to increase the star level and the function in the score script to increase the score.