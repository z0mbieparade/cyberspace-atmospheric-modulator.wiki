# User Menu

Right-click a username, or press and hold it on a touch screen, for a menu of what to do with that user.

| Item | What it does |
|---|---|
| **Color** | Opens that name's [nick colors](Nick-Colors#one-name) dialog: color, icons, style. Shown while nick colors is on, unless only chooms are colored |
| **Add Color** | With [only chooms colored](Nick-Colors#chooms), adds them to your chooms, so their names get colored |
| **Edit Color** | With only chooms colored, for a choom: the same dialog as **Color** |
| **Remove Color** | With only chooms colored, for a choom: takes them off your chooms. Their custom color stays saved for if you add them again |
| **Notes** | Opens that name's [notes](Nick-Notes). Shown while nick notes is on |
| **Poke** | Sends the same nudge as the **[P] Poke** button on their profile |
| **Profile** | Goes to their profile |

While you are on someone's profile page, their menu leaves out **Poke** and **Profile**: the page has its own buttons for both.

| Key | What it does |
|---|---|
| Arrow keys, Home, End | Pick an item. Pointing at one picks it too |
| Enter | Choose the picked item. A click does the same |
| Escape | Close the menu, back to the name |
| Tab | Close the menu and move on from the name |

From the keyboard, focus a name and press the menu key or Shift+F10 to open the menu.

**Poke** goes through the Cyberspace API, so Tampermonkey must be allowed to reach `api.cyberspace.online` ([Installing](Installing#permissions)). Cyberspace allows one poke an hour, and eight a day, across all users.

The menu opens on the usernames the script finds: profile links where names are listed, and @mentions. It finds them while [nick colors](Nick-Colors) or [nick notes](Nick-Notes) is on; with both off, right-click gives the browser's own menu.
