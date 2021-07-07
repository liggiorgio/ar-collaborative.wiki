[`SWITCH TO SCRIPTING`](https://github.com/liggiorgio/ar-collaborative/wiki/ARC-Session-Listener-(Script-Reference))

The **Session Listener** propagates events related to the networking subsystem and exposes them in the editor Inspector. The Listener doesn't have to be a prefab to work, as long as it is already present in the Scene.

![ARC Session Listener inspector preview](https://github.com/liggiorgio/ar-collaborative/blob/master/Wiki/wiki_08.png)

## Properties

| Property | Function |
|----------|----------|
| **Shared Session Prefab** | A networked GameObject instantiated for each user when they connect to the lobby. You can include game logic or other scripts to this GameObject, as well as Commands and RCPs. |

## Events

For a detailed explanation of events and their usage, see the [CaptainsMess dedicated page](https://github.com/hengineer/CaptainsMess).

| Property | Function |
|----------|----------|
| **Start Connecting** | UnityEvent invoked on connection started. |
| **Stop Connecting** | UnityEvent invoked on connection stopped. |
| **Server Created** | UnityEvent invoked when the server is created. |
| **Joined Lobby** | UnityEvent invoked when joining a network lobby. |
| **Left Lobby** | UnityEvent invoked when leaving a network lobby. |
| **Countdown Started** | UnityEvent invoked when CaptainsMess countdown starts. |
| **Countdown Cancelled** | UnityEvent invoked when CaptainsMess countdown stops. |
| **Start Game** | UnityEvent invoked when the session starts. |
| **Abort Game** | UnityEvent invoked when the session is aborted. |

---

<div align="center">

| [⟨ Prev](https://github.com/liggiorgio/ar-collaborative/wiki/ARC-Setup-Manager) | [Next ⟩](https://github.com/liggiorgio/ar-collaborative/wiki/ARC-Session) |
|-|-|

</div>