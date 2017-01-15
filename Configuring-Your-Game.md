Sometimes your game logic itself has parameters you’ll want to tweak often, such as level time or game difficulty. You might have noticed that game systems are initialized using an attribute table, as well. You can use this attribute table to set up any parameters you like, just as you do with entity components.

    [GameSystem]   
    [InspectorType]   
	public class LevelTimerSystem : GameSystem
	{
		/// <summary>
		///   Attribute: Total level time, in turns.
		/// </summary>
		public const string AttributeLevelTime = "LevelTimerSystem.LevelTime";
	  
		/// <summary>
		///   Attribute default: Total level time, in turns.
		/// </summary>
		public const int DefaultLevelTime = 10;
	  
		public LevelTimerSystem()
		{
			this.LevelTime = DefaultLevelTime;
		}
	  
		/// <summary>
		///   Total level time, in turns.
		/// </summary>
		public int LevelTime { get; set; }
	  
		public override void Init(IAttributeTable configuration)
		{
			base.Init(configuration);
	  
			// Read level time from game configuration.
			this.LevelTime = configuration.GetIntOrDefault
				(AttributeLevelTime, DefaultLevelTime);
		}
	}
 
This game configuration can be serialized and de-serialized just like entity blueprints, enabling you to change theses values without having to recompile your game.

	// Create new game.
	var game = new Game();
				
	// Access game configuration file.
	var gameConfigFile = new FileInfo("GameConfig.xml");
	 
	using (var fileStream = gameConfigFile.OpenRead())
	{
		// Deserialize configuration.
		var gameConfigSerializer = new XmlSerializer(typeof(AttributeTable));
		var configuration = (AttributeTable)gameConfigSerializer.Deserialize(fileStream);
	 
		// Initialize game.
		game.StartGame(configuration);
	}