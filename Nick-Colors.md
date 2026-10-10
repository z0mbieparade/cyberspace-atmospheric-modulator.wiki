# Nick Colors

Every username gets its own color hash, so it is the same everywhere you see it _and_ for every other user using the same userscript. Optionally, names also vary in weight, italics, small caps and little pre/post icons. This is the old deprecated [Nick Colors](https://github.com/z0mbieparade/cyberspace-nick-colors) userscript, merged in, and on by default.

In an attempt to be WCAG compliant, aesthetically pleasing for the many themes, AND give everyone their own ability to customize to their heart's content was fairly complex. There's more about it [over on this page](Color-Logic). 

![Nick Colors setting](assets/settings-nick-colors.png) 

Once `Nick Colors` is enabled, you'll have a Nick Colors settings section. You can then:
1. choose to have the nick colors follow your site theme (they adjust when you change themes)
2. choose to set your own nick colors (do not change when you change your them)

If you choose to leave `Follow site theme` off you can select a preset to start from. This is just a starting point, your browser will remember your settings.

### Preset Examples

![Full Spectrum Preset](assets/nick-colors-dark-full-spectrum.png)
![z0ylent Preset](assets/nick-colors-dark-z0ylent.png)
![Dark Preset](assets/nick-colors-dark.png)
![Light Preset](assets/nick-colors-light.png)
![LCD Preset](assets/nick-colors-lcd.png)
![C64 Preset](assets/nick-colors-c64.png)
![VT320 Preset](assets/nick-colors-vt320.png)
![Matrix Preset](assets/nick-colors-matrix.png)
![Poetry Preset](assets/nick-colors-poetry.png)
![Brutalist Preset](assets/nick-colors-brutalist.png)
![GRiD Preset](assets/nick-colors-grid.png)
![Crypt Preset](assets/nick-colors-crypt.png)
![Bubblegum Preset](assets/nick-colors-bubblegum.png)
![Top8 Myspace Preset](assets/nick-colors-top8.png)
![System Preset](assets/nick-colors-system.png)

### Monochrome Mode

Now it's time customize, maybe you decide you don't want any hue, saturation, or lightness variation:

![Monochrome Mode Off](assets/nick-colors-monochrome-mode-off.png)

That's what this toggle is for, it means all the nick colors will be exactly the same color. You can still vary them in other ways such as bold, italic, small-caps, icons.

![Monochrome Mode On](assets/nick-colors-monochrome-mode-on.png)


## Site-wide overrides

Some names have a style everyone sees by default. These come from [`overrides.json`](https://raw.githubusercontent.com/z0mbieparade/cyberspace-atmospheric-modulator/refs/heads/main/overrides.json) in the repo. Your own custom styles override it. Only a name's look comes through: colors, fonts, spacing, decoration and icons.

To ask for one for your own name: choose **Color** on your name (**Edit Color**, after **Add Color**, while only chooms are colored), set the style, then choose **Request Override**. It sends the style to @z0ylent as a C-Mail. If C-Mail opens instead with no message filled in, choose **Copy to Clipboard** under **Backup** in that dialog and send the text yourself.

Next: [Nick Notes](Nick-Notes)
