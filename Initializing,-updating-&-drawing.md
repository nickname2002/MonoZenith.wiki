## Page contents
1. [Init, Update and Draw](#init-update-and-draw)
2. [Setting up the screen](#setting-up-the-screen)
3. [Loading assets](#loading-assets)
4. [Using assets](#using-assets)
5. [Initializing & using UI components](#initializing--using-ui-components)
6. [Tilemap reading & drawing](#tilemap-reading--drawing)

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
   myFont = LoadFont("myFont", 1);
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

## Tilemap reading & drawing
Tilemaps are a common technique used in game development to efficiently render 2D environments. In MonoZenith, you can read tilemaps and draw individual tiles from them using specific methods. Here's how you can work with tilemaps:

### Reading a Tilemap

You can load a tilemap into a `Texture2D` format using the `ReadTileMap` method. This method reads a tilemap image and returns a `Texture2D` representing the entire tilemap.

```csharp
private Texture2D _tileMap;

public void Init()
{
    _tileMap = ReadTileMap("Textures/tilemap.png");
}
```

### Reading Tiles from a Tilemap
To retrieve individual tiles from a tilemap, you can use the `ReadTileFromMap` method. This method allows you to specify the tile you want by providing its index and tile size. It returns a `Texture2D` representing the specified tile.
```csharp
private Texture2D _tile;

public void Init()
{
    _tileMap = ReadTileMap("Textures/tilemap.png");
    _tile = ReadTileFromMap(_tileMap, 1, 32);
}
```

### Example Usage
Here's an example of how to use the loaded tilemap and a specific tile in your game:
```csharp
public void Draw()
{
    // Draw an individual tile from the tilemap at position (16, 16)
    DrawImage(_tile, new Vector2(16, 16));
}
```
These methods and techniques are useful for creating 2D environments and backgrounds in your MonoZenith project. Make sure to customize the code to suit your specific game needs.