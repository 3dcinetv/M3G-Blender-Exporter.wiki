# M3G Exporter — Supported Bone Hierarchy (Humanoid)

The exporter is **name-agnostic for transforms** (bone matrices are exported as-is),
but the following contract is the **validated, guaranteed-to-work** configuration
for skinned humanoid characters as of v28.

## Hard requirements

| Rule | Requirement | Why |
|---|---|---|
| Root bone | Exactly **one** parentless deform bone, recommended name `root` or `pelvis` | Defines the skeleton origin inside the M3G `SkinnedMesh` |
| Vertex groups | Every weighted vertex group name must **exactly match** a bone name | Skinning is resolved by name lookup |
| Influences | Max **3 bones per vertex** (auto-limited by the exporter if enabled) | JSR-184 runtime performance on target hardware |
| Min weight | Weights ≤ 0.01 are discarded | Avoids near-zero influence noise |
| Animation | Keyframes on the deform bones themselves (Action or NLA strips) | The exporter reads action channels per bone |
| Rest pose | Apply all object transforms on the Armature and Mesh before export (Ctrl+A) | Skeleton/mesh relative matrix must be clean |
| Scale | Bone scale animation not supported — translation + rotation only | M3G component transforms use translation + axis-angle orientation |

## Validated humanoid hierarchy (Blender metarig naming)

root / pelvis
└── spine
    └── spine.001
        └── spine.002
            └── spine.003
                ├── neck → head
                ├── shoulder.L
                │   └── upper_arm.L → forearm.L → hand.L
                └── shoulder.R
                    └── upper_arm.R → forearm.R → hand.R
├── thigh.L → shin.L → foot.L → toe.L (optional)
└── thigh.R → shin.R → foot.R → toe.R (optional)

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