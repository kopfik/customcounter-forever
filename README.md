# Custom Counter (WoW Forever)

**Counts items in your bags, gold, currencies, skills and reputations towards your goals, and shows it like the quest tracker.**

Custom Counter is a World of Warcraft addon for the Forever client. You pick what to follow and how much of it you want, and the progress stays on the screen:

```
Frozen Orb
  - 12/20 (60%)
```

It looks and works like its sibling addon Kill Counter.

![Custom Counter: the counts on the screen (left) and the /cc list](docs/screenshot.png)

---

**Project status:** Early version (0.1).

**Transparency:** Custom Counter is written entirely by AI. All of the code and this documentation were produced by an AI coding assistant (Claude); the maintainer is not a programmer and did not write any of it by hand. His part was deciding what the addon should do, testing it in the game and reporting what was wrong. The code is one Lua file, kept readable and commented so that it can be inspected directly.

**License:** [MIT](LICENSE)

---

## What it does

- Follows items in your bags, your gold, any currency of the Currency tab (emblems, tokens, marks...) and any skill of the Skills tab (professions, Fishing, Cooking, weapon skills...), and the reputation with any faction.
- Shows the amounts on the screen in the style of the quest tracker, with an optional goal (12/20 (60%)) and inside a window frame.
- Reads the real amounts from the game whenever they change; nothing has to be counted by hand.
- Keeps a separate list for every character.

## Install

1. Download this repository.
2. Copy the folder `CustomCounter` into `World of Warcraft/_forever_/Interface/AddOns/`.
3. Start the game, or log out to the character select screen and back in.

The list is stored by the game in `WTF/Account/<account>/SavedVariables/CustomCounter.lua`.

## Use

Type `/cc` or middle-click (mouse wheel) the **Custom Counter** bar on the screen to open the list; Esc or a middle click in the window closes it.

- **Add:** (first line of the list): click into the field, then **Shift + click** an item in your bags or a currency in the Currency tab, and press **Add**. You can also drag an item onto the field, or type an item ID (from the Wowhead URL), the name of an item in your bags, the name of a currency (its header in the Currency tab must be open), the name of a skill (e.g. `Tailoring`; its header in the Skills tab must be open) or `gold`. Shift + click on a profession works too.
- **Add gold** adds your gold (whole gold coins).
- **Add rep** opens a menu of all factions of your Reputation tab. The line shows the standing and the way to the next one, as the game does: Honored 11,931/12,000 (99%); its goal is set by the game. Factions under a folded header in the Reputation tab are not in the menu.
- **Add skill** opens a menu of all skills of your Skills tab (professions, secondary skills such as Cooking, Fishing or Riding, weapon skills...). Skills under a folded header in the Skills tab are not in the menu.
- **Search** (top right) shows only the lines whose name contains the typed text; the X clears it. The arrows are off while searching.
- **show** (checkbox) says whether the line is on the screen. The lines with the tick are always at the top of the list, the ones without it under them.
- **The icon** shows the game's tooltip of the item or currency.
- **have** is how much you have now: items in your bags (not the bank), the currency, gold, or the skill level.
- **goal** (optional) turns the count into "have/goal (percent)", e.g. 12/20 (60%); a reached goal turns grey with a green tick.
- **left** (checkbox, needs a goal) shows how many are still missing instead of the percent: 707/900 (193 left).
- **The arrows** change the order of the lines (also on the screen), among the ticked ones or among the unticked ones; **Sort A-Z** puts both parts in alphabetical order.
- **Remove** stops following it.
- **On the screen** the lines are split into sections, **Items**, **Currencies** (gold included), **Professions** (the skills under the Professions header of the Skills tab, plus Cooking, First Aid and Fishing), **Skills** (all other skills) and **Reputation**, under a **Custom Counter** bar, as in the quest tracker. The button on the right of each bar folds that section, or with the top bar everything, up and opens it again.
- **Compact** puts the count on the same line as the name, at its right end.
- **Frame** puts a window frame around the counts on the screen. Its X hides them, as **Hide** does.
- **Hide** hides the counts on the screen; the lines keep their show ticks. `/cc hide` and `/cc show` do the same (also from a macro).
- **Alt + drag** moves the counts on the screen.
- `/cc add <item ID, name or gold>` adds that (also from a macro, e.g. `/cc add gold` or `/cc add 43102`).

## Requirements

- World of Warcraft, Forever client (interface 16001).
- No other addons or libraries.
