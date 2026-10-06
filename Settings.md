# Settings

Every setting is on the site's own settings page, in the **AtmoMod** tab: `/settings/<any tab>#atmomod`. On the tab, changes save as you make them.

To get there:

- the button under the globe at the top of the sidebar. It has a dashed border, so it isn't mistaken for one of the site's own. Collapsed, it is a waveform icon; open, it reads **AtmoMod** and the version. On a phone, the waveform icon sits beside the globe in the bar along the bottom of the screen.
- the **[SETTINGS]** button in a dialog,
- or, as a dialog, the Tampermonkey menu command **Atmospheric Modulator Settings**. The dialog keeps changes only when you choose **Save**.

The tab opens with a warning and the version: report problems to @z0ylent, not to Cyberspace's creator.

Each section folds up under its title: click the title to open or close it. Each stays the way you left it; the first time, only **Atmospheric Modulator Settings** is open. The buttons that lead to a section open it.

## Sections

| Section | What it holds |
|---|---|
| Atmospheric Modulator Settings | The feature switches below |
| Nick Colors | The settings for every name ([Nick Colors](Nick-Colors#every-name)), **Only color my chooms**, and **Import from Nick Colors**. Shown only while nick colors is on |
| Chooms | Everyone you have customized ([below](#chooms)). Shown while nick colors or nick notes is on |
| Backup & Troubleshooting | Settings files, debug mode, the debug log, Report Issue, Erase All Settings ([page](Backup-and-Troubleshooting)) |

## Chooms

One row per user with a custom color, a note, or a choom star, by name, in lined-up columns:

| Part | What it does |
|---|---|
| The star | Bright ★ for a choom, dim ☆ for anyone else. Click it to add or remove them ([Chooms](Nick-Colors#chooms)) |
| The name | Drawn as the page draws it: in its color, or in the site's colors while **Only color my chooms** is on and its star is dim. Click it for the Color dialog ([Nick Colors](Nick-Colors#one-name)) |
| The note | Click it, or the pencil after it, for the Notes dialog; **add note** on a user without one ([Nick Notes](Nick-Notes)) |
| Trash | Deletes the note, after asking |

Each part shows only while its feature is on.

Below the list, **Reset Custom User Styles** removes every custom color, after asking ([Nick Colors](Nick-Colors#all-your-colors)). It shows while nick colors is on.

## Feature switches

| Setting | Default | What it does |
|---|---|---|
| Show original image on hover | On | [Image Undither](Image-Undither) |
| Press-and-hold time on touch screens | 500 ms | How long a touch holds before an image is revealed. 100–2000 ms |
| Give every username its own color | On | [Nick Colors](Nick-Colors). Off hides its settings section and its menu item, and takes the colors off every name, at once; its Tampermonkey menu commands stay until the page reloads |
| Keep personal notes on users, shown on hover | On | [Nick Notes](Nick-Notes). Off hides **Notes** from the menu, and notes from the Chooms section, at once; notes on hover stay until the page reloads |

**Debug mode** is in Backup & Troubleshooting, off by default ([page](Backup-and-Troubleshooting#debug-mode-and-the-console)).

To put everything back as installed, use **Erase All Settings** at the bottom of the tab ([page](Backup-and-Troubleshooting#erase-all-settings)).
