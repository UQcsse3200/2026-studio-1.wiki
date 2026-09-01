# Base Enemies
Basic enemies are skeleton warriors.
Enemies will be made with modularity in mind, meaning swappable and equippable weapons

### Base Enemy Movement:
Using the Platform Base NPC Factory, NPCs built with the purpose of existing and interacting in a platforming environment can be created.
This is largely thanks to the _PlatformWanderTask_, which extends off WanderTask to replicate its behavior in a horizontally based game environment.
Using dual raycasts downwards, the ground can be detected by the entity using the task and reset its wandering starting point from the ground instead of the air. It also waits to be grounded before attempting to move.
The Platform Wander Task, and by extension the Platform Base NPC, are built around the use of the Physics Engine's gravity, and therefore will have unintended effects in environments without it.
#### Tests:
JUnit tests have mock components and services to ensure that gravity has an effect on the NPC and is working as intended.
JUnit also tests PlatformWanderTask for the wanderStart event is still sent just as if it were its superclass.
Otherwise manual testing must be done for more active functionality:
* `>debug on` for enemy collision boxes, wander start position (small magenta box) and floor raycasts (dual while lines downwards).
* Check NPC properly falls to the ground without strange movement.
* Ensure NPC is not moving in any direction other than down while in the air.
* Wander start position should be on the ground, and if airborne, attached to the NPC.

Other possible types of enemies are:
- skeleton warrior
- minotaur
- centaur
- cyclops
- medusa
- pegasus
- hydra
- poseidon
- zeus

# Entity animations

Entity animations are handled using an `AnimationController` which directly extends from a `Component`. As of now there are the following `AnimationController` classes:- 

* [SkeletonAnimationController](SkeletonAnimationController)