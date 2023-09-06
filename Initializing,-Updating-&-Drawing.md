## Page contents
1. [Init, Update and Draw](#init-update-and-draw)
2. [Setting up the screen](#setting-up-the-screen)
3. [Loading assets](#loading-assets)
4. [Using assets](#using-assets)
5. [Initializing & using UI components](#initializing--using-ui-components)

## Init, Update and Draw
The three core methods for your game are `Init`, `Update`, and `Draw`. Here's a basic template:

```csharp
using Microsoft.Xna.Framework;

namespace MonoZenith;

public partial class Game
{
    /* Initialize game vars and load assets. */
    public void Init()
    {
        
    }

    /* Update game logic. */
    public void Update(GameTime deltaTime)
    {
        
    }
    
    /* Draw objects/backdrop. */
    public void Draw()
    {
        
    }
}
```

## Setting up the screen
Modify screen properties using helper methods in the `Init` method:

```csharp
/* Initialize game vars and load assets. */
public void Init()
{
   SetScreenSize(800, 600);
   SetBackgroundColor(Color.White);
   SetWindowTitle("My game");     
}
```
## Loading assets
Load assets from the `Content` folder using provided methods:

```csharp
Texture2D myImage;
SoundEffect mySound;
SpriteFont myFont;

/* Initialize game vars and load assets. */
public void Init()
{
   myImage = LoadImage("Textures/myImage.png");
   mySound = LoadSound("Audio/mySound.wav");
   myFont = LoadFont("myFont");
}
```

## Using assets
Incorporate assets into your game's logic and rendering:
    
```csharp
/* Update game logic. */
public void Update(GameTime deltaTime)
{
   if (GetKeyDown(Keys.Space))
   {
      mySound.Play();
   }
}

/* Draw objects/backdrop. */
public void Draw()
{
   DrawImage(myImage, new Vector2(100, 100));
   DrawText("Hello world!", myFont, new Vector2(100, 100), Color.Black);
}
```

## Initializing & using UI components
Initialize UI components in the `Init` method. Update and draw them in the `Update` and `Draw` methods, respectively:

```csharp
Button myButton;
    
/* Initialize game vars and load assets. */
public void Init()
{
    SetScreenSize(800, 600);
    SetBackgroundColor(Color.White);
    
    // Initialize button
    myButton = new Button(
        this,                          // Game reference
        new Vector2(400, 300),         // Position
        400, 100,                      // Width, Height
        "Click me!", 2, Color.White,   // Text, Font Size, Text Color
        Color.Black,                   // Button Color
        3, Color.Red);                 // Border Width, Border Color
    }

/* Update game logic. */
public void Update(GameTime deltaTime)
{
    myButton.Update(deltaTime);
    myButton.SetOnClickAction(() => DebugLog("UwU"));
}
    
/* Draw objects/backdrop. */
public void Draw()
{
    myButton.Draw();
}
```