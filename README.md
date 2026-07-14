<div align="center">

<img src="assets/banner.png" alt="Property Recorder" width="820"/>

# Property Recorder

**Record live Actor property changes as Sequencer keyframes — with automatic, type-aware cleanup.**

[![Download](https://img.shields.io/badge/Download-v1.6.1-00d4aa?style=for-the-badge)](https://github.com/REMvisual/ue-PropertyRecorder/releases/latest)
[![Unreal Engine](https://img.shields.io/badge/Unreal%20Engine-5.6%20%C2%B7%205.7%20%C2%B7%205.8-313131?style=for-the-badge)](https://github.com/REMvisual/ue-PropertyRecorder/releases/latest)
[![License](https://img.shields.io/badge/License-Free-313131?style=for-the-badge)](https://github.com/REMvisual/ue-PropertyRecorder/releases/latest)

![Views](https://komarev.com/ghpvc/?username=REMvisual-ue-PropertyRecorder&style=flat-square&color=00d4aa&label=views)

</div>

---

Property Recorder is a free Unreal Engine editor plugin by [REMrepo](https://github.com/REMvisual). It captures real-time changes to any Actor property — from OSC, Blueprints, gameplay, physics, or manual edits — and writes them directly into Sequencer as keyframes. An intelligent cleanup pass then reduces raw per-tick data into clean, editable curves.

This repository hosts the **release downloads**. Full C++ source (two modules, ~3,500 lines, 48 automation tests) is included inside every zip.

## How it works

<img src="assets/pipeline.png" alt="Snapshot - Record - Cleanup pipeline" width="820"/>

1. **Select** an Actor in the viewport
2. **Pick** which properties to record (or let the plugin auto-select animatable ones)
3. **Hit Record** — the plugin snapshots every property change each tick
4. **Stop** — keyframes are written to a LevelSequence and cleaned up automatically

## Smart cleanup

<img src="assets/cleanup.png" alt="Raw capture vs cleaned keyframes" width="820"/>

Three reduction strategies, matched to property type: discrete (transition-only for bools/ints/enums), continuous (curve optimization for floats/colors), and transform (per-axis reduction with spatial thresholds). Re-runnable at any tolerance — a raw backup is always kept.

## Install

1. Download the zip for your engine version from [Releases](https://github.com/REMvisual/ue-PropertyRecorder/releases/latest)
2. Extract into your project's `Plugins/` folder (so you have `Plugins/PropertyRecorder/PropertyRecorder.uplugin`)
3. Launch the editor and enable **Property Recorder** under Edit > Plugins
4. Open the panel via **Window > Property Recorder**

| Engine | Package |
|---|---|
| UE 5.8 | `PropertyRecorder_v1.6.1_UE5.8.zip` |
| UE 5.7 | `PropertyRecorder_v1.6.1_UE5.7.zip` |
| UE 5.6 | `PropertyRecorder_v1.6.1_UE5.6.zip` |

Pre-compiled Windows editor binaries included. Source compiles on any of the supported versions without changes.

## Records

Float, Double, Integer, Boolean, Byte/Enum, Vector, Rotator, Transform, LinearColor, FColor.

## Support

Bug reports and feature requests: [GitHub Issues](https://github.com/REMvisual/ue-PropertyRecorder/issues)
