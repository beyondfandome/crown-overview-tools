# v1.3.9 — Battle Recovery
- Includes v1.3.8 seasonal harvest and market editor changes.
- GM Military Control → Resolve Battle Casualties: select two armies, pick victor and defeated, enter standing and intact withdrawn troops per existing troop type, and confirm eligible highest surviving Martial (editable).
- Regrouping: d30 + Martial ≥ 30 gives +1 to every recovery roll. Completed Sept-line building (any tier) in the army's final province gives another +1; not cumulative across tiers.
- One d10 per 100 missing soldiers per troop type, with a proportional roll for the remainder. Victory 5+ recovers 75%; defeat 6+ recovers 50%; whole soldiers rounded down.
- Review/override each raw die, reroll individually, reroll a whole army's recovery dice, or cancel without writing. Preview uses current province; final Sept bonus is checked when advancing the round. 
- Confirmation reduces the army to standing/withdrawn soldiers, preserves levy/event/mercenary cohort ratios, updates upkeep, and clears the chosen armies' battle holds. No permanent losses refund manpower. A defeated army with no surviving commander or an army marked destroyed receives no recovery. Deletion is not dismissal.
- Recovery rolls persist on the army until round advance (not available for same-round reinforcement). Multiple battles can be resolved against standing troops. Splitting, transferring, and dismissal of pending-recovery armies wait until round advance. Zero-standing placeholders are omitted from battle import, siege defense/support and army encounters. 
- GM handles battlefield withdrawal, strategic retreat location, captures, pursuit restrictions, and dispersal of victorious armies without a surviving commander separately. No automatic movement of armies or characters.
- Syntax and mocked recovery logic tested; live Foundry testing still needed.
