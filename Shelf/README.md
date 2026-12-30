# Shelf · dt48plus_sh

The shelf tools of NukeCore are commands in the **dt48plus_sh** menu of Nuke's menu bar. Each tool installs in the `dt48plus_sh`
folder of your `.nuke`.

| Tool | What it does | Download |
|---|---|---|
| [**AutoTree**](AutoTree/README.md) | Builds the comp tree of a CG render | [AutoTree v1.1.0](../../../releases/tag/AutoTree-v1.1.0) |
| [**Sort!**](Sort/README.md) | Tidies the selected nodes | [Sort! v1.1.0](../../../releases/tag/Sort-v1.1.0) |
| [**ScaleTree**](ScaleTree/README.md) | Spreads, tightens, flips, aligns and spaces the selected nodes | [ScaleTree v1.0.0](../../../releases/tag/ScaleTree-v1.0.0) |

Nuke 16.0 and later · free · by **Ilhan Turan** ([ilhanturan.fr](https://ilhanturan.fr))

## Install

1. Download the tool's zip from its release and unzip it. It holds `README.txt` and a `.nuke` folder.
2. Copy the `dt48plus_sh` folder inside it into your own `.nuke` folder (Windows: `C:\Users\<you>\.nuke`). Say yes
   if Windows asks to merge the folders.
3. Your first dt48plus shelf tool only: open `init.py` in your `.nuke` folder (create it if it does not exist) and
   add this line:
   ```python
   nuke.pluginAddPath('./dt48plus_sh')
   ```
4. Restart Nuke. The tool is in the **dt48plus_sh** menu of the menu bar, next to Help.

Step 3 is needed once: every dt48plus shelf tool goes in the same `dt48plus_sh` folder. `menu.py`, `LICENSE.md` and
the `dt48` folder are the same in every zip: replace them if Windows asks.

**Update:** copy the new files over the old ones. **Uninstall:** delete the tool's folder in `dt48plus_sh` (`AutoTree`,
`Sort`, `ScaleTree`).

**Nuke 15 or older:** the tools do not load, and the Script Editor says so. Nothing else changes.
