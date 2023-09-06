## Page Contents
1. [Tilemap Reading](#tilemap-reading)
   - [Using TiledSharp](#using-tiledsharp)
2. [Known Issues](#known-issues)
3. [Maintenance](#maintenance)

## Tilemap Reading
Reading tilemaps is not built into MonoZenith. However, for reading tilemaps, the framework TiledSharp is recommended. TiledSharp is a versatile library that enables you to work with Tiled Map Editor's map format seamlessly. It allows you to import and use tilemaps in your MonoZenith projects, enhancing your game world's richness and complexity.

### Using TiledSharp
To learn how to integrate TiledSharp into your MonoZenith project and leverage its features, you can refer to the example provided [here](https://github.com/Temeez/TiledSharp-MonoGame-Example/blob/master/TiledSharp%20MonoGame%20Example/Game1.cs). This example demonstrates the process of reading and utilizing tilemaps effectively, expanding the possibilities for your game design.

## Known Issues
While MonoZenith strives for seamless game development, it's essential to be aware of a few known issues:

- Only the "pixel.ttf" font can be used due to conversion limitations. We are actively working on resolving this limitation in future updates.
- Currently, assets need to be placed inside the `Content` folder within the `bin` directory. This is not the intended behavior, and we are committed to addressing this issue in future releases.
- Particle transparency works optimally with light backdrops. We recognize this limitation and plan to enhance particle transparency with various background types in the future.

## Maintenance
This project is maintained by [Nick Jordan](https://www.linkedin.com/in/nick-jordan-11247bba/). Your feedback and engagement are vital for improving MonoZenith. If you have any questions, suggestions, or inquiries, please feel free to [contact](mailto:nickjordan2002@gmail.com) us. Your contributions help shape the future of MonoZenith and make it a better tool for game developers.
