Welcome to the Basalt wiki!


## Creating your first game
For this, we'll be using the Raylib implementations for each engine component 

### Initializing the engine components
Firstly, we create a new instance of each component and attach it to the engine. Not everything is necessary for the engine to run, the only required components are a Graphics engine and Event bus.

```cs
// Configuration parameters for the engine to use.
var initParams = new WindowInitParams
{
	Title = "Basalt Test Field",
	Width = 1920,
	Height = 1080,
	TargetFps = 120,
	Fullscreen = true,
	MSAA4X = true,
	PostProcessing = false,
};

var logger = new ConsoleLogger(LogLevel.Info); // Logger used by the engine, in this case it'll log everything to the console

var graphicsEngine = new RaylibGraphicsEngine(initParams); // Graphics engine used to render everything. Engine refuses to run without one
graphicsEngine.PostProcessingFragmentShaderPath = Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "resources/shaders/grayscale.fs"); // Optional post processing

var physicsEngine = new PhysicsEngine();
var soundSystem = new RaylibSoundSystem();

// Event bus to communicate events and coordinate everything. Engine refuses to run without one
EventBus eventBus = new EventBus();

// Input system used
RaylibInputSystem inputSystem = new();

// Set every component used
Engine engine = new()
{
	GraphicsEngine = graphicsEngine,
	PhysicsEngine = physicsEngine,
	SoundSystem = soundSystem,
	Logger = logger,
	EventBus = eventBus,
	InputSystem = inputSystem
};
```

### Populating the game world.
There are two ways of doing it. Either manually via code, or by loading a file containing the structure for it.

#### The code way
```cs

// A ground for the playet to sit in
var ground = new Entity();
ground.Transform.Position = new Vector3(0, -1, 0);
ground.AddComponent(new BoxRenderer(ground) { Size = new Vector3(30, 2, 30), Color = Color.Green });
ground.AddComponent(new BoxCollider(ground) { Size = new Vector3(30, 2, 30) });
ground.AddComponent(new Rigidbody(ground) { IsKinematic = true });

Engine.CreateEntity(ground); // Static method to instantiate the entity, otherwise it will not do anything.

// The player object
var entity = new CameraController();
entity.Transform.Position = new Vector3(0, 5, 0);
entity.AddComponent(new BoxRenderer(entity) { Color = Color.Red, Offset = new(0, -2, 0)});
entity.AddComponent(new BoxCollider(entity) { Size = new Vector3(1, 1, 1), Offset = new Vector3(0, -2, 0) });
entity.AddComponent(new Rigidbody(entity) { IsKinematic = false });
entity.AddComponent(new Basalt.TestField.Components.PlayerController(entity));

// You may also attach children objects with entity.AddChildren();
Engine.CreateEntity(entity);
```

#### The file way
To use this, you must have previously serialized the entities to a file. There is a built in function that does this already, ``entity.SerializeToJson()``. After that, you can convert that json back into an entity by using ``Entity.DeserializeFromJson(string json)``.

```cs
// Serializing it
var sphere = new Entity();
sphere.Transform.Position = new Vector3(0, 5, 0);
sphere.AddComponent(new SphereRenderer(sphere ) { Size = new Vector3(0.5f), Color = Color.Blue });
string serialized = sphere.SerializeToJson();
File.WriteAllText("sphere.json", json); // Save it to a file however you'd like

// Deserializing it
var json = File.ReadAllText("sphere.json");
Entity deserialized = Entity.DeserializeFromJson(json);

Engine.CreateEntity(deserialized);
```

### Starting the engine
After you've done all the setup for it, you can finally start the engine. 

> [!IMPORTANT]  
> In some cases you can only load certain data after the engine has initialized like in the Raylib implementation, which certain things such as sounds and models rely on an OpenGL context and the engine only creates one after it has been initialized, it is recommended to start it in a separate thread

```cs
Thread engineThread = new Thread(() => engine.Run());
engineThread.Start();
```

