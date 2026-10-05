# Development

```bash
npm install
node build.js [version] [--no-minify]   # -> cyberspace-atmospheric-modulator.user.js
npm test
```

The source files are concatenated, in the order `userscript.config.js` lists them, into one strict-mode function: no modules, no bundler. The built `.user.js` is committed; installs and updates load it from the repo.

## Layout

| Path | Holds |
|---|---|
| `userscript.config.js` | The metadata header and the source files, in bundle order |
| `build/` | The builder: concatenation, SCSS, exclusions, minification |
| `src/*.js` | The script's core: config, settings, the feature registry, the user menu, the sidebar button, startup |
| `src/shared/` | Code for any Cyberspace userscript: storage, dialogs, inputs, theme colors, update check, the settings tab, the Cyberspace API. |
| `src/image-undither/`, `src/nick-colors/`, `src/nick-notes/` | The features |
| `src/exclusions.json` | Hosts and paths the script stays off |
| `docs/themes.txt` | The site's theme colors, as the site lists them, for keeping `THEME_COLORS` (`src/shared/theme-colors.js`) in step. Not part of the build |
| `assets/logo.svg` | The logo. The README shows it; the build copies its shapes into the sidebar button and the settings tab's heading (`textConstants` in the config) |
| `overrides.json` | [Site-wide nick styles](Nick-Colors#site-wide-overrides), loaded from the `main` branch |
| `CHANGELOG.md` | What changed in each release |
| `tests/` | Tests, in jsdom |

## Features

A feature lives in `src/<feature>/`. Nick colors and nick notes each sit in a block of their own (a `{ scope }` group in the config), so their names cannot clash with the rest. A feature joins in through:

- `registerFeature` (`src/features.js`): its switch, boot, storage reload, and its parts of the backup, debug log and issue report,
- `watchUsernames` (`src/shared/usernames.js`): starts the shared username finder, and hears about each name it marks (`data-atmo-user`),
- `registerUserMenuItem` (`src/user-menu.js`): its [user menu](User-Menu) items,
- `registerSettingsSection` (`src/shared/settings-page.js`): a section on the settings tab.

## Decisions

- **Concatenation, not modules.** The script ships as one self-contained file with no runtime dependencies.
- **The settings tab is a hash, not a route.** The site has one route per settings tab and no catch-all: `/settings/atmomod` would match its `/:username/:postId` page. So the tab is `/settings/<current tab>#atmomod`.
- **The API through the site's own login.** Asking for a password would put it in a userscript; the session the site already holds is read per request and never stored.
