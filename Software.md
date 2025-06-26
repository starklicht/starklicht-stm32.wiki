## Description
We will document the Software here.
### Message API Reference

All multi-byte values are encoded in **Big Endian** format.

#### **1. Color Message (ID: `0`)**
Sets a solid color.

| Byte | Field | Description |
| :--- | :---- | :--- |
| 0 | ID | `0` |
| 1 | Red | Red channel (0-255) |
| 2 | Green | Green channel (0-255) |
| 3 | Blue | Blue channel (0-255) |

*   **Example (Set color to Blue):** `[0, 0, 0, 255]`

---

#### **2. Animation Message (ID: `1`)**
Sends a color gradient animation.

| Bytes | Field | Description |
| :--- | :--- | :--- |
| 0 | ID | `1` |
| 1 | Interpolation | `0`=Linear, `1`=Ease |
| 2 | Time Factor | `0`=Once, `1`=Repeat, `2`=Mirror |
| 3 | Duration (Mins) | Duration minutes part (0-59) |
| 4 | Duration (Secs) | Duration seconds part (0-59) |
| 5 | Duration (Centis) | Duration milliseconds/10 (0-99) |
| 6 | Color Point Count | Number of color points (`N`) that follow |
| 7+ | Color Points | `N` blocks of Color Point data (5 bytes each) |

**Color Point Structure (5 bytes per point):**

| Offset | Field | Description |
| :--- | :--- | :--- |
| +0 | Red | Red channel (0-255) |
| +1 | Green | Green channel (0-255) |
| +2 | Blue | Blue channel (0-255) |
| +3, +4 | Position | 16-bit integer (`position * 1000`) |

---

#### **3. Brightness Message (ID: `2`)**
Sets the overall brightness.

| Byte | Field | Description |
| :--- | :--- | :--- |
| 0 | ID | `2` |
| 1 | Brightness | Brightness value (0-100) |

*   **Example (Set brightness to 50%):** `[2, 50]`

---

#### **4. Fade Message (ID: `3`)**
Fades to a target color over a duration.

| Byte | Field | Description |
| :--- | :--- | :--- |
| 0 | ID | `3` |
| 1, 2 | Duration | 16-bit duration in milliseconds |
| 3 | Red | Target Red channel (0-255) |
| 4 | Green | Target Green channel (0-255) |
| 5 | Blue | Target Blue channel (0-255) |
| 6 | Ease Flag | `1` for ease, `0` for linear |

*   **Example (Fade to purple over 1.5s):** `[3, 5, 220, 128, 0, 128, 1]`

---

#### **5. Save/Load Message (ID: `4`)**
Saves the current state to a preset button or loads a state from it.

| Byte | Field | Description |
| :--- | :--- | :--- |
| 0 | ID | `4` |
| 1 | Save Flag | `1` to **save**, `0` to **load** |
| 2 | Button Index | The button index to use (0-3) |

*   **Example (Save to Button 1):** `[4, 1, 0]`
*   **Example (Load from Button 2):** `[4, 0, 1]`

---