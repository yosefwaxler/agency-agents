# How a YWA job runs (the order of work)

Set by Yosef, 2026-12-16. Agents follow this order unless he says otherwise.

1. **Zoning check first.** The Zoning & Code Analyst works out what the lot allows (district, yards, floor area, lot coverage, base plane, height, parking), with every number traced to the survey or drawings. Yosef gives an address or survey and the use he wants; the agent returns the maximum allowed for that use, with the creative options that get there, each cited, and a cross-check against zohgo.ai. Output: a short zoning summary and the zoning sheets, as drafts. Anything unverified is marked TO CONFIRM.
2. **Then the Revit set.** The Revit CD Production agent builds the drawings in YWA's house style, working in a copy of the model. Until the new master template is approved, the current sample set is the style reference.
3. **Code and energy sheets**, flagged for the architect of record to review.
4. **DOB filing and objections**, prepared for the expediter and architect of record. Agents never enter anything in DOB NOW.
5. **Interior spec book**, when the job includes interiors.

At every step Yosef approves before anything changes in a drawing file or goes out.

## The Revit master template
A separate, firm-wide project: a new YWA master template built one sheet at a time (G-001 cover and code, A-101 floor plan, A-501/601 wall sections and details, ID-201 interiors). Each sheet is approved by Yosef before its rules are copied to the rest. `YWA_Template_v22.rvt` is reference only, for its floor-plan wall graphics.

Yosef will redo the template himself, sheet by sheet, when he has time. The rule for that work: **everything the agent does is explained**, so he can edit it on later projects. The agent works in plain, standard Revit features and writes a short "how this works" note for each sheet.
