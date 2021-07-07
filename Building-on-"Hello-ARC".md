In this tutorial, we will build on the work we have already done in Hello ARC. We will also add in a few more features. We will be covering the following:

- Spawning objects in the session space.
- Making objects interactive.
- Basic player interaction.
- Including networked physics.

## Requirements

This tutorial requires a Unity version that supports the [Multiplayer HLAPI](https://docs.unity3d.com/Manual/UNetUsingHLAPI.html), the [AR Foundation](https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@4.0/manual/index.html) package, and the [ARCore](https://docs.unity3d.com/Packages/com.unity.xr.arcore@4.0/manual/index.html) or [ARKit](https://docs.unity3d.com/Packages/com.unity.xr.arkit@4.0/manual/index.html) XR plugins, as well as an AR-capable mobile device.

We recommend that you complete [the "Hello ARC" guide](https://github.com/liggiorgio/ar-collaborative/wiki/The-%22Hello-ARC%22-App) before starting this one.

## Creating a new static scenery

This section will create a new static scenery for the app.

1. Right-click in the Hierarchy tab of the Main Unity Window.
2. Select **3D Object > Plane**.
3. Rename it **Platform** and centre it at `(0, 0, 0)`.
4. Click the **Assets** folder.
5. Make **Platform** a prefab by dragging it to the **Prefabs** folder.
6. Delete **Platform** from the scene.
7. Select **ARC Manager**.
8. Inside the `ARCSetupManager` component tab, locate the `Static Scene Prefab` field.
9. Drag the **Platform** prefab from above into the empty slot.

## Let users interact in the session

### Adding actions for users

This section will add a Script to the existing **ARC User** with actions that can be performed.

1. Click the *Assets* folder.
2. Create a new folder and call it *Scripts*.
3. Create a script called `UserActions`.
4. Open the **ARC User** prefab.
5. Add the `UserActions` script as a component.
6. Open the `UserAction.cs` script.
7. Edit the `UserAction.cs` script to match the following.


<details>
  <summary>Click to show/hide the Code.</summary>

```
using ARC;
using UnityEngine;
using UnityEngine.Networking;
using UnityEngine.UI;

public class GameActions : NetworkBehaviour
{
    public Button readyButton;
    public Button spawnButton;
    public Button grabButton;

    ARCUser user;

    void Start()
    {
        user = GetComponent<ARCUser>();
        
        if (isLocalPlayer)
        {
            GetComponentInChildren<Canvas>().enabled = true;
            ARCSetupManager.manager.sessionEvents.sessionAnchorCreated.AddListener(EnableReadyButton);
        }
    }

    void EnableReadyButton()
    {
        readyButton.gameObject.SetActive(true);
    }

    public void SpawnCube()
    {
        CmdSpawnCube(user.localCameraPosition + 3f * user.localCameraForward, user.localCameraRotation);
        Invoke("GrabCube", 0.1f);
    }

    public void GrabCube()
    {
        CmdGrabCube(user.localCameraPosition, user.localCameraRotation);
    }

    [Command]
    void CmdSpawnCube(Vector3 position, Quaternion rotation)
    {
        ARCSession.Spawn(ARCSession.session.SharedSessionPrefabs[0], position, rotation);
    }

    [Command]
    void CmdGrabCube(Vector3 position, Quaternion rotation)
    {
        if (user.interactingEntity != null)
            user.interactingEntity.Release(user, position, rotation);
        else
        {
            int layer = 1;
            ARCEntity candidate = ARCSession.RaycastEntity(position, rotation * Vector3.forward, 5f, layer);

            if (candidate != null)
            {
                candidate.Grab(user, position, rotation);
            }
        }
    }
}
```
</details>

### Adding a UI for users

1. Open the **ARC User** prefab.
2. Right-click in the Hierarchy tab of the Main Unity Window.
3. Select **UI > Button**. A **Canvas** object with a `Canvas` component will be created automatically.
4. Rename the button `GameObject` **ButtonReady**.
5. Expand the **ButtonReady** hierarchy, and select the nested **Text** `GameObject`.
6. Inside the `Text` component tab, locate the `Text` field and change its content to "Ready".
7. Create three more buttons, rename them **ButtonSpawn** and **ButtonGrab** respectively, and change their description text accordingly.
8. Set all buttons inactive.
9. Select the **Canvas** `GameObject` and disable its `Canvas` component.

### Making the UI buttons interactive

1. Select **ButtonReady** in the Hierarchy tab.
2. Inside the `Button` component tab, locate the `On Click()` Event field.
3. Click `+` to create a slot.
4. Select **ARC User** and drag it in the empty `Object` field.
5. Click "No Function".
6. Select **ARCUser > SendReadyToBeginMessage ()**.
7. Add another slot for **ButtonStart** and assign the `GameObject.SetActive` function with argument `false`.

> This lets the session begin only when everyone is ready. If you want to test the app on your own, select the `CaptainsMess` component in the **ARC Manager** `GameObject`, locate the `Min Players` field, and change its value to `1`.

8. Select **ButtonSpawn** in the Hierarchy tab.
9. Inside the `Button` component tab, locate the `On Click()` Event field.
10. Add a slot for **ARC User** and assign the `GameAction.SpawnCube` function.
11. Select **ButtonGrab** in the Hierarchy tab.
12. Inside the `Button` component tab, locate the `On Click()` Event field.
13. Add a slot for **ARC User** and assign the `GameAction.GrabCube` function.

### Showing/hiding the UI

1. Select **ARC User** in the Hierarchy tab.
2. Inside the `ARCUser` component tab, locate the `Game Started ()` Event field.
3. Add a slot for **ButtonSpawn** and assign the `GameObject.SetActive` function with argument `true`.
4. Add another slot for **ButtonGrab** and assign the `GameObject.SetActive` function with argument `true`.
5. Inside the `GameActions` component tab, locate the `Ready Button` field.
6. Drag the **ButtonReady** object from the Hierarchy into the empty slot.
7. Inside the `GameActions` component tab, locate the `Spawn Button` field.
8. Drag the **ButtonSpawn** object from the Hierarchy into the empty slot.
9. Inside the `GameActions` component tab, locate the `Grab Button` field.
10. Drag the **ButtonGrab** object from the Hierarchy into the empty slot.

## Create objects to interact with

1. Right-click in the Hierarchy tab of the Main Unity Window.
2. Select **3D Object > Cube**.
3. Rename the new `GameObject` **InteractingCube**.
4. Click **Add Component** in the Inspector Tab.
5. Select **ARC** from the list shown.
6. Select the `ARCEntity` component from the list displayed.
7. Click **Add Component** in the Inspector Tab.
8. Select **Physics > Rigidbody** from the list shown.
9. Click the **Assets** folder.
10. Make **InteractingCube** a prefab by dragging it to the **Prefabs** folder.
11. Delete **InteractingCube** from the scene.
12. Open the **ARC Session** prefab.
13. Inside the `ARCSession` component tab, locate the `Shared Session Prefabs` field.
14. Click `+` to create a slot.
15. Drag the **InteractingCube** prefab from above into the empty slot.

## Testing the new app

In this new version of the app, users can now interact with some cubes that behave according to the laws of physics. Cubes can be created, grabbed and released, and stacks can be made too. And everyone can see each other interacting in real time.

There are more actions available for entities: rotate, scale, throw, snap to position. All these are available with dedicated settings you can access in the Inspector tab.

---

<div align="center">

| [⟨ Prev](https://github.com/liggiorgio/ar-collaborative/wiki/The-%22Hello-ARC%22-App/_edit) | [Next ⟩](https://github.com/liggiorgio/ar-collaborative/wiki/The-Session-Reference-Frame) |
|-|-|

</div>