# SCP SL Layer Collision Matrix

## Collision matrix

| Layer | **Fence** | **Skybox** | **Door** | **OnlyWorldCollision** | **ScpOnly** | **VisionBlocker** | **Phantom** | **Grenade** | **CCTV** | **Ragdoll** | **InvisibleCollider** | **Glass** | **Hitbox** | **RenderAfterFog** | **Viewmodel** | **InteractableNoPlayerCollision** | **Player** | **UI** | **Water** | **Ignore Raycast** | **TransparentFX** | **Default** |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **Default** | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | - | ✔️ | ✔️ | ✔️ | ✔️ | - | ✔️ | - | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |
| **TransparentFX** | ✔️ | - | ✔️ | - | ✔️ | - | ✔️ | ✔️ | ✔️ | - | ✔️ | ✔️ | - | ✔️ | ✔️ | - | - | ✔️ | ✔️ | ✔️ | ✔️ |  |
| **Ignore Raycast** | ✔️ | - | ✔️ | - | ✔️ | - | - | - | - | - | ✔️ | ✔️ | - | ✔️ | ✔️ | - | - | ✔️ | ✔️ | - |  |  |
| **Water** | ✔️ | - | ✔️ | - | ✔️ | - | ✔️ | ✔️ | ✔️ | - | ✔️ | ✔️ | - | ✔️ | ✔️ | - | ✔️ | ✔️ | ✔️ |  |  |  |
| **UI** | ✔️ | - | ✔️ | - | ✔️ | - | - | - | ✔️ | - | ✔️ | ✔️ | - | ✔️ | ✔️ | - | ✔️ | ✔️ |  |  |  |  |
| **Player** | ✔️ | - | ✔️ | - | ✔️ | - | - | - | - | - | ✔️ | ✔️ | - | ✔️ | - | - | - |  |  |  |  |  |
| **InteractableNoPlayerCollision** | ✔️ | - | ✔️ | - | - | - | - | - | ✔️ | - | - | ✔️ | - | - | - | ✔️ |  |  |  |  |  |  |
| **Viewmodel** | ✔️ | - | ✔️ | - | ✔️ | - | - | - | ✔️ | - | ✔️ | ✔️ | - | ✔️ | ✔️ |  |  |  |  |  |  |  |
| **RenderAfterFog** | ✔️ | - | ✔️ | - | ✔️ | - | - | - | ✔️ | - | ✔️ | ✔️ | - | ✔️ |  |  |  |  |  |  |  |  |
| **Hitbox** | ✔️ | - | - | - | ✔️ | - | - | - | ✔️ | - | ✔️ | ✔️ | - |  |  |  |  |  |  |  |  |  |
| **Glass** | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | - | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |  |  |  |  |  |  |  |  |  |  |
| **InvisibleCollider** | ✔️ | - | ✔️ | - | - | - | - | - | ✔️ | - | - |  |  |  |  |  |  |  |  |  |  |  |
| **Ragdoll** | ✔️ | - | - | - | - | - | - | - | - | ✔️ |  |  |  |  |  |  |  |  |  |  |  |  |
| **CCTV** | ✔️ | - | ✔️ | - | - | - | ✔️ | ✔️ | ✔️ |  |  |  |  |  |  |  |  |  |  |  |  |  |
| **Grenade** | ✔️ | - | ✔️ | - | - | - | - | ✔️ |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| **Phantom** | ✔️ | - | ✔️ | - | - | - | - |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| **VisionBlocker** | ✔️ | - | ✔️ | - | - | - |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| **ScpOnly** | ✔️ | - | - | - | - |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| **OnlyWorldCollision** | ✔️ | - | ✔️ | - |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| **Door** | ✔️ | ✔️ | ✔️ |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| **Skybox** | ✔️ | - |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| **Fence** | ✔️ |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |

## Layer order
0 - `Default`<br>
1 - `TransparentFX`<br>
2 - `Ignore Raycast`<br>
4 - `Water`<br>
5 - `UI`<br>
8 - `Player`<br>
9 - `InteractableNoPlayerCollision`<br>
10 - `Viewmodel`<br>
12 - `RenderAfterFog`<br>
13 - `Hitbox`<br>
14 - `Glass`<br>
15 - `Hitbox`<br>
16 - `InvisibleCollider`<br>
17 - `Ragdoll`<br>
18 - `CCTV`<br>
20 - `Grenade`<br>
21 - `Phantom`<br>
23 - `VisionBlocker`<br>
24 - `ScpOnly`<br>
25 - `OnlyWorldCollision`<br>
27 - `Door`<br>
28 - `Skybox`<br>
29 - `Fence`<br>