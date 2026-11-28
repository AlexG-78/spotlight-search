# Changelog

## Unreleased

- `install.sh` turns Spotlight Search on also where it was turned off before (listed in GNOME's `disabled-extensions`, which wins over `enabled-extensions`). Right after an install the shell does not know the extension yet, so the script writes the settings itself; it left that entry, and Spotlight stayed off after the login. `status` now counts such an extension as off.
- Runs on GNOME 50 (Ubuntu 26.04) as well. GNOME 50's Clutter has no snippet shaders, so the rounded glass goes through Shell.GLSLEffect there; and GNOME 50 paints a clone of the whole window group empty, so the glass mirrors its windows one clone each.
- Turn Dark Mode On/Off leaves the shell theme alone. It switched a theme like MacTahoe-Dark to its Light variant, and GNOME's own Dark Style never switched it back: dark text on the dark menus.
- `install.sh` asks nothing when the choice was made in MacBook Pro Setup (`MBP115_ANSWERS`), and keeps a shortcut you picked in Spotlight's settings.
- The search field says "Spotlight Search"; the planned "Ask" (AI answers) is dropped, web search stays (DuckDuckGo, Google, Bing, Startpage, Ecosia or your own URL in the settings).

## 1.0.0 – 2026-11-03

Initial release.
