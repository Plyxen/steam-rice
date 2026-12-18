# Contributing

Bug reports, ideas and pull requests are welcome.

## Reporting something

Open an issue with:

- what you see, and where in Steam (library, a game's page, Big Picture, a menu…)
- a screenshot, cropped so that no friend's name or avatar is in it
- your system (Windows, Linux, macOS) and the steam-rice version (the about tab of the steam-rice window, or `version` in `skin.json`)

## Changing it

Fork the repo, make the change on a branch, and open a pull request against `main`.

The files:

- `mono.js` rewrites Steam's own style sheets: blue becomes grey, or follows the colours. Colour fixes usually belong here, not in new rules.
- `rice.css` is the rest: wallpaper, panes, the terminal touches and the options. Name Steam's parts by their readable class names (`TopBar`, `SuperNav`, `BottomBar`) wherever there is one, so that Steam updates don't break them: Steam's real names are generated ones like `d6lC1DgobB8-`, and Millennium swaps them in when it serves the file. Where Millennium has no entry for a name (`MenuOpen` is one), write the generated name next to it, `:is(.MenuOpen, ._--XFGHAJq5c-)`, with a comment saying why.
- `settings.js` is the steam-rice window. It builds its list from `skin.json`, so a new option shows there without changes here.
- In both scripts, **no quote marks inside a regular expression**: write `\x22` for `"` and `\x27` for `'`. Millennium swaps class names in theme scripts too, in every string. A quote mark inside `/…/` makes it lose track of where strings start, and it then renames ordinary code after that point (`.blur()` turned into `.hxxrDeXoxWQ-()`), so the script no longer loads: no rice bowl button, no colours. That was 1.6.0 on Steam's December 2026 build.
- An option is an `options/<name>-<value>.css` file per choice, each setting one variable with `!important`, plus an entry under `Conditions` in `skin.json`. `rice.css` reads the variable with `@container style(--name: value)`.

What the theme keeps to:

- **Nothing in the top bar moves or changes size.** Menus, tabs, the bell, the window buttons and Play stay where Steam has them, so people's hands still find them. Restyle, don't move.
- **Flat and tiled.** Panes touch, with thin borders: no gaps, floating cards, shadows, or hover highlights on panes and covers.
- **People's pictures stay in colour.** Avatars, their frames and profile pages are not greyed.
- **No installer or other scripts.** Millennium's store doesn't take themes with installation or executable scripts. `mono.js` and `settings.js` are theme scripts that Millennium loads; please don't add others.

## Trying a change

Copy the repo's files into `<Steam>/millennium/themes/steam-rice` (keep a copy of yours first), and pick the theme in Millennium. To look inside Steam, start it with `-dev` (before Millennium 3.7: `-cef-enable-debugging`) and open `http://localhost:8080` in a Chromium browser: every Steam window is listed there with its own DevTools.

Check the main window, a game's page, and Big Picture if your change can reach it.

## Commits

Millennium shows commit messages in its update list, so write them for the people updating: what changed for them, in plain words. A release bumps `version` in `skin.json`.

## Licence

steam-rice is GPL-3.0-or-later. What you contribute is under the same licence.
