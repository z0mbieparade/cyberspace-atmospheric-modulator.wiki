# Backup and Troubleshooting

The last section of **Settings > AtmoMod** covers the whole script. The Grease/Tampermonkey menu command **Atmospheric Modulator Settings** has the same controls.

## Backup

| Control | What it does |
|---|---|
| Save Settings File, Copy to Clipboard | Exports every setting: the feature switches, nick colors' settings, per-name styles, chooms, and notes |
| Load Settings File, Paste from Clipboard | Imports an export from this script. **Warning:** it replaces the settings it holds |

Per-name styles come back limited to color, background color, font, letter spacing, text decoration, inversion and icons, whoever made the file. Icons keep up to 50 characters, other values up to 200, and no CSS value may hold `url()`, `image-set()`, `expression()`, `javascript:`, `\`, `;`, `{`, `}`, `<`, `>`, a line break or another control character. The reason: a shared file is a way to get script onto the page, so an import cannot tell yours from anyone's. Anything else typed under Additional CSS is left out, and the import says how many styles it left out.

Debug mode is not exported. A file from the separate Nick Colors userscript goes through **Import from Nick Colors** instead ([Installing](Installing#moving-from-nick-colors)).

## Debug mode and the console

**Debug mode** logs details to the browser console, and shows nick colors' calculations in its dialogs and on hover.

Every console line starts with `[AtmoMod]`, and a feature's with its folder:

| Prefix | From |
|---|---|
| `[AtmoMod]` | The script itself: storage, updates, C-Mail, the settings tab |
| `[AtmoMod\|image-undither]` | [Image Undither](Image-Undither) |
| `[AtmoMod\|nick-colors]` | [Nick Colors](Nick-Colors) |
| `[AtmoMod\|nick-notes]` | [Nick Notes](Nick-Notes) |

Filter the console on `AtmoMod` for every line, or on `AtmoMod|nick-colors` for one feature's. `[AtmoMod]`, with the bracket, matches only the script's own lines.

**Save Debug File** and **Copy Debug Log** give the script's state and each feature's, for a bug report. They count your notes but never include them.

## Report Issue

**Report Issue** asks what went wrong and how to make it happen, then sends it to @z0ylent as a C-Mail from you. **Also sent** shows the version, settings summary and page address that go with it, before you send.

| Result | What it means |
|---|---|
| Report sent to @z0ylent | It went through the Cyberspace API |
| C-Mail opens instead | The API could not be used: signed out, email not verified, or `api.cyberspace.online` not allowed. The message is filled in when the page allows it. If the box is empty, write the report there; **Copy Debug Log** gives the details |
| It may not have sent | The connection dropped mid-send. Check your C-Mail with @z0ylent before sending again |

You can also report on the [repo's issues](https://github.com/z0mbieparade/cyberspace-atmospheric-modulator/issues).

## Erase All Settings

**Erase All Settings**, at the bottom of the tab, puts the script back as it was installed: every feature switch, nick colors' settings, every per-name style, every note, and debug mode. It asks first, and cannot be undone. To keep a copy, choose **Save Settings File** before erasing.
