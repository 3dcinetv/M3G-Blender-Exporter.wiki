# M3G Exporter — Supported Bone Hierarchy (Humanoid)

The exporter is **name-agnostic for transforms** (bone matrices are exported as-is),
but the following contract is the **validated, guaranteed-to-work** configuration
for skinned humanoid characters as of v28.

## Hard requirements

| Rule | Requirement | Why |
|---|---|---|
| Root bone | Exactly **one** parentless deform bone, recommended name `root` or `pelvis` | Defines the skeleton origin inside the M3G `SkinnedMesh` _We recommend using Blender's Metarig bone rig hierarchy to first familiarize yourself with the exporter, animation, nla tracks, and naming conventions._|
| Vertex groups | Every weighted vertex group name must **exactly match** a bone name | Skinning is resolved by name lookup |
| Influences | Max **3 bones per vertex** (auto-limited by the exporter if enabled) | JSR-184 runtime performance on target hardware |
| Min weight | Weights ≤ 0.01 are discarded | Avoids near-zero influence noise |
| Animation | Keyframes on the deform bones themselves (Action or NLA strips) | The exporter reads action channels per bone |
| Rest pose | Apply all object transforms on the Armature and Mesh before export (Ctrl+A) | Skeleton/mesh relative matrix must be clean |
| Scale | Bone scale animation not supported — translation + rotation only | M3G component transforms use translation + axis-angle orientation |
| Rigid attachments | Meshes parented directly to a bone (Object → Bone parenting) export as rigid children of that bone's Group — **no vertex groups, no skinning cost** | Props, weapons, helmets render without per-vertex deformation, critical for low-power devices |

## Validated humanoid hierarchy (Blender metarig naming)

```mermaid
graph TD
    ROOT["root / pelvis"]
    ROOT --> SP["spine"]
    SP --> SP1["spine.001"]
    SP1 --> SP2["spine.002"]
    SP2 --> SP3["spine.003"]
    SP3 --> NK["neck"]
    NK --> HD["head"]
    SP3 --> SHL["shoulder.L"]
    SHL --> UAL["upper_arm.L"]
    UAL --> FAL["forearm.L"]
    FAL --> HAL["hand.L"]
    SP3 --> SHR["shoulder.R"]
    SHR --> UAR["upper_arm.R"]
    UAR --> FAR2["forearm.R"]
    FAR2 --> HAR["hand.R"]
    ROOT --> THL["thigh.L"]
    THL --> SHIL["shin.L"]
    SHIL --> FTL["foot.L"]
    FTL --> TOL["toe.L *(optional)*"]
    ROOT --> THR["thigh.R"]
    THR --> SHIR["shin.R"]
    SHIR --> FTR["foot.R"]
    FTR --> TOR["toe.R *(optional)*"]
```

- `.L` / `.R` suffixes follow Blender conventions but are **not required** by the exporter.
- Finger chains, twist bones, and extra spine segments are supported — they are
  simply additional bones in the hierarchy, subject to the same rules above.
- Disconnected bones are supported (offsets come from matrices, not head/tail).

## Not yet supported / known limitations

| Case | Status |
|---|---|
| Rigify *generated* rigs (DEF-/ORG-/MCH- layers, constraint-driven) | ❌ Planned — requires pose-matrix sampling |
| Mixamo / Unreal-sourced rigs with non-Blender bone rolls | ⚠️ Rest pose exports correctly; animation requires pose-matrix sampling (planned) |
| Multiple armatures deforming one mesh | ❌ One armature per skinned mesh |
| Bone scale keyframes | ❌ Translation + rotation only |
| >3 influences per vertex | Auto-limited with normalization, console warning emitted |