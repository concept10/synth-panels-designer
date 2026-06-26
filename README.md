Synth Panel Designer is a free extension for INKSCAPE software. With SPD you can design Synthesizers an Electronic Musical Instruments UI combining over 140 parameters to create panels, knobs, sliders and professional grade scales.

> **This is a GitHub fork** of the original project hosted on [GitLab](https://gitlab.com/Faselunare/synth-panels-designer). This fork adds compatibility with **Inkscape 1.3 and 1.4**.

## Compatibility

Requires **Inkscape 1.2 or later**. Tested with Inkscape 1.3 and 1.4.

## Changes in this fork

- Replaced all deprecated `_gui-text` attributes with `gui-text` in the INX file (Inkscape 1.3+ requirement)
- Replaced deprecated `<option>` elements with `<item>` elements in optiongroups
- Updated `self.svg.selected` to `self.svg.selection` (Inkscape 1.3+ API)
- Removed unused imports and dead code

## Installation

Copy `SynthPanelsDesigner.py` and `SynthPanelsDesigner.inx` (along with the `assets/` folder) into your Inkscape extensions directory:

- **Linux/macOS**: `~/.config/inkscape/extensions/`
- **Windows**: `%APPDATA%\inkscape\extensions\`

Then restart Inkscape. The extension appears under **Extensions → Render → Synth Panels Designer**.

# KNOWN BUG
* sometimes the extension stops working, doesn't draw anything anymore and then it must be closed and reopened. Other times you have to restart inkscape.

