# Siri AI

Source route: `/docs/ai/siri`. Media is not bundled; public route availability must be verified.

Ask Siri to build and edit your flows in plain language. Siri can create a flow, add nodes, wire them together, and change their settings in a single request, such as “Create a new flow with a circle, then blur it.”

> **Note**
> Siri AI support requires OS 27.3 or later, on a device and in a region that support Apple Intelligence and Siri AI.

## Asking Siri

While Flow Nodes is in front, ask Siri directly. When the app is in the background, include “Flow Nodes” in your request.

Try asking:

- “Create a new flow with a circle, then blur it.”
- “Connect the circle to the blur.”
- “Make the blur radius larger.”
- “Add a live camera and invert the colors.”
- “Rename the blur to Soft Glow.”
- “Open my flow named Poster in Flow Nodes.”

## Flows

Siri edits nodes in an open flow. It uses the flow you have open, opens the flow you name, or asks whether to open an existing flow or create a new one.

- **Create** a flow and open it. Without a name, it gets the next default name, such as “Flow 3”.
- **Open**, **rename**, **duplicate**, **import**, **export**, and **remove** flows.
- Siri asks before closing a flow that is already open, and before removing a flow.

## Nodes

- **Find** node types by name or by what you want to do. The node search runs on your device.
- **Add** nodes. When a new node acts on an existing one, such as blurring a circle, Siri connects them as it adds the node.
- **Connect** nodes. Flow Nodes picks compatible outlets and inlets and adds a conversion node when the types differ, for example from a vector shape to a graphic.
- **Change properties** such as a radius, a color, or an on/off setting.
- **Rename** and **remove** nodes. Siri asks before removing a node.

Siri's node edits appear in the app's undo history, so you can undo them as usual. Siri doesn't show node previews; check the result on the Canvas.

## More ways to use AI

The same flow and node actions are available in the Shortcuts app, along with actions that run a flow with inputs and return its outputs. See [Shortcuts](info-shortcuts.md). For a conversation inside the app, use [In App Chat](ai-chat.md).
