# HIWI 3D Modeling

This is the student assistant (HIWI) workspace for creating and previewing 3D assets for **Adaptive Lernumgebung mittels AR-Framework (ALF)** at Technische Hochschule Ulm. ALF uses these assets in virtual and mixed reality teaching scenarios.

## Get started

1. Install Git, Git LFS, and Unity Hub. Use the 3D modeling tool of your choice. We recommend [Blender](https://www.blender.org/).
2. Run `git lfs install`, then clone this repository using the URL under **Code** on GitHub. This repository stores `.blend` and `.fbx` files with Git LFS. If those files appear as short text pointers, run `git lfs pull` from the repository root.
3. In Unity Hub, add the **HIWI 3D Modeling** folder inside your clone. Open it with the editor version in [ProjectVersion.txt](HIWI%203D%20Modeling/ProjectSettings/ProjectVersion.txt), currently **Unity 6000.3.8f1**. The project uses the Universal Render Pipeline (URP).

## How assignments work

1. The ALF team commits a Markdown requirements file to this repository for each assignment. Read it before starting. Ask the ALF team if the intended use, dimensions, deliverables, or target headset constraints need clarification.
2. Coordinate with the other HIWI to decide who owns each asset and its shared dependencies. Agree on branches and file ownership before editing the same model, material, or scene.
3. Create and preview the requested assets in this workspace. Commit and push the finished delivery here. Open a pull request against `main` so the ALF team can see the files and review the result.
4. When the delivery is ready, notify the ALF team by email or another agreed channel. You can also stop by **room T 102 at Campus Albert Einstein Allee 55**. Share the pull request or branch and commit so we can find the exact delivery.
5. An ALF team member transfers the approved assets and their `.meta` files into the internal ALF project and verifies them in the intended scene and on the relevant headsets.

## Git basics

A **commit** saves a set of changes locally. A **branch** gives an assignment its own line of work. A **push** sends commits to GitHub. A **pull request** lets the team review the branch before merging it.

From the repository root, update `main` before starting a new assignment, then create a branch. Replace `lab-clamp` with your assignment name.

```sh
git switch main
git pull --ff-only
git switch -c asset/lab-clamp
```

Use `git status` to review your changes. Use `git add` with the specific files or folders you intend to deliver, including Unity's `.meta` files. Use `git diff --staged --stat` to check what will go into the commit. Then commit and push the branch.

```sh
git commit -m "Add lab clamp model and materials"
git push -u origin asset/lab-clamp
```

You can also use a Git client such as GitHub Desktop. If Git reports a conflict in a shared Unity or Blender file, coordinate with the other author before choosing which version to keep. [Git and GitHub learning resources](https://docs.github.com/en/get-started/start-your-journey/git-and-github-learning-resources)

## Prepare and preview an asset in Unity

Use the same descriptive folder name for each part of the delivery, for example `LabClamp`. Paths starting with `Assets/` are relative to the Unity project folder.

| Location | Contents |
| --- | --- |
| `SourceArt/LabClamp/` at the repository root | Editable source files when requested, plus anything needed to reopen them. Use relative paths or pack resources when your tool supports it. |
| `Assets/Import/LabClamp/` | Exported FBX and a prefab if the assignment calls for one. |
| **`Assets/Materials/LabClamp/`** | Saved Unity `.mat` files and the textures they reference. |

1. Copy the FBX into the asset's import folder. In Unity, find it in the **Project** window. Select it to see its import settings in the **Inspector**. [Unity Editor interface](https://docs.unity.com/en-us/engine/6000.3/manual/unity-editor)
2. Open `Assets/Scenes/SampleScene.unity` and drag the model from the Project window into the **Scene** view. Select it in the **Hierarchy** to inspect its transform. Check dimensions at one Unity unit per metre, orientation, pivot, and appearance from the distances in the assignment. Use a separate preview scene if you need to save your setup.
3. Create or extract standalone materials in **`Assets/Materials/<AssetName>/`**. Start with **Universal Render Pipeline/Lit** unless the assignment specifies another shader. Assign the saved materials in the FBX importer's **Materials** tab or on the prefab's renderers. [Unity model importer Materials tab](https://docs.unity.com/en-us/engine/6000.3/manual/assets-and-media/asset-types/models/importing/fbximporter-materials)
4. If a prefab is requested, drag the configured object from the Hierarchy into the asset's import folder. Check that a new instance uses the delivered model, materials, and textures. Move or rename existing assets in the Project window so Unity keeps their references. Commit their `.meta` files, including metadata for new folders. [Unity asset metadata](https://docs.unity.com/en-us/engine/6000.3/manual/assets-and-media/import-assets/asset-metadata)

## Design for VR headsets

ALF runs on multiple headsets, including the standalone Meta Quest 3. Follow the assignment's mesh and texture budgets. If none are given, ask the ALF team before investing in a detailed model. The cost of an asset depends on how close learners get and how many copies appear together.

- **Geometry** — Keep enough triangles for the silhouette and features learners need to see. Remove geometry that will always be hidden. Discuss simpler versions for distant views if the asset is large or appears many times.
- **Materials** — Reuse materials where practical and keep material slots to a minimum. Prefer opaque materials and simple shaders. Ask before using custom shaders or large transparent surfaces.
- **Textures** — Use the smallest resolution that keeps labels and details readable at the expected viewing distance. Check the texture's **Max Size** and compression in Unity's Inspector, and flag details that need higher resolution.
- **Checks** — Preview several copies if the lesson will show several at once. Include the triangle count per model, the number of material slots, and the largest texture dimensions in the delivery. Use the Editor preview to catch visual issues and leave headset rendering and performance acceptance to testing in the integrated ALF scene. [Meta Quest performance guidance for Unity](https://developers.meta.com/vr/documentation/unity/po-book-performance/)

## Delivery checklist

- Link the requirements file and list the delivered files, intended dimensions, and any deviations or limitations.
- Include a Unity preview screenshot and the performance figures above.
- Record the origin and license of third-party assets and textures. If AI tools contributed to the deliverable, note the tool and what it produced. Check with the ALF team before sharing unpublished project files with an external tool.
- Confirm that the delivery is pushed and that all materials, textures, and `.meta` files needed for transfer are included. Then notify the ALF team.
