N2D provides a number of component types. While the list is finite, this doesn't mean that it is necessarily limited. To start, let's take a look at the various components that N2D supports:

### Rendering
* **SpriteRenderer** - A SpriteRenderer renders a single sprite on the screen. Sprites can be either static images or animated using a key-frame animation. Examples of entities that might be rendered with a SpriteRenderer are a player character, a NPC, world props, loot, etc...
* **TileMapRenderer** - A TileMapRenderer renders a tile map. A tile map is just a collection of coordinates, that each map to specific coordinates in an image. Tile maps are used to render things like envrionments, or backgrounds, where the images would be too large to render as a single image.

### Audio
* **MusicSource** - A MusicSource component handles the playback of game music. MusicSource components will _stream_ the music from disk. That is, instead of loading the entire file into memory, it will load it in chunks and play it back as it loads each chunk. This is meant to be used for large, lengthy audio tracks, as it is slower, but saves memory.
* **SoundEffectSource** - A SoundEffectSource component handles the playback of game sfx, such as sword slashing, player jumping, enemy dying, etc... SoundEffectSource components are _sampled_ from disk. That is, when the scene is loaded, the entire sound file is loaded into memory. This is to be used for short audio tracks, as playback is much faster. if you tried to sample a large file, would take up a lot of memory.

### Physics

**The RigidBody component**
The physics system uses Box2D for 2d rigid body physics and collision detection. Adding a RigidBody component to a GameObject will make it succumb to physical forces such as gravity and friction. If a GameObject has an attached RigidBody component, all movement should be done by adding forces or impulses. Updating the position of a GameObject with a RigidBody component attached will result in unexpected behavior. RigidBodies can be set to kinematic, which means it moves under simulation according to its velocity and is unaffected by outside forces. kinematic bodies **do not** collide with other kinematic bodies or Colliders--that is, they will only collide with non-kinematic RigidBodies. 

**Collider components**
Sometimes, you want collision detection and nothing else--no physics simulation or velocity. For these situations, we have Colliders. Colliders are used for things like ground, switches, etc.. things that do not move. Currently, N2D has support for two different Colliders--BoxCollider and CircleCollider. A BoxCollider uses a bounding box, centered on the GameObject, as its collision shape (more on shapes shortly) and a CircleCollider uses a circle centered on its GameObject as its collision shape.

Colliders also have the unique ability to act as sensors. A sensor will receive collision events, but will not react. Normally, when a collision occurs, the two bodies will stop, bounce, etc.., but a sensor will act like nothing happened.

It its important to note that Colliders **do not** collide with other Colliders or kinematic RigidBodies--that is, they will only collide with non-kinematic RigidBodies.

**Collision shapes**
Collision shapes are what determine how (and if) collisions for a body are processed. Currently, N2D has support for two different collision shapes: BoundingBox and Circle. Both RigidBodies and Colliders require a collision shape in order for collisions to be processed. Each collider has its own inherent collision shape--BoxCollider uses a BoundingBox, while CircleCollider uses a Circle. RigidBodies, on the other hand, can have any collision shape, or even no collision shape at all. 

Collision shapes also require a Material that defines their physical properties, such as density, friction, and restitution. These properties will be used to calculate what happens when a collision occurs. For example, a collision shape with a high restitution will bounce.

### Networking
N2D will provide networking APIs, but the specifics have yet to be determined.

### Custom game logic
Aside from the above components that have predefined functionality, N2D also provides a more abstract and extensible component called **Behavior**. This component uses user-created javascript files to provide its functionality. Behavior components are used to provide game specific logic to your GameObjects. See the section on [[Scripting|Scripting]] for more information.