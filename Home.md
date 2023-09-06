# MonoZenith Wiki

<img src="https://github.com/nickname2002/MonoZenith/blob/main/MonoZenith/bin/Debug/net6.0/Content/Textures/MONOZENITH.png?raw=true" width="600" />

## Page contents
1. [What is MonoZenith?](#what-is-monozenith)
2. [Files & Folders](#what-is-monozenith)
3. [Setup](#setup)

## What is MonoZenith?
**MonoZenith** is a lightweight MonoGame wrapper designed to streamline game development using C#. It aims to simplify the game development process by providing useful abstractions and helper methods, allowing developers to focus on creating engaging gameplay experiences.
The project is currently in development, and is not yet ready for use in production. New features and bug fixes will be added in the future.

## Files & folders
- `bin/Debug/net6/Content` - This folder contains all the assets used in the game.
- `Components` - This folder contains all the UI components that can be used in a MonoZenith game. 
- `Content` - This folder contains the MGCB file, which is used to load assets into the game.
- `Engine` - This contains all the backend logic for the MonoZenith project.
- `Game.cs` - This file contains the remainder of the `Game` class, which is the base class for all games created using MonoZenith. All gameplay related logic needs to be implemented in this file.

````
MonoZenith
├── bin
├─────── Debug
├─────────── net6
├─────────────── Content
├── Components
├─────── Button.cs
├─────── Component.cs
├── Content
├─────── Content.mgcb
├── Engine
├─────── Attachment.cs
├─────── Engine.cs
├─────── GameFacade.cs
├─────── Program.cs
├── Game.cs
├── Icon.bmp
├── Icon.ico
├── MonoZenith.csproj
└── MonoZenith.sln
````

## Setup
You can set up MonoZenith for your project in two ways:

1. Download the .zip folder of the project from GitHub.
2. Fork the project on GitHub and clone it to your local machine for the latest build.

## Usage
To learn how MonoZenith works, check out the following pages:
1. [Initializing, updating & drawing](https://github.com/nickname2002/MonoZenith/wiki/Initializing,-updating-&-drawing)
2. [Supporting gameplay components](https://github.com/nickname2002/MonoZenith/wiki/Supporting-gameplay-components)
