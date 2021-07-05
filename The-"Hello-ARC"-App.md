This "Hello World" tutorial walks you through creating a project, installing the ARC library, and creating the basic components for your first networked game.

## Requirements

This tutorial requires a Unity version that supports the [Multiplayer HLAPI](https://docs.unity3d.com/Manual/UNetUsingHLAPI.html), the [AR Foundation](https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@4.0/manual/index.html) package, and the [ARCore](https://docs.unity3d.com/Packages/com.unity.xr.arcore@4.0/manual/index.html) or [ARKit](https://docs.unity3d.com/Packages/com.unity.xr.arkit@4.0/manual/index.html) XR plugins.

## Create a new project in Unity

1. Open the Unity Hub.
2. Click New.
3. Select type "3D".
4. Rename the project "Hello World".
5. Select the location to save the project.

## Import the required libraries

See the documentation linked above to install HLAPI, AR Foundation and its XR plugins, as well as configuring your project for a mobile AR app.

## Import the ARC library

See the [Importing the Library](https://github.com/liggiorgio/ar-collaborative/wiki/Importing-the-Library) guide to install the ARC library.

## Setting up a Sample Scene

First, we must create a basic AR scene for the project. According to the [Scene Setup](https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@4.0/manual/index.html#scene-setup) manual:

1. Right-click in the scene hierarchy.
2. Select **XR > AR Session** and **XR > AR Session Origin** from the context menu.
3. Select the "AR Camera" game object in the scene hierarchy, and set its tag to "MainCamera".

Your project hierarchy should now look like this:

![Sample scene hierarchy](asd)

## Create the Basic Components

In this section, we will create the basic building blocks of a multiuser shared session.

### Creating the ARC Setup Manager

In this section, we will add an ARC Setup Manager and define its session settings.

1. 

---

<div align="center">

| [🡄 Prev](https://github.com/liggiorgio/ar-collaborative/wiki/How-ARC-Works) | [Next 🡆](https://github.com/liggiorgio/ar-collaborative/wiki/Building-on-%22Hello-ARC%22) |
|-|-|

</div>