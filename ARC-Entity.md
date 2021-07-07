[`SWITCH TO SCRIPTING`](https://github.com/liggiorgio/ar-collaborative/wiki/ARC-Entity-(Script-Reference))

An **Entity** is an object spawned in the session space that needs synchronisation across all connected clients. It can be an object that moves around, for which you want everyone to see the same position and rotation. Or, it can be an object with a `Rigidbody` component attached, which users can grab, rotate or throw.

There are many parameters to customise the behaviour of an Entity, which give different results depending on your needs.

![ARC Entity inspector preview](https://github.com/liggiorgio/ar-collaborative/blob/master/Wiki/wiki_11.png)

---

## Properties

| Property | Function |
|----------|----------|
| **Update Rate** | Number of network updates per second. Updates are sent only when significant position changes occur. |
| **Movement Threshold** | If an entity moves further than this distance, updates start to be sent. |
| **Snap Threshold** | If a position update moves an entity further than this distance, the position is updated without smoothing. |
| **Smoothing Factor** | The linear interpolation factor applied when updating the position of this object. |
| **Rotation Threshold** | If an entity rotates further than this angle, updates start to be sent. |
| **Snap Threshold** | If an orientation update rotates an entity more than this angle, the orientation is updated without smoothing. |
| **Smoothing Factor** | The linear interpolation factor applied when updating the orientation of this object. |
| **Min Scale** | The minimum value for scaling an entity. This value is intended to be uniform for `localScale`, i.e. the same value is applied to all three components. |
| **Max Scale** | The maximum value for scaling an entity. This value is intended to be uniform for `localScale`, i.e. the same value is applied to all three components. |
| **Smoothing Factor** | The linear interpolation factor applied when updating the scale of this object. |
| **Sleep Threshold** | How long it takes for an entity to stop sending updates after stopping moving. |
| **Is Interactable** | Can users grab/release this entity? |
| **Exclusive Mode** | If enabled, an entity can only be controlled by one user at a time. Otherwise, users can grab (and "steal") objects others are currently interacting with. |
| **Position Mode** | The position the entity moves to when a user grabs it for interaction. |
| **- Center To View** | When grabbed, the entity moves and stays in front of the user. |
| **- Keep Initial Offset** | When grabbed, the entity follows the user and stays at the same relative position. |
| **Position Offset** | If **Center To View** is selected, the entity moves at the current user's position plus this offset. This value represents a vector in the user's local space. |
| **Rotation Mode** | The orientation the entity rotates to when a user grabs it for interaction. |
| **- Keep Initial Rotation** | When grabbed, the entity doesn't rotate with the user while being grabbed. |
| **- Use View Rotation** | When grabbed, the entity keeps its initial orientation and rotates along with the user's view. |
| **- Forklift Mode** | When grabbed, the entity looks forward and follows the user's direction along the Y-axis. |
| **Look Forward** | If **Use View Rotation** is selected, the entity orientation can be forced to be the same as the user's. |
| **Snap To Grid** | If enabled, when released, the entity position is snapped to a spatial grid. |
| **Grid Size** | If **Snap To Grid** is enabled, defines the size of spatial cells for snapping. |

## Events

| Property | Function |
|----------|----------|
| **Grab Event** | UnityEvent invoked when an ARC User grabs the entity. |
| **Release Event** | UnityEvent invoked when an ARC User releases the entity. |

<div align="center">

| [⟨ Prev](https://github.com/liggiorgio/ar-collaborative/wiki/ARC-User) | [Next ⟩](https://github.com/liggiorgio/ar-collaborative/wiki/Scripting-API) |
|-|-|

</div>