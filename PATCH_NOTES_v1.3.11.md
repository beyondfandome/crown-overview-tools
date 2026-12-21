# v1.3.11 — The Long Winter
- World Round Clock offers End Winter / Advance or Extend Winter after Winter 2 and each extended turn. Extending replaces the next calendar slot, not the calendar's length. Winter 3 occupies Spring 1 of the next year; thawing then resumes Spring 2. Extend again to occupy Spring 2 as Winter 4, and so forth. The actual year advances normally.
- Internally, extended turns retain their normal calendar slot key so existing muster, construction, trade, bank, economy, action-lock and battle-recovery schedules remain compatible. Visible clock and harvest logic use the actual Winter season and extended round. Rewind remembers played extended rounds; normal advance resumes the calendar. Forecast date labels may still name the underlying scheduled slot before a GM chooses to extend.
- Army Food upkeep doubles throughout Winter, including extended turns. Navy and Gold upkeep remain unchanged; first-round event/mercenary waivers still apply. Base upkeep is not permanently modified.
- Siege DC +5 in Winter; displayed in assault guidance and roll breakdown.
- Territorial diplomatic takeover DC +2 in Winter (also +2 to the opposing defender's roll where a character contests the action). Other diplomacy/event mechanics remain untouched.
- Open the Granaries costs 3/6/9/12/15 Food per Ruins/Village/Holdfast/Town/City each Winter round, including extensions.
- No changes to manpower recovery, natural population growth, famine consequences, debt/payment rules or winter relief diplomacy.
- Existing harvest restrictions and battle recovery retained. Automated tests cover extended chronology, round-key uniqueness, harvest, army/navy upkeep, siege difficulty and granary amounts, plus prior battle and market regressions. Live Foundry testing outstanding.
