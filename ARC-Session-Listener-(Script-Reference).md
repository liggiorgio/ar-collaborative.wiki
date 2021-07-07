[`SWITCH TO MANUAL`](https://github.com/liggiorgio/ar-collaborative/wiki/ARC-Session-Listener)

## Description

Registers the **ARC Session** prefab to the NetworkManager. Exposes **CaptainsMess** events related to the networking system. For a detailed explanation of events and their usage, see the [CaptainsMess dedicated page](https://github.com/hengineer/CaptainsMess).

## Properties

| | |
|-|-|
| `public GameObject sharedSessionPrefab;` | A networked GameObject instantiated for each user connected to the lobby. |

## Events

| | |
|-|-|
| `public UnityEvent startConnecting` | UnityEvent invoked on connection started. |
| `public UnityEvent stopConnecting` | UnityEvent invoked on connection stopped. |
| `public UnityEvent serverCreated` | UnityEvent invoked on server created. |
| `public UnityEvent joinedLobby` | UnityEvent invoked when joining a network lobby. |
| `UnityEvent leftLobby` | UnityEvent invoked when leaving a network lobby. |
| `UnityEvent countdownStarted` | UnityEvent invoked when CaptainsMess countdown starts. |
| `public UnityEvent countdownCancelled` | UnityEvent invoked when CaptainsMess countdown stops. |
| `public ARCStartGameEvent startGame` | UnityEvent invoked when the session starts. |
| `public UnityEvent abortGame` | UnityEvent invoked when the session is aborted. |

---

<div align="center">

| [⟨ Prev](https://github.com/liggiorgio/ar-collaborative/wiki/ARC-Setup-Manager-(Script-Reference)) | [Next ⟩](https://github.com/liggiorgio/ar-collaborative/wiki/ARC-Session-(Script-Reference)) |
|-|-|

</div>