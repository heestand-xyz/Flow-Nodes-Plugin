# Stereo Graphic nodes

Each linked JSON file contains a parent group. Select the entry in `nodes` with the exact listed `typePath` for ports and properties. Prefer visible replacements for new flows.

- **Convert / Components** — Free. [JSON](../nodes/stereoGraphic/convert.json) · `node:stereoGraphic:convert:components`. Read or replace either eye of a stereo graphic through its binding.
- **Engine / 3D Render** — Free. [JSON](../nodes/stereoGraphic/engine.json) · `node:stereoGraphic:engine:kagamiRender`. Render a scene from a stereo camera pair. Connect a Stereo Rig among the entities. Resolution applies to each eye. Choose one sample for depth output. Normalize Depth uses the same range for both eyes. Gaussian splats appear in color output only.
- **Modifier / List Relay** — Free. [JSON](../nodes/stereoGraphic/modifier.json) · `node:stereoGraphic:modifier:listRelay`. Pass an ordered list of stereo graphics through the graph and forward list edits to its source.
- **Modifier / Relay** — Free. [JSON](../nodes/stereoGraphic/modifier.json) · `node:stereoGraphic:modifier:relay`. Pass a stereo graphic through the graph and forward binding edits to its source.
- **Resource / Construct** — Free. [JSON](../nodes/stereoGraphic/resource.json) · `node:stereoGraphic:resource:construct`. Join left and right graphics of matching resolution and bit depth. Write through the stereo binding to update both eye sources.
- **Resource / List State** — Free. [JSON](../nodes/stereoGraphic/resource.json) · `node:stereoGraphic:resource:listState`. Store an ordered list of stereo graphics. Import pairs or edit them through the list binding.
- **Resource / Metadata** — Free. [JSON](../nodes/stereoGraphic/resource.json) · `node:stereoGraphic:resource:metadata`. Read the resolution of one eye, bit depth, camera baseline, horizontal field of view and disparity adjustment. For a pair without spatial metadata, the outputs use a 64 mm baseline, a 60° horizontal field of view and zero disparity adjustment.
- **Resource / State** — Free. [JSON](../nodes/stereoGraphic/resource.json) · `node:stereoGraphic:resource:state`. Store a stereo graphic.
