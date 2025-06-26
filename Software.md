## Description

## Software API Reference 📡

This document outlines the software messaging API for controlling the Starklicht device.

All multi-byte values are encoded in **Big Endian** format.

### API Message Overview

| ID | Message Name | Description | Payload Structure (Bytes) | Example (Byte Array) |
|:---|:---|:---|:---|:---|
| `0` | **Set Color** 🎨 | Sets the lamp to a single solid color. | `[ID, Red, Green, Blue]`<br>• `Red`: 0-255<br>• `Green`: 0-255<br>• `Blue`: 0-255 | Set to Blue: <br>`[0, 0, 0, 255]` |
| `1` | **Send Animation** ✨ | Plays a gradient animation with multiple color points. | `[ID, Interp, Time, Dur(m), Dur(s), Dur(cs), N, ...Points]`<br>• `Interp`: `0`=Linear, `1`=Ease<br>• `Time`: `0`=Once, `1`=Repeat, `2`=Mirror<br>• `Dur(m/s/cs)`: Mins/Secs/Centisecs<br>• `N`: Number of Color Points<br>• `Points`: `N` blocks of Color Point data (5 bytes each, see below) | *Payload Dependant* |
| `2` | **Set Brightness** ☀️ | Adjusts the overall brightness percentage. | `[ID, Brightness]`<br>• `Brightness`: 0-100 | Set to 50% Brightness: <br>`[2, 50]` |
| `3` | **Fade** ⏱️ | Fades to a target color over a specified duration. | `[ID, Dur(16-bit), R, G, B, Ease]`<br>• `Dur`: 16-bit duration in milliseconds<br>• `R,G,B`: Target color (0-255)<br>• `Ease`: `1` for ease, `0` for linear | Fade to purple over 1.5s: <br>`[3, 5, 220, 128, 0, 128, 1]` |
| `4` | **Save/Load Preset** 💾 | Saves the current state to a preset button or loads from one. | `[ID, Save Flag, Index]`<br>• `Save Flag`: `1`=Save, `0`=Load<br>• `Index`: Button index (0-3) | Save to Button 1: `[4, 1, 0]` <br>Load from Button 2: `[4, 0, 1]` |

---

### Animation Color Point Structure

Each Color Point used in the **Animation Message** (ID: `1`) has the following 5-byte structure.

| Offset | Field | Size | Description |
|:---|:---|:---|:---|
| `+0` | Red | 1 Byte | Red channel (0-255) |
| `+1` | Green | 1 Byte | Green channel (0-255) |
| `+2` | Blue | 1 Byte | Blue channel (0-255) |
| `+3, +4` | Position | 2 Bytes | 16-bit integer representing the point's position on the gradient (0-1000, which is `position * 10`). |

## Building and Installing on the Microcontroller