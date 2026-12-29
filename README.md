# sdmirror
## Setup
Paste the Folder **com.sdmirror.streamdeck.sdPlugin** under C:\Users\[Your User]\AppData\Roaming\Elgato\StreamDeck\Plugins or your chosen installation path
Restart the **StreamDeck Software**

### Requirements
- Windows 10 / 11
- Elgato Stream Deck 6.4 or newer
- .NET 9 Desktop Runtime

## Extended Display Mode Setup (Optional — Use as a Second Monitor)

Want to drag windows onto your Stream Deck like a real second monitor? Since Windows requires a signed display driver to create a virtual screen, SDMirror does not bundle a driver. Set it up in 4 quick steps:

1. **Install a Virtual Display Driver:** Download and install a signed open-source Windows Virtual Display Driver (e.g., *Virtual Display Driver / VDD*).
2. **Add a Matching Resolution:** In SDMirror's **Extended Display (Virtual Monitor)** section, copy the automatically calculated resolution for your grid (for example `576×576` for **2×2**, `864×864` for **3×3**, `1440×864` for **5×3**, or `2016×1152` for **7×4**). Add that resolution to your virtual display driver.
3. **Arrange Your Virtual Monitor:** Open **Windows Display Settings** and place the new virtual monitor next to your main screen. Drag any app (Spotify, Discord, OBS, chat, system monitor, etc.) onto it.
4. **Select & Scale in SDMirror:** Choose the virtual monitor under **Source → Screen** and set **Scaling Mode** to **Stretch** or **Fit**.

---

## Mirror Any Screen or Window Across Any Grid

SDMirror turns any arrangement of Stream Deck keys into a live screen or application mirror — without complex setup.

### Key Features
- **Any Grid Layout:** Automatically detects **2×2, 3×3, 3×4, 4×3, 5×3, 7×4**, or any custom grid (up to **16×16**) from your key positions in **Auto** mode — or configure exact columns, rows, and tile positions in **Manual** mode.
- **Screen or Program Window Capture:** Mirror an entire monitor or a single program window (with quick refresh and automatic re-matching).
- **Smart Scaling Modes:**
  - **Fit:** Keeps the full window visible with its original aspect ratio (custom background color).
  - **Stretch:** Stretches the source to fill the entire grid exactly.
  - **Fill:** Fills the grid without black bars by cropping edges evenly.
- **Multiple Independent Mirrors:** Use *Mirror Groups* to run several separate mirrors at the same time on one Stream Deck.
- **Key Press Actions:** Focus the mirrored window, toggle pause, or do nothing when pressing a tile.
- **Performance & Visual Controls:** Adjustable **FPS (1–30)**, JPEG quality, tile resolution (`144×144 HD`, `96×96`, `72×72`), bezel gap compensation, rotation (`0°/90°/180°/270°`), and horizontal flip.

