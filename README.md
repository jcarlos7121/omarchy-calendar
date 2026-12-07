# Calendar (Omarchy bar plugin)

Omarchy's clock and month grid, plus each day's calendar events, in the top bar.

<img width="920" height="1228" alt="image" src="https://github.com/user-attachments/assets/0f77463a-d90d-4c71-b8a0-c4eed040aefa" />

## Install

```sh
git clone git@github.com:jcarlos7121/omarchy-calendar.git ~/.config/omarchy/plugins/juanhinojo.calendar
omarchy bar put juanhinojo.calendar --section center
```

Events come from `calendar-sync`, which fetches your iCal feeds into a JSON file the
plugin reads, and `calendar-join` opens a meeting's video link. Both live in
[jcarlos7121/.dotfiles](https://github.com/jcarlos7121/.dotfiles) under `home/.local/bin/`;
the header of `calendar-sync` explains its config. Your calendars' secret iCal
addresses stay in that local config and are never part of this repo.
