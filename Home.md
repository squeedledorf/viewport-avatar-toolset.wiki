Viewport Avatar Toolset is an open-source editor for Second Life avatar animations. You pose the Bento
skeleton on a timeline, preview the motion on the Linden avatar or a mesh body, and export a `.anim`
or `.bvh` file that Second Life accepts. VATs is free software under the GNU Lesser General Public
License 2.1.

> Related articles: [Installation](installation), [First steps](first-steps), [Interface](interface)

![The VATs app: the Bento skeleton posed in a wave, its curves in the graph editor and its keys on the timeline](images/vats/window.png)
*The app with the [First steps](first-steps) example open: a one-second wave, keyed on four frames.*

## App and viewer

VATs comes in two forms that share the same core code and the same project files:

| | App | Viewer |
|---|---|---|
| Name | Viewport Avatar Toolset | VATs Editor |
| Runs | on its own, on Linux and Windows | inside an SL viewer, from the **Avatar** menu |
| Avatar | the Linden avatar or a mesh body from your library | your own avatar, as you wear it, playing the clip live |
| Output | `.vat` projects, `.anim` and `.bvh` files; upload with any viewer | the same files; **File → Upload Animation...** uploads directly |

Features are kept the same in both wherever the viewer allows it. Where a feature differs, its page
says so in a note. See [VATs Editor (viewer)](vats-editor-viewer) for what differs in the viewer.

## Getting started

- [Installation](installation): download, unpack and run; file associations.
- [First steps](first-steps): make, preview and export a first animation, about 15 minutes, all by dragging.
- [Tutorials](https://github.com/squeedledorf/viewport-avatar-toolset/blob/main/docs/wiki/tutorials.md): lessons that teach animation and VATs together, from [Your first pose](https://github.com/squeedledorf/viewport-avatar-toolset/blob/main/docs/wiki/tutorial-your-first-pose.md) on.
- [Projects and files](projects-and-files): `.vat` projects, autosave, recovery and the data folders.

## Interface

- [Interface](interface): the menus, panels, viewport and timeline.
- [Control presets](control-presets): Industry, Blender, QAvimator or Second Life controls.
- [Preferences](preferences): every setting and where it is stored.

## Animating

- [Posing](posing): the tools, the gizmo and the body-part menus.
- [Keys and timeline](keys-and-timeline): setting, moving and deleting keys.
- [Graph editor](graph-editor): curves, tangents and timing.
- [IK](ik): inverse kinematics on arms, legs and spine.
- [Hold and bind](hold-and-bind): pinning a hand or foot to the world or to another bone.
- [Hand poser](hand-poser): finger poses.
- [Face animation](face-animation): face sliders, blinks, eye darts and looking at things; expression packs for HUDs.
- [Lip sync](lip-sync): jaw and lips from speech, from the audio or Rhubarb Lip Sync.
- [Pose library](pose-library): stored poses and clips in the Inventory.
- [Community content](community-content): shared CC0 poses, clips and animations from a cloned folder.
- [Mirror, flip and reverse](mirror-flip-and-reverse): mirroring, flipping and playing backwards.
- [Onion skin](onion-skin): ghosts of nearby frames.
- [Loop tools](loop-tools): seamless loops and hip travel.
- [Time editing](time-editing): inserting, removing and stretching time.
- [Audio track](audio-track): timing to a sound or music file.

## Motion

- [Motion capture](motion-capture): live capture from capture apps.
- [Face tracking](face-tracking): driving the face bones.
- [Dynamics](dynamics): secondary motion on tails, hair and other chains.
- [Idle layer](idle-layer): breathing and sway that loop cleanly.
- [Overlap](overlap): follow-through down a keyed chain.
- [Ragdoll](ragdoll): physics falls.
- [Balance](balance): the centre of mass, Auto-Balance and Jump Arc.

## Import and export

- [BVH](bvh): importing and exporting BVH motion.
- [Retargeting](retargeting): bringing motion from other skeletons.
- [Props](props): `.dae` and `.fbx` objects held or worn.
- [Mesh bodies](mesh-bodies): previewing on a rigged mesh body.
- [Rig any model](rig-any-model): a model rigged to bones of its own, mapped onto SL's skeleton.
- [Rig a model from scratch](rig-from-scratch): a model with no skeleton, rigged by markers you drag and weighted by bone heat; and the weight brush.
- [Couples and groups](couples-and-groups): animating two or more avatars together.

## Second Life

- [Export to Second Life](export-to-second-life): settings, limits and upload.
- [Preview as SL plays it](sl-preview): the exported file played back, and how far each bone moves from yours.
- [Animation priority](animation-priority): which animation wins in-world.
- [Priority planner](priority-planner): your clip against an AO, a dance or a pose, bone by bone.
- [Animation check](animation-check): problems that show only in-world, with fixes.

## Viewer

- [VATs Editor (viewer)](vats-editor-viewer): VATs inside an SL viewer.

## Reference

- [Keyboard shortcuts](keyboard-shortcuts): every key, per preset.
- [Command line](command-line): every start-up option.
- [Skeleton](skeleton): the Bento bones, attachment points and collision volumes.
- [Anim format](anim-format): the Second Life `.anim` file.
- [Project file format](project-file-format): what a `.vat` file holds.
- [Glossary](glossary): the terms this help uses.
- [FAQ](faq): short answers to common questions.

## Troubleshooting

- [Troubleshooting](troubleshooting): start-up errors, settings, logs and bug reports.
