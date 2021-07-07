[`SWITCH TO SCRIPTING`](https://github.com/liggiorgio/ar-collaborative/wiki/ARC-Session-(Script-Reference))

The **Session** is a script attached to a GameObject, which is instantiated on each device when successfully connected to a network lobby. The **Session** registers all networked GameObject that will be spawned and destroyed, and manages the sending and receiving of the marker images from the session host. It also exposes useful script functions to perform raycasts in the session local space.

![ARC Setup Manager inspector preview](https://github.com/liggiorgio/ar-collaborative/blob/master/Wiki/wiki_09.png)

## Properties

| Property | Function |
|----------|----------|
| **Shared Session Prefabs** | A list of all GameObjects that can be spawned and destroyed remotely across the network. Each GameObject needs to have a `NetworkIdentity` component attached to it. ARC Entities must be registered here as well, while ARC Users don't. |

---

<div align="center">

| [⟨ Prev](https://github.com/liggiorgio/ar-collaborative/wiki/ARC-Session-Listener) | [Next ⟩](https://github.com/liggiorgio/ar-collaborative/wiki/ARC-User) |
|-|-|

</div>