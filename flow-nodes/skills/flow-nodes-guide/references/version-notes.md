# Version and source notes

Plugin **0.3.0** bundles documentation for **Flow Nodes 27.7.0**. Check the [snapshot metadata](snapshot.json) for the export date, record counts, and checksums. App Store availability can vary by region and release date.

The bundle contains the full text of 39 articles. Screenshots, videos, and example `.flow` archives are omitted. Avoid inferring visual details from captions. Use the exact node records for wiring.

The [node catalog](node-catalog.json) covers **712 records** across 101 parent files, including 671 visible nodes and 41 deprecated predecessors. It includes static ports, properties and defaults, platform declarations, Pro status, introduction versions, and replacement relationships. Dynamic ports and the full conversion matrix depend on the running app. Internal `bindingItem` properties are excluded.

The source export uses schema 3. It includes Variable Arrays such as Points and Dash on [Polyline](nodes/graphic/shape.json) (`node:graphic:shape:polyline`) and Exposure Offsets on [Bracketing Photo Camera](nodes/graphic/resource.json) (`node:graphic:resource:bracketingPhotoCamera`). See [Wiring rules](wiring.md) for how to identify the matching Multi inlet.

The plugin catalog and snapshot use schema 2. Each `nodes/<family>/<parent>.json` file uses wrapper schema 1 with `familyName`, `parentName`, and a `nodes` array sorted by `typePath`. Follow the catalog's `reference` to the parent file and select the exact `typePath`, including when resolving a replacement.

## Differences that matter

- The FAQ and older Video Guide sometimes name `node:video:resource:sample`. It is replaced by `sample2`. The new Sample has **Seek Mode**, **Seek Time**, **Seek Frame Index**, and **Seek Fraction**. The fractional recipe is simpler for new flows. Player's explicit Seek action is not part of Sample.
- Older 3D Clones examples use `geometry:resource:clones`; current workflows use `spatial:entity:cloneTransform` and may have different input types. Inspect the replacement record.
- The current [Box](nodes/geometry/shape.json) keeps the identity `node:geometry:shape:cube2`. Set equal dimensions to make a cube. The older `node:geometry:shape:cube` is deprecated.
- Older Graphic Color, Gradient and Noise, Edit, gesture, and other variants have replacements. Resolve the entire chain and use the final node's actual ports.
- Operation's prose calls it a math operation on two values. Its exact signature has a generic **Leading** inlet and a Float **Trailing** inlet. The property displayed as **Value** supplies Trailing. Prefer these definitions over a shorthand interpretation of the prose.
- AI availability depends on device, OS, enabled features, and downloaded models. The app articles mention on-device Apple Intelligence and additional OS-dependent models. Ask the actual version and verify current official information before promising model availability.
- App Pro entitlements and legacy bundle names are distinct from this plugin. The plugin has no purchases. Use `isPro` for the bundled node classification; do not quote historical bundle pricing as current.

## Public links

Use [Flow Nodes](https://flownodes.app) for the app website. Treat source routes as documentation identities until a live check confirms the specific page is available. When browsing is unavailable, cite the bundled article title or node identity instead.

## Capability boundary

The packaged skill can read its references and guide users. It cannot inspect the active canvas, determine a user's Pro entitlement, render a Graphic, mutate a graph, or execute Flow's compatibility engine. A user can separately enable the app's macOS MCP or use its built-in AI Chat. Do not imply that installing this plugin enables either one automatically.
