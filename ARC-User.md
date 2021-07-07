[`SWITCH TO SCRIPTING`](https://github.com/liggiorgio/ar-collaborative/wiki/ARC-User-(Script-Reference))

A **User** represents each user in a session as a reference. It also updates its position and rotation in the session local space, so that other users can see its current location if needed. An example use case could be displaying a nameplate on top of each user: it will be visible and move according to that user's movement in the physical space.

![ARC User inspector preview](https://github.com/liggiorgio/ar-collaborative/blob/master/Wiki/wiki_10.png)

## Properties

| Property | Function |
|----------|----------|
| **Update Rate** | Number of network updates per second. If greater than 5, updates are sent via an unreliable channel. |
| **Movement Threshold** | If a user moves further than this distance, updates start to be sent. |
| **Rotation Threshold** | If a user rotates more than this angle, updates start to be sent. |

## Events

For a detailed explanation of events and their usage, see the [CaptainsMess dedicated page](https://github.com/hengineer/CaptainsMess).

| Property | Function |
|----------|----------|
| **Client Enter Lobby** | UnityEvent invoked when entering a network lobby. |
| **Client Exit Lobby** | UnityEvent invoked when exiting a network lobby. |
| **Client Ready** | UnityEvent invoked when the current user's ready status changes. |
| **Game Started** | UnityEvent invoked when the countdown is over and the session starts. |
| **Grab Event** | UnityEvent invoked when grabbing an ARC Entity. |
| **Release Event** | UnityEvent invoked when releasing an ARC Entity. |

---

<div align="center">

| [⟨ Prev](https://github.com/liggiorgio/ar-collaborative/wiki/ARC-Session) | [Next ⟩](https://github.com/liggiorgio/ar-collaborative/wiki/ARC-Entity) |
|-|-|

</div>