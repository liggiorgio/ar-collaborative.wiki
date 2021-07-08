It is important to understand the difference between ARC session space, AR Foundation session and Unity's world space, and how they work together to bring a multiuser AR experience.

## Session Anchor

When a Session is created, either automatically or by user confirmation, a GameObject called **ARCSessionAnchor** is instantiated in Unity world space. Its starting position is the same as the first marker image scanned:

![Anchor creation first step](https://github.com/liggiorgio/ar-collaborative/blob/master/Wiki/wiki_12.png)

![Anchor creation first step](https://github.com/liggiorgio/ar-collaborative/blob/master/Wiki/wiki_13.png)

The orientation of **ARCSessionAnchor** in space is determined as follows. First, the **Setup Manager** considers all marker positions, and computes the centre of mass:

![Anchor creation first step](https://github.com/liggiorgio/ar-collaborative/blob/master/Wiki/wiki_14.png)

Then, the **ARCSessionAnchor** looks towards the centre of mass (Y-coordinate are levelled out):

![Anchor creation first step](https://github.com/liggiorgio/ar-collaborative/blob/master/Wiki/wiki_15.png)

Finally, an `ARAnchor` component is attached to **ARCSessionAnchor**. This way, the **AR Anchor Manager** subsystem will update this GameObject, changing its position and rotation in Unity world space to fit the starting pose. 

## Session Origin

Once the Anchor is in place, the **ARC Setup Manager** creates a new GameObject: **ARCSessionOrigin**. This GameObject contains all 3D objects of the shared session: ARC Users, ARC Entities, simple networked objects... It *is* the Session Reference Frame for 3D content. Its parent is set to be **ARCSessionAnchor**: every time the `ARAnchor` updates, the **ARCSessionOrigin** moves as well; at the same time, the 3D content can be moved and rotated in the **ARCSessionOrigin** local space and the **Origin** itself can be moved and rotated in the **ARCSessionAnchor** local space.

The `ARCSession.Spawn()` function makes sure every object instantiated is parented to **ARCSessionOrigin** and moves to the desired position and rotation in the **Origin** local space. Physics raycasts are performed in world coordinates, but **ARCSession** deals with converting all vector data appropriately.

---

<div align="center">

| [⟨ Prev](https://github.com/liggiorgio/ar-collaborative/wiki/Building-on-%22Hello-ARC%22) | [Next ⟩](https://github.com/liggiorgio/ar-collaborative/wiki/Components) |
|-|-|

</div>