# Nick Colors

Every username gets its own color hash, so it is the same everywhere you see it. Optionally, names also vary in weight, italics, small caps and a little icon. This is the [Nick Colors](https://github.com/z0mbieparade/cyberspace-nick-colors) userscript, built in, and on by default.

## One name

Choose **Color** in a name's [user menu](User-Menu) to set its color, icons, weight, italics, small caps, inversion, font or extra CSS. The previews at the top show the result in a chat line, a mention, and an inverted box. **Save** keeps it; **Reset** goes back to the name's default.

Its **Backup** section copies or loads one name's style. Its **[SETTINGS]** button goes to the settings for every name.

## Every name

The settings for every name are in **Settings > AtmoMod > Nick Colors**, or in a dialog from the Grease/Tampermonkey menu command **Nick Colors Settings**.

| Section | What it sets |
|---|---|
| Preset theme | Starting ranges that suit one of the site's themes |
| Monochrome mode | One color for every name |
| Hue, Saturation, Lightness Range | The range each name's color is picked from, or a spread around the site theme's own color |
| Contrast | Inverts a name that would be hard to read against its background, below a WCAG contrast ratio |
| Style Variation | Varies weight, italics and small caps per name, and adds icons from a set |

[Color Logic](Color-Logic) explains the math.

At the bottom of the section:

| Button | What it does |
|---|---|
| **Reset to Preset** | Puts the settings above back to the selected preset, or with none selected to the site theme's. Per-user colors and notes stay |
| **Reset Custom Nick Color Settings** | Removes the custom color, icons and style set for each user with **Color**; a name with a site-wide override goes back to it. Notes stay. It cannot be undone, so save a settings file first if you might want them back |

Both ask first. In the Tampermonkey menu, **Refresh Nick Colors** finds and recolors every name on the page, and **Clear All Custom Colors** does what Reset Custom Nick Color Settings does.

## Site-wide overrides

Some names have a style everyone sees by default. These come from [`overrides.json`](https://raw.githubusercontent.com/z0mbieparade/cyberspace-atmospheric-modulator/refs/heads/main/overrides.json) in the repo. Your own custom styles override it. Only a name's look comes through: colors, fonts, spacing, decoration and icons.

To ask for one for your own name: choose **Color** on your name, set the style, then choose **Request Override**. It sends the style to @z0ylent as a C-Mail. If C-Mail opens instead with no message filled in, choose **Copy to Clipboard** under **Backup** in that dialog and send the text yourself.
