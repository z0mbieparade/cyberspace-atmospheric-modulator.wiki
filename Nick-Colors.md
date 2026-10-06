# Nick Colors

Every username gets its own color hash, so it is the same everywhere you see it. Optionally, names also vary in weight, italics, small caps and a little icon. This is the [Nick Colors](https://github.com/z0mbieparade/cyberspace-nick-colors) userscript, built in, and on by default.

## One name

Choose **Color** in a name's [user menu](User-Menu), or **Edit Color** while [only chooms are colored](#chooms), to set its color, icons, weight, italics, small caps, inversion, font or Additional CSS. The previews at the top show the result in a chat line, a mention, and an inverted box. **Save** keeps it; **Reset** goes back to the name's default.

Additional CSS cannot set position, offsets, `z-index`, transforms, `filter`, `content` or `behavior`, and a value cannot hold `url()` or the other patterns an import refuses ([Backup](Backup-and-Troubleshooting)). Save leaves those out and says how many.

Its **Backup** section copies or loads one name's style. Its **[SETTINGS]** button goes to the settings for every name.

## Every name

The settings for every name are in **Settings > AtmoMod > Nick Colors**, or in a dialog from the Grease/Tampermonkey menu command **Nick Colors Settings**.

| Section | What it sets |
|---|---|
| Preset theme | Starting ranges that suit one of the site's themes |
| Only color my chooms | The switch ([Chooms](#chooms)); the [Chooms section](Settings#chooms) in Settings marks each choom. In the settings tab only |
| Monochrome mode | One color for every name |
| Hue, Saturation, Lightness Range | The range each name's color is picked from, or a spread around the site theme's own color |
| Contrast | Inverts a name that would be hard to read against its background, below a WCAG contrast ratio |
| Style Variation | Varies weight, italics and small caps per name, and adds icons from a set |

[Color Logic](Color-Logic) explains the math.

At the bottom of the section:

| Button | What it does |
|---|---|
| **Reset to Preset** | Puts the color settings back to the selected preset, or with none selected to the site theme's. Chooms, per-user colors and notes stay |

It asks first. In the Tampermonkey menu, **Refresh Nick Colors** finds and recolors every name on the page.

## All your colors

The **Chooms** section in [Settings](Settings#chooms) lists every name with a custom color, drawn in it, or in the site's colors while **Only color my chooms** is on and its star is dim. Click a name to open its Color dialog; **Reset** there removes its custom style.

**Reset Custom User Styles**, under **Reset User Specific Styles** below the list, removes the custom color, icons and style set for each user with **Color**. A name with a site-wide override goes back to it. Chooms and notes stay. It asks first and cannot be undone, so save a settings file first if you might want them back. **Clear All Custom Colors** in the Tampermonkey menu does the same.

## Chooms

Turn on **Only color my chooms** in **Settings > AtmoMod > Nick Colors** to color only the people you pick, so they stand out at a glance. Everyone else keeps the site's colors, even with a custom color or a site-wide override.

Turned on with nobody on the list, it adds you first, so your own name stays colored. You can remove yourself like anyone else. Signed out, the list starts empty.

- **Add a choom:** right-click or long-press their name and choose **Add Color**.
- **Edit or remove one:** their menu has **Edit Color** and **Remove Color**. In the **Chooms** section in [Settings](Settings#chooms), each name's star is bright ★ for a choom and dim ☆ otherwise; click it to add or remove them.
- **Removing keeps their custom color:** add them again and it comes back. **Reset** in **Edit Color** clears it.

The list and the switch are part of your backup. **Reset to Preset** leaves them alone.

## Site-wide overrides

Some names have a style everyone sees by default. These come from [`overrides.json`](https://raw.githubusercontent.com/z0mbieparade/cyberspace-atmospheric-modulator/refs/heads/main/overrides.json) in the repo. Your own custom styles override it. Only a name's look comes through: colors, fonts, spacing, decoration and icons.

To ask for one for your own name: choose **Color** on your name (**Edit Color**, after **Add Color**, while only chooms are colored), set the style, then choose **Request Override**. It sends the style to @z0ylent as a C-Mail. If C-Mail opens instead with no message filled in, choose **Copy to Clipboard** under **Backup** in that dialog and send the text yourself.
