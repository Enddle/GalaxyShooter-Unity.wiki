These notes are intended to supplement the course teaching for Video Game Design using Unity 2017.  It is best to be in class to actually see what is being typed, clicked on, opened, and so on.  If you miss class, these directions will tell you want needs to be completed to catch up with the rest of the class but without the visual aspect of the lesson it may be difficult.  Finding a partner to walk you through what was done in class may be helpful.

#	Course goals
*	Overview
    *	Basics of video game development
    *	Both 2d and 3d games
    *	Complete games, project based
    *	Don't just copy and paste, understand the code
    *	Logic behind solutions
    *	In-class, teacher-lead projects
    *	In-class, hands-on individual projects
*	Specific objectives
    *	Learn the basics of C# language
    *	Explore the Unity environment
    *	Work with and search the Unity API (application program interface)
    *	Experiment with post-processing effects
    *	Access the Asset Store
    *	Use the Unity animation system
    *	Problem solving
#	What can you do in Unity?
*	Game engine
*	Indie and AAA level companies
*	Examples (https://en.wikipedia.org/wiki/List_of_Unity_games)
    *	Dues Ex, Assassins Creed, Hearthstone
*	These directions – 2D Galaxy Shooter
*	These directions – 3D First Person Shooter
#	Galaxy shooter introduction
*	C# fundamentals
*	Unity API
*	Collisions
*	User input
*	Power ups
#	Project setup introduction
*	Install Unity
*	Activate collaboration service
*	Create commits
*	Install assets
*	Apply shaders
#	Installing Unity
*	Notes based on Unity3d version 2017.4
*	https://store.unity.com/download?ref=personal 
    *	Should be pre-installed in the lab
    *	Install on your laptops if you wish, both pc/mac
        *	Include components (pc)
            *	Unity 2017
            *	Documentation
            *	Standard assets
            *	Visual studio 2017
*	Need a Unity account
    *	Unity3D.com - Profile Pic – Create a Unity ID
#	Creating a project
*	Run Unity – Login with Unity ID
*	+new
    *	Name: Galaxy Shooter
    *	Template: 2D
    *	Location: choose a location
        *	Local drive increases performance vs. online location
    *	Analytics: Off
    *	Create project
        *	May take a few minutes
#	Unity editor
*	Update available to 2018, did NOT update to avoid differences between editor and notes
*	Parts of the editor
    *	Project panel
        *	Displays assets (3d models, 2d textures, sprites, audio, etc.)
    *	Scene view panel
        *	Main window
        *	2d/3d toggle
        *	Design level
        *	Prototype ideas
    *	Hierarchy panel
        *	Displays all objects in the game
        *	Make a camera
            *	Click on Create, Camera
            *	Click on the Camera object, look at Inspector panel for details
    *	Inspector Panel
        *	Displays details about selected items
    *	Toolbar
        *	Manipulation tools
        *	Play/pause/stop of the game
        *	Collaboration tools
        *	Layers and layout tools
    *	Game View
        *	Live view of the game you are creating
*	Customize Unity setup
    *	Layout, Tall
    *	Drag game view below scene parallel to the project panel
    *	Project panel, menu, one-column layout
    *	Window menu, console, attach next to game view tab
    *	Personally, I like having the scene, game view, and console all on the same panel as tabs
#	Unity collaborate
*	Unity3d.com, sign in, profile, organizations
    *	Name the organization (mine:  DeWitt, Chris – Game Creations)
    *	Projects, create new project, Galaxy Shooter, assign to your organization, create
    *	Enable Unity collaborate, 
        *	It may say "Don't have any data yet" or something similar, that is ok
*	Unity editor, window menu, services, Unity ID, Link, select collaborate, turn on collaborate
    *	File, save scene, save to assets folder of the project folder, name it Game
    *	Click collaboration services, open the collaborate toolbar, type Initial Commit, publish now
*	This is version control, very important in the industry, easy to roll back to a previous version.  Commit after each set of changes that are made
#	Importing assets into Unity
*	You must keep your assets organized
    *	Small game, hundreds of assets
    *	Studio project, thousands of assets
*	Download 2D_Galaxy_Assets.zip from course page, rename as GalaxyShooterAssets, unzip
*	Open unzipped folder, copy 2DGalaxyAssets into GalaxyShooter folder
*	Drag the game folder into our project view
*	Asset organization
    *	Audio
    *	Materials
    *	Sprites
    *	right-click, create, folder, name it _scenes
        *	Drag your Game scene into _scenes folder
*	Blue icons mean changes have been made
*	Commit these changes
    *	Pull down Collab menu, "imported course assets", publish now.
    *	It may not let you since we didn't really change settings/code
#	Creating your galaxy
*	Game tab, set aspect ratio to 16:9
    *	Full HD, computer monitor size
*	Right-click hierarchy panel, 3d object, quad
    *	Definition:  Quad – two triangles that make a square
*	Inspector panel
    *	Rename quad to Galaxy
    *	Set position, x to 0, y to 0
    *	Set scale, x to 16, y to 9
*	Scene panel, click the skybox button (looks like mountains) to remove the background
*	Materials folder, right-click, create, material, name it Galaxy_mat
    *	Inspector, standard, FX, galaxy
    *	Drag Galaxy_mat to the Galaxy object in the hierarchy
    *	Run the game, see the parallax look, don't stop the game yet
    *	Select Galaxy_mat
        *	Set scrolling x to 0, z to 0
        *	Set scrolling y to 300 (it should scroll down)
        *	Set scrolling y to 50 (or your choice)
        *	Stop the game
        *	Make sure your scrolling changes stayed
*	Sprites folder, SpaceBG_Overlay, drag it onto the Galaxy object in the hierarchy
    *	Resize it to match the Galaxy_mat
    *	Select the SpaceBG_Overlay, inspector panel, sorting layer
        *	Add sorting layer, +, name it background
        *	Add another sorting layer, name it foreground
    *	Set the overlay to the background layer
#	What to expect going forward
*	The space background was provided this time, but everything else you will write on your own
*	In the future, if you need to find something, Google it
#	Introduction to creating the player
*	Next we will create the player, work on some transformations, start learning C# specifically variables and if statements, and get some user input
*	We will restrict the player movement and adjust the speed
#	Player setup
*	Open the sprites folder, find the Player_Turn_Left folder, and drag the first sprite (#00000) to the hierarchy
    *	Rename it player
    *	Scale it to 0.35 for x, y, and z
    *	Set it to the foreground layer
    *	Move it to the lower left of the scene view
*	Make a new folder called Scripts
    *	Right-click the scripts folder, create, C# script, name it Player.
    *	Double-click the script, it should open Visual Studio (or MonoDevelop for Mac)
        *	If not opened in correct program, in Unity, go to Edit, Preferences, External Tools, External Script Editor, pull down and set
        *	(Visual studio) First time, skip login, choose color scheme
        *	Issues
            *	Windows firewall blocked access and needed admin, cancelled and was ok
            *	Targeting wrong/uninstalled framework (v3.5), told it to change to an installed newer one (vv4.6:1)
            *	30-day trial had expired.  Chose to check for updated license on office 365 and that worked.
            *	Player class not loaded.  Had to close Visual studio and double-click the player again.
    *	Definition:  Player.cs is a class or a behavior in Unity
    *	In Unity, drag the Player script to the Player object to connect them
        *	Notice that the Player object now has a player component in the inspector panel
    *	Look at Player.cs
        *	Class syntax
            *	public class Player (class name must match filename!)
            *	:MonoBehaviour (: means inherits from, MonoBehaviour is what all components are made of)
                *	If a class doesn't inherit from MonoBehaviour, it cannot be dragged onto a Unity object
            *	void Start() and void Update() are provided by MonoBehaviour
            *	Imported code (libraries for prewritten code)
                *	Using System.Collections;  
                *	Using System.Collections.Generic;
                *	Using UnityEngine; 
        *	Start, add Debug.Log("Hello!");
            *	Each statement must end with a semicolon (;)
            *	Back to Unity, run the game, see Hello! In the bottom-left and in the console view one time
        *	Update, add Debug.Log("Hi!");
            *	Stop Unity and rerun, multiple?
        *	Unity, select Player object, click on the blue book icon in the inspector to open the Unity API.  Click on Scripting API, open UnityEngine, look for MonoBehaviour (under classes)
            *	OR, Google Unity Scripting API MonoBehaviour
                *	From docs.unity3d.com
            *	Note the description, functions, messages
                *	Note onCollision, onMouseDown, Start, and Update
                *	Never rename given methods, even with upper/lower case, or they won't match the API and they won't work the way they are supposed to
            *	Choose Start, and look at the code snippet (example)
#	Setting the starting position
*	Player.cs, Start(),
     Debug.Log("Name: " + transform.name);
     Debug.Log("Xpos: " + transform.position.x);
     Debug.Log(transform.position);  // shows Vector3 (x,y,z)
*	Careful, misspell Log to log, or forget a semicolor, then run the program,  you will see a syntax error in the console window
*	What do we want to do?
    *	// current = new position
transform.position = new Vector3(0,0,0);
*	We could use this to make a teleportation system
#	Moving the player
*	Look at the Unity API Transform, translate method.
    *	transform.Translate
*	Player.cs 
    *	Update
        *	transform.Translate(Vector3.right);
            *	Goes too fast
        *	transform.Translate(new Vector3(1,0,0));
            *	Ugly, better way below
        *	Transform.Translate(Vector3.right);
            *	Too fast, 60fps, 60 meters per second
        *	transform.Translate(Vector3.Right * Time.deltaTime);
            *	Real time, 1 meter per second, too slow
        *	transform.Translate(Vector3.Right * 5 * Time.deltaTime);
            *	5pms, good, but what about slow down and speed up?
            *	Use a variable
        *	public float speed = 5.0f;
transform.Translate(Vector3.Right * speed * Time.deltaTime);
            *	Unity inspector, should see speed now, can change in real time during play to prototype changes, not saved during play!
#	User Input Challenge
*	Unity, edit, project settings, input
    *	Axes, horizontal, name, buttons -+, alternates, axis (x axis)
*	float horizontalInput = Input.GetAxis("Horizontal");
transform.Translate(Vector3.Right * speed * horizontalInput * Time.deltaTime);
    *	Input.GetAxis will be –1 or +1
*	Challenge:  Code the Up/Down on your own
#	Challenge Review: User Input
*	float verticalInput = Input.GetAxis("Vertical");
transform.Translate(Vector3.Up * speed * verticalInput * Time.deltaTime);
#	Player bounds challenge
*	We need to limit the up/down and wrap the left/right motion
*	If statements
*	If(transform.position.y > 0)
     transform.position.y = new Vector3(transform.position.x, 0, 0);
*	Challenge 1: finish the y-axis constraints so the Player cannot leave the bottom of the screen
*	Challenge 2: write code so the x-axis movement will wrap around to the other side of the board
#	Challenge Review: Player bounds
*	Y-axis constraints:
else if(transform.position.y < -3.8f)
     transform.position.y = new Vector3(transform.position.x, -3.8f, 0);
*	X-axis wrap around:
if(transform.position.x > 7.5f)
     transform.position.x = new Vector3(-7.5f, transform.position.y, 0);
else if(transform.position.x < -7.5f)
     transform.position.x = new Vector3(7.5f, transform.position.y, 0);
#	Code cleanup
*	private void Movement()
     move all move code here
*	movement();
     call method
*	Change speed field to private and add [SerializeField]
    *	Private is safer, don't allow access
    *	Unity gives us a way to keep prototyping by SerializeField
#	Online community
*	https://unity3d.com/community/user-groups
    *	Unity users in general (Columbus/Youngstown)
*	http://www.gamedevjon.com/discord
    *	Original creator of this example
#	Introduction to shooting
*	Prefabs, spawning, art, cool down system
#	Laser setup
*	Sprites folder, laser, drag to hierarchy
    *	Set layer to foreground
    *	Inspector, color, choose color you prefer
    *	Scale, 0.45x, 0.3y, 0.45x (your choice)
    *	Location, move until it looks good on the player (0, 0.7, 0)?
*	Def: Prefab – a prefab is a reusable game object stored in the project.  When added it adds an instance/clone of the original.  Any changes made to the original/prefab are applied to all of the clones.  Any changes made to an instance you must APPLY to the prefab.
*	Game, create, folder, Prefabs
    *	Drag laser into prefabs folder
        *	It should turn blue notating a change was made
#	Instantiating prefabs
*	Google how to spawn an object in unity
    *	Unity manual, look at Instantitate () in scripting API
    *	Object.Instantiate (Unity engine, classes, object, Instantiate)
*	Player.cs
    *	Fields
     [SerializeField] private GameObject LaserPrefab;
        *	Go to Unity, drag prefab into the field!
    *	Update()
     if(Input.GetKeyDown(KeyCode.Space))
     {
Instantiate(LaserPrefab);
// run game, hit spacebar, laser is on/under ship
// replace with
Instantiate(LaserPrefab, transform.position, Quaternion.identity);
// laser now at player position, but still under
Instantiate(LaserPrefab, transform.position + new Vector3(0, 0.7f, 0), Quaternion.identity);
     }
#	Laser behavior
*	Scripts, create, C# script, name it Laser, drag it to the Laser prefab
*	[SerializeField] private float speed = 10.0f;
*	Update()
transform.Translate(Vector3.Up * speed * Time.deltaTime);
*	Run, notice the lasers keep going and the clones/instances stay in the hierarchy
    *	This is bad coding, inefficient, poor performance
*	Challenge: use conditional statements (if statements) to destroy the laser instances after they have left the screen.  You may have to Google the Unity destroy code.
#	Challenge review: Laser behavior
*	Scripting API, destroy, Object.Destroy, Destroy(this.gameObject)
*	Laser.cs, Update()
if(transform.position.y > 5) Destroy(this.gameObject);
*	Extra challenge: add mouse left-click for firing as well
    *	|| Input.GetMouseButton(0) to Player Update()
#	Cool down system
*	No spamming of constant laser shots
*	Unity API, look up Time.time (time elapsed since the game started)
*	[SerializeField] private float fireRate = 0.25f;  //slow down
*	[SerializeField] private float canFire = 0.05;  // time passed
*	If(Time.time > canFire) { // if elapsed game time
     Instantiate(…);  // shoot
     canFire = Time.time = fireRate; } // update to next shot allowed time
#	Code cleanup
*	Change private variable names to _fireRate and _canFire, good convention
*	Create Shoot() method and move code in
*	Call Shoot() method
*	Delete original laser object from the hierarchy
#	Introduction to Power ups: triple shot
*	Create, collect, and fire a triple shot for a limited time
#	Challenge: triple shot
*	Can you create a triple shot object
#	Challenge review: triple shot
*	Drag LaserPrefab into hierarchy, duplicate twice, arrange in triple shot arrangement, name one LaserLeft, LaserRight, LaserCenter
    *	Right-click, create, empty (ctrl-shift-n), name TripleShot, drag all 3 lasers into new object (one object with 3 children)
    *	Make TripleShot a prefab and drag to folder, delete original, assign to inspector field
*	public bool canTripleShot = false;
*	[SerializeField] GameObject _tripleShotPrefab;
    *	Unity, drag TripleShotPrefab to field
*	If(canTripleShot)
Instantiate(_tripleShotPrefab, transform.position + new Vector3(0, 0.7f, 0), Quaternion.identity);
else do regular
*	Laser, Update()
if(transform.parent != null) Destroy(transform.parent.gameObject);
#	Collision detection
*	Goal: collect objects, trigger triple shot
*	Sprites folder, power ups, triple shot, powerup3_0008_00000, move to hierarchy, 
    *	Rename to TripleShotPowerUp
    *	Set to foreground
    *	Scale to 0.3 on x, y, and z
*	Scripts folder, new, C# script
    *	Rename to PowerUp
    *	Attach to TripleShotPowerUp object
    *	Fields
        *	[SerializeField] private float _speed = 3.0f;
    *	Update
        *	Transform.Translate(Vector3.down * _speed + Time.deltaTime);
        *	Run, just moves down the screen
*	Collisions
    *	Definition:
        *	Physics based: when two objects hit they bounce off in corresponding directions
        *	Triggered event: when two objects hit they continue on and go through each other
    *	Select Player, add component (bottom of inspector panel), type in BoxCollider2D
        *	Click edit collider, adjust the green box to fix the size of the player, click edit to finish
    *	Select the power up, add component, type in Circle collider 2d
        *	Click edit collider, shrink the radius, adjust the y so the collider radius just covers the green circle area on the power up
        *	Run, and nothing happens!  Why?  At least one of the objects must have a rigid body!
    *	Select the player, add component, type rigid body 2d
        *	Set the gravity scale to 0.
        *	If you don't the object will be affected by gravity
        *	Run, the objects bounce off each other, physics based by default
    *	Select the player, inspector panel, box collider 2d component, check isTriggered
        *	Now the objects will pass through instead of bounce
    *	Select the power up, inspector panel, circle collider 2d, check isTriggered
*	Power up script
    *	Google "triggered collision unity"
        *	Collider.OnTriggerEnter(Collider), for 3d
        *	Collider2d is the one we want, see the OnTriggerEnter2D method
    *	New method (not in Start() or Update(), 
private void OnTriggerEnter2D(Collider2D other)
{
    Debug.Log(Other);  // when run, it should print Player 
}
#	Script communication in Unity
*	Definition: scripts need to be able to share information between each other 
*	Goal: access the player, turn the tripleShot boolean to true, destroy the power up
*	Google Unity GetComponent
*	Select player inspector, set tag (top) to Player
*	Power up script, OnTriggerEnter2D method
if(other.tag == "Player") {  
 Player player = other.GetComponent<Player>();
if(player != null)
player.canTripleShot = true; }
    *	If the other is identified as a Player, and there really is one supplied, then set the boolean
#	power down routine
*	Goal: remove the tripleShot after a few seconds
*	Google: Unity coroutine
*	Player script
    *	New method
public IEnumerator TripleShotPowerDownRoutine() {
yield return new WaitForSeconds(5.0f);
canTripleShot = false; }
*	PowerUp.cs
    *	After the if, but before the Destroy
    *	StartCoroutine(player.TripleShotPowerDownRoutine());
    *	Run, doesn't work!!!
        *	When you destroy an object running a coroutine, the coroutine stops too!  So it never got to wait the 5 seconds before turning to false
*	Player script
    *	Public void tripleShotPowerUpOn() {
canTripleShot = true;
StartCoroutine(TripleShotPowerDownRoutine()); }
*	PowerUp.cs
    *	Remove tripleShot = true;
Remove StartCoroutine(player.TripleShotPowerDownRoutine());
    *	Replace with player.TripleShotPowerUpOn();
#	PowerUp speed boost intro
*	Create another power up for a speed boost
#	Speed boost setup
*	Goal: setup, collectible, change to modular/reusable script
*	PowerUp folder, speed, drag the 00000 item into the hierarchy
    *	Name is SpeedPowerUp
    *	Scale 0.3 on x, y, and z
    *	Set to the foreground
    *	Add a CircleCollider2D, edit it
    *	Set isTriggered to true
    *	Drag the PowerUp script onto the SpeedPowerUp object
        *	Problem, now it acts like a TripleShot!
*	PowerUp script
*	Field
    *	[SerializeField] private int powerUpID;  // 0 is triple, 1 is speed, 2 is shield
        *	Look at inspector, set TripleShot to 0, Speed to 1
*	Update
    *	If(powerUpID == 0) {
// enable TripleShot }
else if(powerUpID == 1) {
// enable Speed Boost }
else if(powerUpID == 2) {
// enable shields }
#	Challenge: speed boost
*	Hints: 
    *	Player script, boolean for speedBoost, movement to set boost on for 1.5 times normal speed, method to enable speed PowerUp, coroutine method to power down speed boost
    *	PowerUp script, enable speed boost
#	Challenge review: speed boost solution
*	Player
    *	public bool canSpeedBoost = false;
    *	Update
        *	If(canSpeedBoost) {
transform.Translate(Vector3.Up * speed * 1.5 * Time.deltaTime);
else // regular movement
    *	public void SpeedBoostPowerUpOn() {
canSpeedBoost = true;
StartCoroutine(SpeedBoostPowerDownRoutine()); }
    *	public IEnumerator SpeedBoostPowerDownRoutine() {
yield return new WaitForSeconds(5.0f);
canSpeedBoost = false; }
*	PowerUp
    *	Player.SpeedBoostPowerUpOn();
#	Enemy introduction
*	Create an AI object, build AI behavior, create damage systems, and add explosions
#	Enemy setup
*	Sprites folder, enemy, explode, sequence, enemyTurnLeft…00000, drop into hierarchy
    *	Move a bit off center
    *	Resize if wanted
    *	Bring to the foreground
    *	Add a boxCollider2d and edit the bounding box
    *	Activate isTriggered
*	Laser, drag prefab into scene
    *	Add a boxCollider2d and edit the bounding box
    *	Activate isTriggered
    *	Add a rigidBody2d
    *	Set the gravity to 0
    *	Apply the prefab (so all versions have these changes)
*	Convert power ups and enemy into prefabs as well
#	Challenge: creating enemy behavior
*	Goal: enemies move down the screen at a preset speed, when they move off the bottom of the screen, reposition it on the top at a randomly selected x-position
*	Scripts folder, new, C# script, named EnemyAI
    *	Attach to the enemy prefab
    *	Apply the prefab
#	Challenge review: creating enemy behavior
*	EnemyAI.cs
    *	Fields
        *	[SerializeField] private float _speed = 2.5f;
    *	Update
        *	transform.Translate(Vector3.down * _speed * Time.deltaTime);
if(translate.position.y < -6.5f) {
float xPos = Random.Range(-6.5f, 6.5f);
transform.position = new Vector3(xPos, 6.5f, 0); }
#	Challenge: damage control
*	Goal: 
    *	player has three lives
    *	collision between the enemy and the player (enemy destroyed, player loses a life, player destroyed if 0 lives left)
    *	collision between the enemy and a laser (enemy destroyed, laser destroyed)
    *	Note: The EnemyAI will have to check 2 different colliders.  To make this easier, select the Enemy and set the tag to Enemy then apply the prefab.  Select the Laser and set the tag to Laser then apply that prefab.  
#	Challenge review: damage control
*	EnemyAI.cs
    *	Private void OnTriggerEnter2D(Collider2D other) {
    if(other.tag == “Laser”){
        if(transform.parent != null) {
            Destroy(other.transform.parent.gameObject);}
            Destroy(this.gameObject);}}
    else if(other.tag == “Player”) {
        Player player = other.GetComponent<Player>();
        if(player != null){
            player.Damage();}
        Destroy(this.gameObject);}}}
*	Player.cs
    *	public int Lives = 3;
    *	public void Damage() {
    Lives--;  // (or Lives = Lives – 1;)
    if(Lives < 1)
        Destroy(this.gameObject); }
    *	Run and see what happens.  The laser should work, but the triple shot does not. 
        *	Drag a TripleShot to the hierarchy and open it
        *	The LaserLeft, LaserCenter, and LaserRight don’t have any colliders!
        *	Select all 3 lasers at the same time
            *	Add component, boxCollider2D
            *	Add component, rigidBody2D
            *	Set gravity to 0
            *	Tag all 3 as Laser
            *	Apply the TripleShot prefab
#	Challenge: enemy explosion
*	In Unity, pull down the Window menu and choose Animation.  Drag it so you can see the sprite files.
*	Create a new folder called Animations.
*	To create a custom animation
    *	From the sprites folder, drag the first frame of Enemy_Explode to the hierarchy and name it Enemy_Explosion.  Set it to the foreground and apply the changes.
    *	In the Animation panel press create, name it Enemy_Explosion, save it to the Animations folder.
    *	In the sprites folder/Enemy, shift-select all 58 of the frames and drag them into the animation view.  Hit play to see the animation.  Stop the animation, and save it.
*	Look in the Animation folder, there should be an Enemy_Explosion clip (icon is a block with a diagonal) and an Enemy_Explosion controller (icon is a block with many smaller blocks).
    *	Double-click the Enemy_Explosion controller to open a controller window
    *	See that as soon as the animation enters it will play the Enemy_Explosion animation
*	Select the Enemy_Explosion object in the hierarchy, there is now an animator component in the inspector
*	In the animation folder, select the animation, and deselect loopTime
    *	Run the game and you should see an immediate explosion
*	Make the Enemy_Explosion into a prefab and delete the original
*	On your own, instantiate an Enemy_Explosion every time the enemy ship is destroyed
#	Challenge review: enemy explosion
*	[SerializeField] private GameObject _EnemyExplosion;
(before each Destroy(this.gameObject))
Instantiate(_EnemyExplosion, transform.position, Quaternion.identity);
*	In the Enemy inspector, drag the Enemy_Explosion prefab to the Enemy_Explosion field and apply the prefab
#	Challenge: player explosion
*	Repeat the above steps for the player explosion
*	Sprites folder, explosion, drag the first frame into the hierarchy, name it Explosion, and set it to the foreground
*	Select the Explosion object, open the animation panel, create a new animation named Explosion in the Animations folder
*	Drag all 157 frames into the animation view
*	Turn the Explosion into a prefab
*	Select the animation and uncheck the loop field
*	Delete the original object in the hierarchy
*	Challenge: apply the explosion to the player
#	Challenge review: player explosion
*	Player.cs
    *	[SerializeField] private GameObject _explosionPrefab;
    *	Instantiate(_explosionPrefab, transform.position, Quaternion.identity);
*	Inspector, drag the Explosion prefab to the corresponding Serialized field
*	If the explosion appears underneath the ship, set the Explosion objects orderInLayer to 1 so it appears above the ship
#	Shield power ups introduction
*	Goal: to create a PowerUp that will trigger a shield effect that will absorb one damage then turn off
#	Challenge: shield power up
*	Create a power up that will appear and move like the triple shot power up, that will also collide with the Player as needed.
#	Challenge review: shield power up
*	Unity
    *	Sprites, shield power up, first frame, drag to hierarchy, name ShieldPowerUp
    *	Attach PowerUp.cs script
    *	Scale to 0.3 x,y, and z
    *	Add component CircleCollider2d, adjust and trigger
    *	Set Power Up ID to 2
    *	Make a prefab, apply
    *	Select Player, assign the ShieldPrefab to the serialized field
*	PowerUp.cs
    *	Field
        *	public bool canShield = false;
    *	Method
        *	public void ShieldPowerUpOn() {
  canShield = true;}
    *	OnTriggerEnter2D
        *	if(powerupID == 2) 
    player.ShieldPowerUpOn();
#	Visualize the shields
*	Unity, sprites folder, shield, drag the first shield frame into the hierarchy, name it Shield
    *	Note, drop it onto the player so it becomes a child of the player object
    *	Move the actual shield picture onto the player picture.  Set the layer to 1 so it covers the ship.
    *	Set the Shield object to inactive (inspector, first checkbox at the top) to make it disappear
*	Player.cs
    *	Fields
        *	[SerializeField] private GameObject _shieldGameObject;
        *	Save, and drag the Shield to the field in the inspector
    *	Google Unity SetActive for a GameObject 
    *	ShieldPowerUpOn method
        *	_shieldGameObject.SetActive(true);
    *	Damage
        *	if(canShield){
    canShield = false;
    _shieldGameObject.SetActive(false); }
#	Animating shields
*	Unity, select the shield, open the animation window, create a new animation called ShieldAnimation, and save it into the Animations folder
*	Drag all of the Shield frames into the Animation window
*	Test the animation (have to turn the shield object on to see it), change the speed to 15 frames per second
*	Turn off the shield object
#	Spawn manager introduction
*	Need to add enemies and power ups at random places and random times
*	We will do this as a separate file to keep it out of the main code
*	We will add a spawn manager, determine the spawn rate, and the random positions
#	Spawn manager setup
*	Definition:  an empty game object with a script attached that will control the spawning of power ups and enemies
*	Hierarchy, right-click, new empty game object, name it SpawnManager
*	Scripts, create, new C# script, name it SpawnManagerScript
    *	Attach it to the SpawnManager object
*	SpawnManager.cs
    *	[SerializeField] private GameObject _enemyShipPrefab;
    *	[SerializeField] private GameObject [ ] _powerUps;
        *	This will create an Array which is a variable that can hold multiple items not just one.  We will use it to hold all three types of power up objects.  We can then get to each one by writing _powerUps[0], _powerUps[1], _powerUps[2].  Note that in computer science you almost always start counting at 0
    *	Unity, SpawnManager, inspector
        *	connect the enemy to the prefab field
        *	set the PowerUps array size to 3, and connect all three power ups
#	Challenge: enemy spawning
*	Spawn every 5 seconds in random x positions at the top of the screen
*	Use a game loop to control the start and stop
*	Definition: game loop, code that repeats as long as the game is running
#	Challenge review: enemy spawning
*	SpawnManager.cs
    *	Goal: spawn every 5 seconds
    *	New method
        *	IEnumerator EnemySpawnRoutine() {
    while(true) {  // endless loop, change later to while player is alive
        Instantiate(_enemyShipPrefab, new Vector3(Random.Range(-6.5f, 6.5f), 6.5f, 0, Quaternion.identity);
        yield return new WaitForSeconds(5.0f); }}
    *	Start
        *	StartCoroutine(EnemySpawnRoutine());
#	Power up spawning
*	SpawnManager.cs
    *	New method
        *	IEnumerator PowerUpSpawnRoutine() {
    while(true) { // will change later
        int randomPowerUp = Random.Range(0,3);
        Instantiate(_powerUps[randomPowerUp], 
        new Vector3(Random.Range(-6.5f, 6.5f, 0),
        Quaternion.identity);
        yield return new WaitForSeconds(5.0f); }}
    *	Start
        *	StartCoroutine(PowerUpSpawnRoutine());
#	User interface introduction
*	Goal: add a title screen that you click to begin the game, and add a score display that increments each time an enemy is destroyed
#	UI manager setup
*	Goal: display lives remaining out of 3, the current score, a title screen, and implement pressing a key to start the game
*	Unity, hierarchy, right-click, UI, choose Image
    *	What does this do?
        *	Creates a Canvas where all UI components will be stored
        *	Puts all UI in a new layer
        *	Gives an Event System for messaging
    *	Rename the image component to PlayerLives
    *	Sprites folder, drag the no_lives image to the source image for the PlayerLives
    *	Select the canvas, press f (zooms in to the selected object), drag the no_lives image to where you would like it positioned for your game
    *	Set the PlayerLives canvas to the Three lives image
*	Scripts, create a new script named UImanager.cs and connect it to your canvas
    *	This will handle all UI separate from the gameplay code
*	Field
    *	public Sprite [ ] lifeImages;  // another array
        *	Unity, set the lifeImages size, and drag the images to populate it
#	Lives display
*	Note: in the UImanager.cs we will only accept messages, but never send them back, just in case the object is destroyed before a message was delivered
*	UImanager.cs
    *	Libraries (very top)
        *	Using UnityEngine.UI;  // hooks to prewritten code to make UI work
    *	Field
        *	public Image livesImageDisplay;
        *	Unity inspector, drag the PlayerLives image to the field
    *	new method
        *	public void UpdateLives(int currentLives) {
    lifeImageDisplay.sprite = lifeImages[currentLives]; }
*	Player.cs
    *	Field
        *	private _uiManager;
    *	Start
        *	_uiManager=GameObject.Find(“Canvas”).GetComponent<UIManger>();

if(_uiManager !=null) {
_uiManger.UpdateLives(numLives); }
    *	Damage
        *	numLives--;
_uiManger.UpdateLives(numLives);
#	Challenge: score system
*	Select canvas, right-click, UI, choose Text
    *	Inspector, text, color, set to white
    *	Move to the upper-right-hand corner
*	If you zoom/scale your game, the lives display in score don’t seem to move with the background
    *	Click the lives, go to the inspector, click the Anchor icon, select top-left
    *	Anchor the text to the top-right
*	Change the actual text in the inspector to read “Score: 0”
    *	Change the size to 20 (your choice)
    *	Set the Horizontal Overflow to Auto
    *	Name it Score
*	UImanager.cs
    *	Field
        *	public int score;
public Text scoreText;
    *	New method
        *	public void UpdateScore() {
    score += 10; 
    scoreText.text = “Score: “ + score; }
    *	Unity
        *	Drag score to the scoreText field in the inspector
*	Challenge: enemy scoring
    *	Get a handle to the UIManager, call the update score method
#	Challenge review: score system
*	EnemyAI.cs
    *	Field
        *	private UIManager _uiManager;
    *	Start
        *	_uiManager = GameObject.Find(“Canvas”).GetComponent<UIManager>();
    *	OnTriggerEnter2D
        *	_uiManger.UpdateScore();
#	Challenge: starting a new game
*	Goal: when you hit the space bar, you spawn the player, turn off the title screen, reset the score, and when the player dies you turn on the title
*	Unity, hierarchy, canvas, create, UI, Image
    *	Make it 512x512
    *	Name it Title
    *	Set the source image to MainMenu sprite
    *	Anchor it to the center
    *	Stretch icon, both directions (bottom-right icon)
#	Challenge review: starting a new game
*	Create a new empty game object and name it GameManager
*	Add a script and name it GameManager.cs and attach it to the object
*	Make Player a prefab and remove the original
*	Add the Player prefab as a child to the GameManager object
*	GameManager.cs
    *	Field
        *	public bool gameOver = true;
    *	Update
        *	If(gameOver == true) {
    if(Input.GetKeyDown(KeyCode.Space)) {
        Instantiate(player, new Vector3(0,0,0), Quaternion.identity);
        gameOver = false;
        _uiManager.HideTitleScreen(); }
    *	Field
        *	private UIManager _uiManager;
    *	Start
        *	_uiManager = GameObject.Find(“Canvas”).GetComponent<UIManager>();
*	UImanager.cs
    *	Field 
        *	public GameObject titleScreen;
    *	new methods
        *	public void HideTitleScreen() {
    titleScreen.SetActive(false); }
        *	public void ShowTitleScreen() {
    titleScreen.SetActive(true); }
*	Unity
    *	Drag the Title_Screen image to the field in the inspector for the Canvas
*	Player.cs
    *	Field
        *	private GameManager _gameManager;
    *	Start
        *	_gameManager = GameObject.Find(“GameManager”).GetComponent<GameManager>();
            *	Notice, finding GameManager not Canvas this time
    *	Damage
        *	In if(numLives<1) code, before the Destroy
        *	_gameManager.gameOver = true;
_uiManager.ShowTitleScreen();
*	UImanager.cs
    *	HideTitleScreen
        *	ScoreText.text = score;
#	Challenge: spawn behavior fix
*	When the title screen is showing, we are still spawning enemies
*	Goal:  halt enemy and power up spawning when the game is not running
*	Look at the infinite loop we created, figure out how to change that from while(true) to run while the gameOver == false
*	Maybe the player upon instantiation can communicate to the spawn manager to begin the spawning by starting the coroutines
#	Challenge review: spawn behavior fix
*	SpawnManager.cs
    *	Field
        *	private GameManager _gameManager;
    *	Start
        *	_gameManager = GameObject.Find(“GameManager”).GetComponent<GameManager>();
    *	SpawnRoutines
        *	Change while(true) to while (_gameManager.gameOver == false)
    *	New method
        *	public void StartSpawnRoutines() {
    StartCoroutine(EnemySpawnRoutine());
    StartCoroutine(PowerUpSpawnRoutine()); }
*	Unity
    *	Remove power ups and enemies from the scene
*	Player.cs
    *	Field
        *	Private SpawnManager _spawnManager;
    *	Start
        *	_spawnManager = GameObject.Find(“SpawnManager”).GetComponent<SpawnManager>();

if(_spawnManager != null) {
    _spawnManager.StartSpawnRoutines(); }
#	Code cleanup
*	Goal:  remove the power up instances once they leave the screen
*	PowerUp.cs
    *	Update
        *	If(transform.position.y > -6.5f){
    Destroy(this.gameObject); }
*	Unity, new script called ExplosionEffect.cs
    *	Start
        *	Destroy (this.gameObject, 4.0f);  // added 4 second delay
    *	Unity
        *	Add ExplosionEffect.cs script to both the explosion and the enemy explosion prefabs.  Apply the change to each when done.
#	Unity Effects (FX) introduction
*	Sound, background music, particle effects
*	FX, animation system, 2017 post-production effects
#	Challenge: studio sound effects
*	Unity
    *	select the main camera, inspector, see the audio listener
        *	Add component, audio source
        *	Add audio folder, music_background to the source
        *	Set it to loop
    *	Select the player prefab
        *	Add component, audio source
        *	Add laser_shot to the source, uncheck Play On Awake
            *	The sound would have played immediately
*	Player.cs
    *	Field
        *	Private AudioSource _audioSource;
    *	Start
        *	_audioSource = GetComponent<AudioSource>();
            *	// we don’t need the GameObject.Find(“”) because we are already inside the player class!
    *	Shoot
        *	_audioSource.Play(); every time you fire
*	Enemy prefab
    *	Add component, audio source, connect explosion_sound, uncheck Play On Awake
*	EnemyAI.cs
    *	Field
        *	private AudioSource _audioSource;
    *	start
        *	_audioSource = GetComponent<AudioSource>();
    *	OnTriggerEnter2D
        *	_audioSource.Play();  //each time it is destroyed
    *	Run the program...it did not play
        *	Why?  The enemy object is destroyed too soon after the sound was played so we didn’t hear it
*	Fix, replaces code in the EnemyAI.cs
    *	Note:  AudioClip give us a solution to the problem
    *	Field
        *	[SerializeField] private AudioClip _clip;
*	Unity
    *	Drag the explosion_sound to the serialized field
    *	Remove the audio source component by clicking the gear icon and removing component
*	EnemyAI.cs
    *	At each destroy, AudioSource.PlayClipAtPoint(_clip, transform.position);
        *	Run this and it is hard to hear the clip
    *	Change transform.position to Camera.main.transform.position 
        *	since the camera is “closer” to the audience the sound should be louder
        *	If that doesn’t work, try GameObject.Find(“Camera”).transform.position
*	Challenge: add sounds for the power ups
#	Challenge review: power up sounds
*	PowerUp.cs
    *	Field
        *	[SerializeField] private AudioClip _clip;
    *	OnTriggerEnter2D
        *	AudioSource.PlayClipAtPoint(_clip, GameObject.Find(“Camera”).transform.position, 1f);  //1f is volume
*	Unity
    *	Drag power_up_sound to serialized field in inspector
#	PowerUp animations
*	Shields
    *	Unity, select the ShieldPowerUp prefab, drag it to the hierarchy, make sure it is selected
    *	Open the animation view, create a new animation called shield_PowerUp and save it in the animations folder
        *	Drag all of the shield animation frames into the animation view
    *	Look at the ShieldPowerUp, select the animator component, double click on the controller so see the visual state behavior
    *	Apply the prefab then test it
*	Speed
    *	Drag in a speed PowerUp, add a new animation called Speed_PowerUp saved in the Animations folder
        *	Drag all of the speed animation frames into the animation view
    *	Verify the visual state behavior
    *	Apply the prefab then test it
*	Triple shot
    *	Drag in a TripleShot
    *	Select all three laser objects (left, center, right) at the same time
    *	Add a new animation called TripleShot_PowerUp
        *	Drag all of the laser animation frames into the animation view
*	Apply all three prefabs
*	Remove the objects from the hierarchy
#	Thruster animation
*	Drag a Player prefab into the hierarchy
*	Drag the first frame of the thruster animation as a child of the player
    *	Name it Thruster
    *	Set the sorting layer to the foreground
    *	Move it to the back of the ship
    *	Resize to 1,1,1
    *	Adjust the position as needed
    *	Set the order in the layer to 1
*	Create a new animation called Thrusters
    *	Add all of the thruster animation frames
    *	Adjust the frame rate if desired (24?)
*	Select the Player, apply the prefab
*	Test it
#	Player engine failure
*	Set up the images
    *	Drag a player into the hierarchy, drag the first frame of player_hurt animation onto the player as a child
        *	Adjust the size, location, foreground, and order to make it look like the left engine is on fire
    *	Control-D to duplicate the player_hurt object
        *	Move it to make it look like the right engine is on fire
    *	Turn both Off in the inspector
*	Set up the animations
    *	Select the left engine, add a new animation called Engine_Failure, with all of the appropriate frames
    *	Select the left engine, copy the animation component
        *	Right engine, inspector, transform component, gear icon, paste component as new
        *	Left engine animation, drag to the animation component
*	Player.cs
    *	Field
        *	[SerializeField] private GameObject [ ] _engines;  // another array
*	Unity
    *	Set the size of the array and drag the left and right engines to the fields
    *	Apply the changes to the prefab
*	Player.cs
    *	Field
        *	private int _hitCount = 0;
    *	Start
        *	_hitCount = 0;
    *	Damage
        *	Inside the no shield if
            *	If(_hitCount == 1)
    _engines[0].SetActive(true);
else if(_hitCount == 2)
    _engines[1].SetActive(true);
#	Enemy thruster setup
*	Transfer the ship thruster to the enemy
    *	Drag the enemy prefab to the hierarchy
    *	Drag the player prefab to the hierarchy
    *	Make the thruster a prefab and drag it to the enemy as a child
    *	Erase the player
*	Adjust the enemy thruster
    *	Scale to appropriate size such as 0.1, 0.2, 0.2
    *	Rotate z to 180
    *	Move the thruster to the enemy’s engine location
    *	Duplicate the thruster for the other engine
    *	Select the engine, apply the prefab, delete the original, and test it
#	Player animation controller
*	Goal: add some animation to the player’s ship when it moves left and right
*	Drag a player prefab into the hierarchy and select it
*	Create three movement animations (left, right, and idle)
    *	Create a new animation called Player_Turn_Left
        *	Save to the animations folder
        *	Drag all 9 frames of the player turn left animation into the animation
        *	Turn off the loop
    *	Select the player, select the animation, click the drop-down arrow
        *	Create a new clip called Player_Turn_Right
            *	Add the sprites
            *	Turn off the loop
        *	Create a new clip called Player_Idle
            *	Add only the first sprite #0000
    *	Apply the prefab
*	Activate the animations
    *	Select the player then double-click its animation controller
        *	See all three clips listed
        *	Right-click the Player_Idle block, set it as the layer default state
        *	Right-click the Player_Idle block, choose make transition, and drag it to the Player_Turn_Right (it should make an arrow from Idle to Right)
    *	Creating a visual state behavior
        *	Click the Parameters tab (upper left), +, bool
            *	Create a Turn_Right and a Turn_Left parameter
        *	Click the Conditions tab (left), +, Turn_Right, and set it to true
        *	Right-click the transition right and set it to idle
        *	Right-click the transition right and set Turn_Right to false
        *	Repeat this process for the Turn_Left
    *	Create a new script named Player_Animations and add it to your Player object
    *	Player_Animations.cs
        *	Field
            *	Private Animator _anim;
        *	Start
            *	_anim = GetComponent<Animator>();
        *	Google unity SetBool
    *	Update
        *	If(Input.GetKeyDown(KeyCode.A) || Input.GetKeyDown(KeyCode.LeftArrow) {
    _anim.SetBool(“Turn_Left”, true);
    _anim.SetBool(“Turn_Right”, false; }
        *	If(Input.GetKeyUp(KeyCode.A) || Input.GetKeyUp(KeyCode.LeftArrow) {
    _anim.SetBool(“Turn_Left”, false);
    _anim.SetBool(“Turn_Right”, false; }
        *	Do the same thing for D and the Right Arrow keys
    *	Apply the player prefab and remove the player
#	Post processing effects
*	Definition: full screen effects that are built-in to Unity that are applied to what the camera sees prior to displaying it for the user
*	Warning: make a backup of your files before doing this next step as it will make some considerable changes in both your folder structure and in the Unity editor itself
*	Unity, windows menu, Asset Store
    *	Search for the Post Processing Stack by Unity Essentials
        *	Download the stack and accept the terms
        *	Import into Unity
        *	Update the collaboration
        *	Restart unity
    *	This makes a new folder called Post Processing

* If you get a compilation error on MinDrawer.cs after downloading and importing the post-processing effects, double-click on the error, and add the following code on line 3:

    *	`using MinAttribute = UnityEngine.PostProcessing.MinAttribute; // added`

*	Create a profile for post effects
    *	Unity, your game, make a new folder called PostEffects
    *	Right-click the Post Processing folder, choose new, post-processing profile, and name it Space_Profile
    *	Right-click your camera, add component called post processing behavior, and drop in the Space_Profile
*	Apply some post effects
    *	Drag the following into your hierarchy so you can see them all
        *	Enemy
        *	Player
        *	PowerUp
        *	Laser
    *	Note: these changes didn’t show in the scene view but you can see them in the game view
    *	Click on the Space_Profile and turn on Bloom
        *	This will give your game an aura or glare
            *	Set the intensity to around 5.4 or desired level
            *	Set the threshold to 1 or desired level
    *	Click on the Space_Profile and turn on Color Grading
        *	This will change the overall color feeling of your game
            *	Set tone mapper to none
            *	Adjust the temperature
                *	Low accents blues
                *	High accents reds
                *	Set it to -22 or desired level
            *	Set post exposure to 1.42
                *	Brightness
            *	Set the saturation to 1.13 or desired level
            *	Set the contrast to 0.75 or desired level
    *	Click the Space_Profile and turn on Vignette
        *	This will put an edge or frame on the overall game
            *	Set the intensity to 0.95 or desired level
            *	Set the roughness to 0 or desired level
    *	Save, remove the objects, test your game
#	Introduction to building your final game
*	Unity can export your game to 20+ different devices including the windows desktop, mobile, web, and so on
#	Building your game
*	Do a final save and publish the changes to the collaboration if you haven’t done so already
*	Unity, file menu, build settings
    *	add all open scenes to the list
*	Web based
    *	select the platform WebGL (for a web based game)
    *	You may have to download the WebGL module
        *	Open the download page
        *	Download the setup file
        *	Run the setup file
    *	Player settings you can change
        *	Set the company name
        *	Set the publisher
        *	Choose a splash screen
    *	Build, make a new folder called Demo_WebGL inside your game folder
        *	The actual export/build may take a few minutes depending on the size of your game
    *	FTP the results to your webserver
*	Windows desktop based
    *	Select the platform Pc/Mac/Linux Stand alone
    *	Set any player settings
    *	Build, make a new folder called PC_Build
        *	Took about 5 minutes to build
        *	Created an exe that we could run
#	Game host
*	For temporary online game hosting
    *	30 days then erased
    *	GameDevJon.com
        *	Follow the link to the Game Host
    *	Build your game as WebGL
        *	Right-click the resulting file and make it into a zip file
    *	Upload the zip file (took about 30 seconds)
    *	Game Host will generate a link you can share with friends
#	Recap and review
*	Topics are generic enough to be used in all sorts of games such as tower defense, platform shooters, really anything
*	Very important: physics for collision detection
*	Very important: user input for control
*	Practice makes perfect, write your own games!