# 3D modeling assignments for ALF

[Deutsch](3D-MODELING-DE.md) · [Workspace and delivery guide](README.md)

## Work from the Unity scenes

Open Use-Cases in Unity. Search the Project window for the scene and prefab names below, then find the named objects in the Hierarchy and try the lesson in Play Mode. Use the existing placement, size, movement, grip points and controls to derive the model requirements. If an artistic detail is open, choose a simple design that fits the scene and record the choice. Save questions for cases where you cannot infer a requirement that affects the lesson or the fit.

Create our own meshes, textures and markings for the lesson assets in this assignment. In-house work made with AI assistance is fine. Use the existing assets as references for placement, function and dimensions. Build the replacements from scratch and keep downloaded meshes, manufacturer CAD, textures and artwork out of the deliverables and the public HIWI repository. An import or a working prefab does not establish who made its contents.

## Priority 1 · Replace imported models in use

Start in parallel with the **fischertechnik-style vacuum gripper** and the **UPS robot arm**. Then tackle the OOP crane and the electronics assets.

| Model | Where to look and what to preserve |
| --- | --- |
| **Modular vacuum-gripper assembly** | Start in the Kinematic Building Blocks scene or the VakuumGreifer prefab. AR pre-training shows how the assembly is reused. Find `VakuumGreifer` and use the controls to see which parts travel, rotate or grip. Rebuild the functional assembly with original, simplified construction parts. Keep the fixed frame and independently moving groups separate. Match the existing axes, travel clearances, gripper contact point and interfaces used by pre-training. Start with one assembly and reuse its repeated parts. |
| **Dobot robot arm** | UPS, Dobot_Adjusted prefab. Find `Dobot Assembly`. Try Explode, grab the disassembled parts and use Return Parts. Build an unbranded arm with individually identifiable parts that correspond to the existing moving and grabbable pieces. Preserve their assembled positions, pivots and safe grip areas. |
| **Funduino board and teaching cube** | AR Circuit uses `Funduino_CUBE_v2.fbx` and a pinout image. OOP uses the Funduino_CUBE_v1 prefab and Funduino prefab. Use the scenes to identify the relevant connector positions, orientation and AR alignment. Check the v1 and v2 layouts before reusing geometry. Create an original pinout graphic for the AR lesson based on the verified pin mapping. |
| **Modular crane** | Find `kran_test.fbx` in OOP. Build an original replacement that preserves the motion and attachment points the lesson uses. Reuse construction parts from the vacuum-gripper assembly where they fit. Keep the fixed and moving groups separate so the crane can be reused in future lessons. |

## Other imports to verify

- **Exploded LED.** Search for `LED explode` or `LED Explosion` in Unity. If the demo is kept, build a separable LED whose internal parts support it. For an ordinary LED, start from the in-house MR Workbench electronics models.
Unity package samples and template assets are outside this modeling assignment. The ALF team will handle which files are included in a future source release and which are installed through Unity.

## Priority 2 · Improve placeholder models

| Scenario | Models |
| --- | --- |
| Audio Wave Lab | One reusable loudspeaker for both sources with a visible driver and a front-center source anchor. A generic siren vehicle with a separate roof beacon, oriented along the existing travel direction. |
| Radar Wave Lab | A fixed stand with a separate rotating antenna head for the virtual lesson, plus a recognizable quadcopter target with a separate visual reflector. Match the existing scan pivot, forward anchor and clearance for the lesson's direction arrow. |
| Radar Lab Console prefab and Electric Field Lab | Optional visual updates for the radar console housing and the Electric Field Probe prefab. Preserve the console's display and control space and the probe's grip, sampling tip and label position. |
