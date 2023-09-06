## Page contents
1. [Colliders](#colliders)
2. [Timers](#timers)
3. [Particle system](#particle-system)
4. [Controller support](#controller-support)

## Colliders
Colliders are used to detect collisions between objects. They can be initialized in the `Init` method and updated in the `Update` method. 
Besides, they can be drawn in the `Draw` method for debugging purposes:

```csharp
private Vector2 pos;
private Collider c;
private Collider c2;

/* Initialize game vars and load assets. */
public void Init()
{
    SetScreenSize(800, 600);
        
    // Create position for collider c
    pos = new Vector2(100, 0);
        
    // Setup colliders
    c = new Collider(this, pos, 50, 50);
    c2 = new Collider(this, new Vector2(100, 100), 50, 50);
}

/* Update game logic. */
public void Update(GameTime deltaTime)
{
    // Stop if c collides with c2
    if (c.CollidesWith(c2))
    {
        return;
    }
        
    // Move c down
    pos.Y += 0.5f;
    c.Update(pos);
}
    
/* Draw objects/backdrop. */
public void Draw()
{
    // Draw colliders
    c.Draw();
    c2.Draw();
}
```

## Timers
Timers are used to execute code after a certain amount of time has passed. The `TimerManager` class is used to manage timers.
A new timer can be initialized using the `CreateTimer` method. For initialization, the timer needs an index (to identify the timer)
and a time (in milliseconds) to wait before executing the code. All timers managed by the `TimerManager` class are updated in the `Update` method.
<br /><br /> 
A `Delay` object stores the index and delay time of a timer. It can be used to easily create and manage timers. If the 'Delay'
serves a different purpose, requiring a different name, a new class can be created that inherits from `Delay`.
```csharp

public partial class Game
{
    private TimerManager _timerManager;
    
    // Delays
    private Delay _walkAnimationDelay; // (index, delay (ms))
    
    /* Initialize game vars and load assets. */
    public void Init()
    {
        _timerManager = new TimerManager();
        
        // Delays
        _walkAnimationDelay = new Delay(0, 1000);
    }

    /* Update game logic. */
    public void Update(GameTime gameTime)
    {
        _timerManager.CreateTimer(_walkAnimationDelay.Index, _walkAnimationDelay.DelayTime);
        _timerManager.Update(gameTime);

        if (_timerManager.TimerOver(_walkAnimationDelay.Index))
        {
            DebugLog("Timer over! Resetting timer...");
            _timerManager.ResetTimer(_walkAnimationDelay.Index);
        }
    }

    /* Draw objects/backdrop. */
    public void Draw()
    {
        
    }
}
```

## Particle system
The particle system is used to create particle effects. It makes use of the `ParticleManager` class, which is initialized 
in the `Init` method. Particles are updated in the `Update` method and drawn in the `Draw` method:

```csharp
private ParticleManager _particleManager;
    
/* Initialize game vars and load assets. */
public void Init()
{
    SetScreenSize(800, 600);
    SetBackgroundColor(Color.White);
    _particleManager = new ParticleManager(this);
}

/* Update game logic. */
public void Update(GameTime gameTime)
{
    _particleManager.CreateParticle(
        null, 
        new Vector2(400, 300), 
        new Vector2(0, -1), 
        Color.Black, 
        5, 
        3);
    _particleManager.Update(gameTime);
}

/* Draw objects/backdrop. */
public void Draw()
{
    _particleManager.Draw();
}
```
To create custom particles (recommended), create a class that inherits from `Particle`. Then, override the `Update`
method to define the particle's behavior:

```csharp
public class MyParticle : Particle
{
    public MyParticle(Game game, Texture2D texture, Vector2 position, Vector2 velocity, Color color, float scale, float lifeTime) 
        : base(game, texture, position, velocity, color, scale, lifeTime)
    {
    }

    public override void Update(GameTime gameTime)
    {
        // Define particle behavior here
    }
}
```

### Controller support
MonoZenith has built-in support for controllers. Properties and methods for controllers can be found in the `Game` class.
Before using controller properties/methods, make sure to check whether a controller is connected using the `ControllerConnected` property.
<br /><br />
If connected, the state of the controller can be accessed using the `GetGamePadState` method. This method returns a `GamePadState` object,
which contains information about the state of the controller. The `GamePadState` object can be used to check whether a button is pressed,
or whether the left or right trigger is pressed. Enumerators are built-in for the PlayStation DualSense and XBOX controller buttons. 
The `GamePadState` object can also be used to get the position of the left and right thumbsticks.
<br /><br />
The controller support has been tested with the PlayStation DualSense controller. The XBOX controller has not been tested yet, 
but should work. This also applies to the PlayStation DualShock 4 controller. Support for other controllers might be added in the future. 

```csharp
/* Initialize game vars and load assets. */
public void Init()
{
    
}

/* Update game logic. */
public void Update(GameTime deltaTime)
{
    if (ControllerConnected)
    {
        GamePadState state = this.GetGamePadState();
        VibrateController(0.5f, 0.5f);
        
        if (state.IsButtonDown((Buttons)DualSenseButtons.Cross))
        {
            DebugLog("Jump!");
        }

        if (HasDPad && HasLeftStick)
        {
            if (state.IsButtonDown((Buttons)DualSenseButtons.Right) ||
                state.ThumbSticks.Left.X > 0.5f)
            {
                DebugLog("Move right!");
            }
        }
    }
}

/* Draw objects/backdrop. */
public void Draw()
{
    
}
```