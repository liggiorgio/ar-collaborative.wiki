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
3. Select the **AR Camera** game object in the scene hierarchy, and set its tag to `MainCamera`.

Your project hierarchy should now look like this:

![Sample scene hierarchy](https://github.com/liggiorgio/ar-collaborative/blob/master/Wiki/wiki_0.png)

## Create the Basic Components

In this section, we will create the basic building blocks of a multiuser shared session.

### Creating the ARC Manager

In this section, we will add an ARC Manager.

1. Right-click in the Hierarchy tab of the Main Unity Window.
2. Select **Create Empty**.
3. Rename the `GameObject` **ARC Manager**.

> There should only be one **ARC Manager** in your scene. It is the object that contains the `ARCSetupManager` component. You may get unexpected results if you create more than one **ARC Manager**.

4. Select **ARC Manager**.
5. Click **Add Component** in the Inspector Tab.
6. Select **ARC** from the list shown.
7. Select the `ARCSetupManager` component from the list displayed.
8. Save your scene.

### Setting up CaptainsMess

You may have noticed that when adding the `ARCSetupManager` component, a `CaptainsMess` component is added as well. This is because the ARC library requires it to manage networking. We will now set it up with a user Prefab and a network event listener.

#### Creating an object to spawn for each connected user

1. Right-click in the Hierarchy tab of the Main Unity Window.
2. Select **Create Empty**.
3. Rename it **ARC User**.
4. Add an `ARCUser` component.
5. Click the **Assets** folder.
6. Create a new folder and call it **Prefabs**.
7. Make **ARC User** a prefab by dragging it to the **Prefabs** folder you just created.
8. Delete **ARC User** from the scene.

> We remove **User** because we will be using **CaptainsMess** to spawn the user. The library cannot track objects that start in the scene.

9. Select **ARC Manager**.
10. Inside the `CaptainsMess` component tab, locate the `Player Prefabs` field.
11. Drag the user prefab from above into the empty slot.

#### Creating an object to invoke networking events

1. Right-click in the Hierarchy tab of the Main Unity Window.
2. Select **Create Empty**.
3. Rename it **ARC Listener**.
4. Add an `ARCSessionListener` component.
5. Select **ARC Manager**.
6. Inside the `CaptainsMess` component tab, locate the `Listener` field.
7. Drag the **ARC Listener** game object from the Hierarchy into the empty slot.

### Creating an object to spawn for the current session

1. Right-click in the Hierarchy tab of the Main Unity Window.
2. Select **Create Empty**.
3. Rename it **ARC Session**.
4. Add an `ARCSession` component.
5. Click the **Assets** folder.
6. Make **ARC Session** a prefab by dragging it to the **Prefabs** folder.
7. Delete **ARC Session** from the scene.
8. Select **ARC Listener**.
9. Inside the `ARCSessionListener` component tab, locate the `Shared Session Prefab` field.
10. Drag the **ARC Session** prefab from above into the empty slot.

### Creating a static scenery

1. Right-click in the Hierarchy tab of the Main Unity Window.
2. Select **Create Empty**.
3. Rename it **Scenery** and centre it at `(0, 0, 0)`.
4. Create some 3D objects and place them around the scene.
5. Select all 3D objects above and parent them to the **Scenery** object.
6. Click the **Assets** folder.
7. Make **Scenery** a prefab by dragging it to the **Prefabs** folder.
8. Delete **Scenery** from the scene.
9. Select **ARC Manager**.
10. Inside the `ARCSetupManager` component tab, locate the `Static Scene Prefab` field.
11. Drag the **Scenery** prefab from above into the empty slot.

## Create a User Interface

The current object setup is enough for a simple scene. Since the ARC library needs user input to work, we will create a user interface to interact with it. While this mainly consists of GUI elements, the `ARCSetupManager` component exposes some meaningful fields too.

### Creating the setup UI

1. Right-click in the Hierarchy tab of the Main Unity Window.
2. Select **UI > Button**. A **Canvas** object with a `Canvas` component will be created automatically.
3. Rename the button `GameObject` **ButtonStart**.
4. Expand the **ButtonStart** hierarchy, and select the nested **Text** `GameObject`.
5. Inside the `Text` component tab, locate the `Text` field and change its content to "Start".
6. Create three more buttons, rename them **ButtonCancel**, **ButtonCapture**, and **ButtonContinue** respectively, and change their description text accordingly.

### Making the UI buttons interactive

1. Select **ButtonStart** in the Hierarchy tab of the Main Unity Window.
2. Inside the `Button` component tab, locate the `On Click()` Event field.
3. Click `+` to create a slot.
4. Select **ARC Manager** and drag it in the empty `Object` field.
5. Click "No Function".
6. Select **CaptainsMess > AutoConnect ()**.

> We are adding a *listener* to the button's `OnClick` event. When the button is clicked (or tapped), the `CaptainsMess.AutoConnect()` function will be triggered.

7. Repeat steps 1-6 for the other three buttons:
   - **ButtonCancel:** add the `CaptainsMess.Cancel()` function.
   - **ButtonCapture:** add the `ARCSetupManager.CaptureImage()` function.
   - **ButtonContinue:** add the `ARCSetupManager.SubmitCapturedImages()` function.

### Showing/hiding the UI




---

<div align="center">

| [⟨ Prev](https://github.com/liggiorgio/ar-collaborative/wiki/How-ARC-Works) | [Next ⟩](https://github.com/liggiorgio/ar-collaborative/wiki/Building-on-%22Hello-ARC%22) |
|-|-|

</div>