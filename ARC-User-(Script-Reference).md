[`SWITCH TO MANUAL`](https://github.com/liggiorgio/ar-collaborative/wiki/ARC-User)

## Description

Represents a single user in the current session. Controls user movement (both position and rotation) in the session. 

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