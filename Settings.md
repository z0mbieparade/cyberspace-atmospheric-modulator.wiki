# Settings

Every setting is on the site's own settings page, in the **AtmoMod** tab: `/settings/<any tab>#atmomod`. On the tab, changes save as you make them.

To get there:

- the button under the globe at the top of the sidebar. It has a dashed border, so it isn't mistaken for one of the site's own. Collapsed, it is a waveform icon; open, it reads **AtmoMod** and the version.
- the **[SETTINGS]** button in a dialog,
- or, as a dialog, the Tampermonkey menu command **Atmospheric Modulator Settings**. The dialog keeps changes only when you choose **Save**.

The tab opens with a warning and the version: report problems to @z0ylent, not to Cyberspace's creator.

## Sections

| Section | What it holds |
|---|---|
| Atmospheric Modulator Settings | The feature switches below |
| Nick Colors | The settings for every name ([Nick Colors](Nick-Colors#every-name)), and **Import from Nick Colors**. Shown only while nick colors is on |
| Backup & Troubleshooting | Settings files, debug mode, the debug log, Report Issue, Erase All Settings ([page](Backup-and-Troubleshooting)) |

## Feature switches

| Setting | Default | What it does |
|---|---|---|
| Show original image on hover | On | [Image Undither](Image-Undither) |
| Press-and-hold time on touch screens | 500 ms | How long a touch holds before an image is revealed. 100–2000 ms |
| Give every username its own color | On | [Nick Colors](Nick-Colors). Off hides its settings section and its menu item at once; names keep their colors, and its Tampermonkey menu commands stay, until the page reloads |
| Keep personal notes on users, shown on hover | On | [Nick Notes](Nick-Notes). Off hides **Notes** from the menu at once; notes on hover stay until the page reloads |

**Debug mode** is in Backup & Troubleshooting, off by default ([page](Backup-and-Troubleshooting#debug-mode-and-the-console)).

To put everything back as installed, use **Erase All Settings** at the bottom of the tab ([page](Backup-and-Troubleshooting#erase-all-settings)).
