# AI Designer — v2.3.0

Open **Window > AI Designer**. Describe one small change or pick an example.
Read the model and project above the prompt. Opening the local panel can check metadata
on loopback; it does not download a model or start inference. Expand **Project access and
attachment** to inspect and grant the scope. **Send** asks for a plan, not permission to
edit. Choose a step, inspect its proposed operands and approve or deny the exact change.
Check **Last operation** and the native receipt, then Play, Undo or save deliberately.
**Stop** ends pending work, not committed edits. Advanced contains model configuration,
tool selection, diagnostics, bounded autonomous tasks and the separate paid Preview.
The same grants and review checks apply across layout switches.

## Background

The v2.0.1 release
adds a local, zero-cost provider to the same reviewed native workflow. Local and the existing
OpenAI Preview have separate scope and accounting. There were no OpenAI requests for v2.0.1;
the historical OpenAI experiment allowance is closed.

## Local Designer (Ollama)

The Local panel connects to separately set up Ollama at a numeric IPv4 loopback
endpoint (default http://127.0.0.1:11434). Start Ollama with `OLLAMA_NO_CLOUD=1` and install a
local model outside the Editor first; the Editor neither installs the runtime nor downloads
weights. Connect / Refresh checks version, cloud status, local digest and capabilities without
inference. Grant attachment and bounded Start are separate. Local needs no key or allowance.
The demonstrated setup is Ollama 0.40.18 with Qwen3.5 4B Q4_K_M. In v2.0.1 the actual model
authored reviewed changes for Ultimate Platformer and Cinder Relay. This does not qualify
other models, every tool or automated development of Little Tug, Long Night.

Local authorization defaults to **Ask before each session**. For a trusted project, choose
**Remember (interactive review)** or **Remember (bounded autonomous tasks)** and explicitly
grant and remember the displayed permissions. Opening Designer again rechecks the same
project/UUID, loopback configuration, installed model digest and native output grant before
attaching. No task or inference starts on restore. Use **Revoke remembered Local authorization**
to detach and remove it; revoke and regrant to change scope. Setup drafts alone authorize nothing.
The per-user profile is trusted settings storage, not protection from other programs run by
the same Windows user. No key, project permission or token is copied to game content or OpenAI.

Autonomous Start takes an objective and 1–16 explicit tool keys. The allowlist bounds operations,
not the model's interpretation of artistic intent; use small tasks in disposable project copies.
Each response plans one step or proposes one native operation. Committed effects still use
native guards/history and emit receipts. Stop cancels pending work/owned test input without
undoing committed edits. Repeated attempts without progress stop the task. Ordinary review
remains available; image disclosure and dirty-document decisions require their separate controls.

## Direct a visual change with Local

Use interactive review on a working copy. Stop Play, choose the object, verify the
attached project, model and change grant, then **Send** one intent. For example:
“Give just this Camera a warm evening look. Keep the HUD, framing and gameplay intact.”
Read the goal, expected result and tool keys before **Execute one proposal**. Compare
the target and before/after fields. **Deny** any unrelated change; **Approve these
exact operations once** covers the displayed operation, not future steps. Check the
native receipt, compare the same Game view and revise in the ordinary Inspector.
See the [workshop](GRAPHICS_WORKSHOP.md) for a worked example.

The Local planner receives compact authored facts, not a view of the screen. It can
suggest up to four steps, including no change. With inspection access alone it cannot
apply a change. Each visual execution is one bounded proposal (at most 1,024 output
tokens even when the larger Lua option is set). The tool keys below are **Local
projections** of native commands, not stdio command names, new autonomous grants
or live OpenAI capabilities.

| Request | Scope to expect in review |
|---|---|
| A warmer view without moving the Camera | `graphics.grade`: one Camera profile, look, tone and ordinary look controls. Check `profileEnabled`. Advanced tonal colors, pivot points and effect mutes are Inspector refinements. |
| A harbor storm approaching | `graphics.weather`: Camera atmosphere, clock, transition and two feathered world boxes. Enable the profile and atmosphere. A zero duration holds starting values. It does not introduce weather damage. |
| More readable silhouettes | `graphics.light` or `graphics.sky`: values on one light or sky. No change of light type, orientation or sky image in these projections. |
| A boat reacting to pier lamps | `graphics.plane`: one selected Plane 2D's surface controls. Inspect the mask and effective lights. This is not a collision, controls or atlas edit. |

Select the desired component owner explicitly. With no matching selection the
planner can bind a unique active primary Camera, enabled directional light or
enabled sky. It does not choose between multiple eligible candidates or infer a
Plane from its name. Selection never supplies permission. If the target or project
state changes, inspect again and request a new plan. Weather and look summaries
are authored starting conditions, not a trace of a moving camera. Last Editor
submission facts, when available, include requested/effective quality, draw and
particle counts, per-view summaries and CPU submission time. They can refer to a
different view; they are not GPU timing or evidence that a browser meets budget.

### One renderer or a shared file?

For one object, select its Mesh Renderer owner and try **Examples > Paint selected
mesh**. Expect two separate reviews:

1. `material.create:selected` publishes a new project Material at an unused path.
   A clean saved override supplies the starting properties and maps. Without one,
   the basis is Material defaults, **not** extracted model textures. Check the
   path, color, shading model and roughness. A file receipt is not an assignment.
2. `resource.assign:selected_material` binds that copy to the same renderer.
   Check both paths, the named object and the new file's digest. Undo restores
   the binding, not the file. Save the Scene to keep the binding. A denied or
   interrupted assignment can leave the new Material unassigned.

For an intentional shared edit, use **Advanced > Inspect selected Material (no
inference)** on a renderer with a saved override, or request `material.inspect`.
The latest native inspection must match the same state. Ask for a shared edit
explicitly. `material.patch` binds the inspected path and digest. Check live Scene
users and indexed files separately, including references outside this Scene. A
truncated set cannot be approved in this review. Resolve dirty drafts or changed
sources first. This publishes a file for **all** its consumers, not a Scene Undo.
Keep the previous asset in your backup. See [Material format](MATERIAL_FORMAT.md).

### See the difference without sharing pixels

In a stopped, unsplit Game view open **Game image meter**. Measure and pin A, make
one change and measure B at the same camera pose, projection, viewport size and
quality. The meter reads the final image including HUD. It keeps summary numbers
and a histogram, not a screenshot. A bright channel at 255 may be a deliberate
signal; inspect details before reducing emission. P90–P10 is global display-luma
spread, not text contrast. One CPU sample is not a performance benchmark.

Ordinary **Send** omits these readings. **Send plan + meter numbers** explicitly
includes the displayed summary in the attached Local planning request and its visual
steps. Deselect PNGs first. The model cannot initiate readback, see the meter's
pixels or judge the image from numbers. This is separate from opt-in sharing of
an exact test artifact. See the [meter controls](user-guide/USER_MANUAL.md#compare-a-change-without-sending-a-picture).

## Optional paid Preview

The optional Windows Editor panel uses OpenAI Responses with your own API key. Ordinary editing,
Play and Windows/Web Build Game need no AI connection. The installed
[User Manual](user-guide/USER_MANUAL.md#ai-designer-preview) contains setup, privacy and usage steps.

## Live OpenAI scope

Available: session/Scene/object inspection; native capability discovery; Project and Shared asset
search and provenance inspection; reviewed Add to Project; script source inspection with consent;
reviewed imported-Model assignment; tool-free planning and explanations. Each execution response
proposes at most one operation. Review exact operands before approving; the native receipt, not
model prose, establishes the result. Manual edits can invalidate a pending approval.

Not yet qualified: broad **or single-property** Transform patches, component edits, creation/removal,
non-Model resource assignment/clears, script writes, Undo/Redo/save/reopen, automated Play/testing,
capture and publication through the live provider. Unsupported tool selection fails locally with:
“This operation is not available through the OpenAI Designer Preview in v2.0.0.” No API request is
sent for that selection. Provider-returned unadvertised tools cannot reach native dispatch.

## Broader structured authoring

The maintained skill and
[protocol](AUTHORING_PROTOCOL_V1.md) retain the full typed adapter: 62 descriptors/80 Editor commands,
protocol 1 revision 17, plus the ten-command restricted Player subset. Native validation, confinement,
history and publishing remain authoritative. No arbitrary Scene/prefab JSON, shell or unrestricted
filesystem editing is provided. External stdio and the local Designer cannot own one session at once.
The deterministic offline provider is a developer validation transport, not a second user AI service.

## Key, context and cost

Enter the key only in the masked field, then **Use session key**. Pending field text is not yet an
active credential. **Remember in Windows vault** opts into recall for the current Windows user;
**Remove remembered key** deletes that credential. Never put keys in projects, chats or reports.
The vault is not protection from other programs running as the same user.

Grant context explicitly for the project/model. Script source and selected images have separate
grants. Project text cannot grant access. Non-secret setup choices may persist; normal startup does
not attach context or start a request automatically. Revocation detaches without discarding edits.

API usage is billed to your API account separately from ChatGPT subscriptions. Eligible linked
subscription credits, if any, are managed on the API account; they are not a Moe Magic allowance.
See [OpenAI's API credit guidance](https://developers.openai.com/api/docs/guides/chatgpt-api-credits).
Authorize a finite ceiling, then explicitly Start. Exact input counting precedes conservative
reservation for counted tokens plus margin and maximum output. Reported usage/exposure is not a
confirmed invoice. Unknown usage retains its reservation; recovery never refunds or refills it.
Closing an allowance expires its unused authorization permanently while retaining receipts.

Requests go only to the fixed OpenAI endpoint. `store=false` is not a zero-retention guarantee;
consult [OpenAI API data controls](https://developers.openai.com/api/docs/guides/your-data).
No key, chat or provider-only dependency is included in a game package. **Stop** cancels pending
requests/owned work, neutralizes simulated input and preserves committed changes; it does not undo
completed work. No automatic retry or model fallback.

## Release notes and limits

v2.0.0 adds the provider-neutral Designer architecture and reduced live Preview surface, shared
local/stdio authority, secure credentials, consent, reviews, cost receipts and offline isolation.
The complete real-host deterministic authoring/save/reopen/Play/capture/Web workflow passed;
live inspection, planning, Shared intake and one Model assignment passed. **Full live multi-step
authoring did not complete.** Luna and Sol returned an anomalous empty incomplete response for a
patch request; the sanitized support draft is retained but not submitted. No further paid probes
are part of v2.0.1. Its Local provider has actual game-development evidence for Ultimate Platformer
and Cinder Relay, with scoped remembered authorization and bounded autonomous tasks. Independent
host-egress isolation remains deferred; full standalone Local E01 is not claimed complete.

Simulation is not proof of browser gestures/focus, pointer lock/fullscreen permission, physical
controllers or audible playback.
