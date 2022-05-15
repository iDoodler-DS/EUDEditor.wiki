## 0.18.0.0
- [x] Fix GetValue Button (Deaths/Kills Wrong address)
- [x] Translate New Command Card Button (Firegraft)
- [x] Add English Translation (Trigger Editor)
- [x] Bump to version 2.5 (0.18.0.0)
- [x] Disable Deprecated Functionality (GRP/BinEditor/TileSet)
- [x] Resize DatEdit window to 800x600 and adjust layout of Unit, Weapon, Flingy, Sprite, Image, Upgrade, Tech, Order, Sound, Portrait panels to fit
- [x] Fix translation for Custom field function button
- [x] Add recent files to open menu
- [x] Fix DatEdit Time Cost field (Incorrect by 0.8%; Increment by {seconds>frames}; Possibly change to {seconds>milliseconds})
- [x] Fix/Remove outdated functions (Trigger Editor)
- [x] Simplify log output window and highlight error
- [x] Fix SetCountdownTimer Action (Time field fails to change)
- [x] Fix Cutoff Strings in the Forms
- [x] Add common custom condition/action to the existing list (e.g. new eps functions)
- [x] Update icon and some resources

---

## 0.18.0.1
- [ ] Improve project loading time and performance of using modules:
  - [ ] DatEdit
  - [ ] Firegraft
  - [ ] Trigger Editor
- [ ] Further improve UI consistency / label layout 
- [ ] Basic Dark Mode theme
  - [ ] Fix theme not saving properly

## Backlog (later)

### Performance, Improvement, and Additions

- [ ] Add quick jump functionality (TE)
- [ ] Add Drag-and-Drop for TE advanced view
- [ ] Add functionality for selecting multiple elements (TE)
- [ ] Add Find and/or Find and Replace
- [ ] Update and add more built-in conditions/actions
  - [ ] Remove `AlwaysDisplay` attribute from `DisplayText` and `Transmission`. Handle Savefile compatibility.
  - [ ] Add `PlayWavForAll` - `setcurpl(getuserplayerid()); PlayWAV("wavpath");`
  - [ ] Add `CreateUnitAtXY`
- [ ] Rename/Restructure Files/Folders to fix types and improve readability
- [ ] Add support for adding additional languages (All form strings translatable; All in 1 folder for ease of access)
- [ ] Fix Array Variables not populated in default Variable list

### User Interface

- [ ] Fix Text Editor display being offset by 2 lines
- [ ] Add UI overhaul and Full screen option

### Misc Additions

- [ ] Add a Wiki/Guide 
- [ ] Add Wiki/Guide link buttons to relevant sections