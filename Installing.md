# Installing

Install the script from its GitHub file. Grease/Tampermonkey then keeps it up to date.

1. Install Greasemonkey or Tampermonkey browser extension. Other userscript extensions may work but aren't tested. In MonkeyScript, everything but [Image Undither](Image-Undither#when-it-doesnt-work) works.
2. Open [cyberspace-atmospheric-modulator.user.js](https://raw.githubusercontent.com/z0mbieparade/cyberspace-atmospheric-modulator/refs/heads/main/cyberspace-atmospheric-modulator.user.js) and choose **Install**.
3. Reload Cyberspace.

## Permissions

Grease/Tampermonkey asks once for each site the script connects to. Allow both.

| Site | Used for |
|---|---|
| `raw.githubusercontent.com` | Checking for updates, and loading [site-wide nick styles](Nick-Colors#site-wide-overrides) |
| `api.cyberspace.online` | [Poke](User-Menu), sending [Report Issue](Backup-and-Troubleshooting#report-issue) and Request Override as C-Mail, and finding your own name when you turn on [Only color my chooms](Nick-Colors#chooms) |

The API calls use the login session the site already has. The script never saves, logs or sends that session anywhere but `api.cyberspace.online`, and only calls the API when you choose something that needs it.

## Where it runs

On cyberspace.online and beta.cyberspace.online, except:

| Where | Why |
|---|---|
| `page.cyberspace.online`, `terminal.cyberspace.online` | User-authored pages and the canvas terminal: the script doesn't load there |
| `/terminal`, `/pages` | The canvas terminal and the page editor: the script loads, but its features stay off |

## Updates

When a newer version is published, a banner at the top of the page offers it. **×** hides the banner until a newer version than that one comes out. The version button at the top of [Settings > AtmoMod](Settings) and in every dialog's footer is highlighted while an update is out; click it to install.

## Moving from Nick Colors

Atmospheric Modulator has the Nick Colors userscript built in. Bring your colors, per-user styles and notes over, then turn Nick Colors off.

1. Make sure **Give every username its own color** is on in [Settings](Settings): the Nick Colors section only shows while it is.
2. Open **Settings > AtmoMod > Nick Colors**. Under **Moving from Nick Colors**, choose **Import from Nick Colors**.
3. In the Grease/Tampermonkey menu, find the **Nick Colors Settings** menu option to open the old settings window. Under **Backup**, choose **Copy to Clipboard** or **Save Settings File**.
4. Paste it into the import dialog, or load the file.
5. Turn the Nick Colors userscript off.

The settings don't carry over by themselves, because each userscript has its own storage. **Warning:** importing replaces the built-in nick colors' settings and custom colors. Notes move to [Nick Notes](Nick-Notes).

**Warning:** don't run both. They keep separate settings, and each recolors every name with its own whenever it refreshes: on a theme change, or when you save in one of its dialogs. So colors set in one can disappear. Right-clicking a name also opens both the other script's dialog and this script's menu. The settings show a warning while both are running.
