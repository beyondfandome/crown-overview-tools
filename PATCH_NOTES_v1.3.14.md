# v1.3.14 — Fight Club NPCs & safe house roster imports

- Fight Club gains two permanent scratch entrants, NPC A and NPC B. Independently edit name, House, Prowess, Martial, weapon, armor, favored weapon and round modifiers, wound capacity/remaining wounds, Valyrian steel, traits and quirks. Scratch edits and the existing roster/history stay in browser-local Fight Club storage; no campaign actor or token is modified.
- Add GM-only house roster import API for the supplied script macros. Choose player, starting land province, optional culture and religion, and optionally register the selected province to the house. Review required before creation.
- Import uses native Crown character token/actor creation, copies the recorded spreadsheet stats without applying trait modifiers twice, and skips matching existing character records across scenes and actors. Province registration refuses another player's province or unrelated named house; normal ownership setup rules apply.
- No starting realm resources, holdings, or character portraits are invented. A pre-existing actor without a map token is skipped; place it manually if needed.
- Based on v1.3.13; shared-command and prior winter functionality retained.
