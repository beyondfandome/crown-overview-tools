# v1.3.10 — Market Forces and Toolbar Cleanup
- Includes seasonal harvest and battle recovery from v1.3.8–1.3.9.
- Winter trade Food is automatically zero in both Winter rounds for all categories except Game & Animal Products (hunting). This is enforced in the shared economy calculation, not dependent on GM settings.
- Manage Market Forces displays separate Food and Gold inputs with current effective winter restrictions. Non-hunting winter Food values are shown as read-only 0; all Gold and the hunting Food modifier remain editable. Other seasons and existing stored settings are preserved; reset cannot bypass winter restrictions.
- Fisheries buildings continue half Food during Winter; Fish & Aquatic Resources trade goods provide no Food. Settlement development and other building restrictions remain unchanged. Manual income and Gold retain prior market behavior.
- Removed Repair Player Province Identity and Audit Province / House Data buttons from the main GM toolbar; the maintenance functions remain available via the module API.
- Tested all 106 catalog trade goods, both seasonal outcomes and existing battle recovery logic. Live Foundry testing still needed.
