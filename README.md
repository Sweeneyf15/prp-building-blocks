# PRP Building Blocks

PRP Aviation's Building Blocks study guide for every program: Private, Instrument, Commercial, CFI, CFII, Cirrus Transition / TCI, UPRT, Flight Review and IPC. Each block lists what to read, the regulations, the ACS standard and what to show your instructor.

Live at https://sweeneyf15.github.io/prp-building-blocks/

Deep links: a program's board is `#ppl`, `#ins`, `#com`, `#cfi`, `#cfii`, `#sr`, `#uprt`, `#fr` or `#ipc`, and a block's page is its id, such as `#ppl-solo` or `#ins-7`. The PRP Training app links to these, so keep ids stable when editing.

Blocks also cite aircraft manuals by section and page (Cessna 172K, Cirrus SR20 G6 and G7) under "Check it in your airplane's POH". The manuals themselves are not hosted here. `AIRCRAFT` and `POH` hold each aircraft's pages; `BLOCK_POH` maps each block id to POH topics. The app can add `?ac=c172` or `?ac=sr20` (or `sr20g6`, `sr20g7`) to show only the student's aircraft. A signed-in student's own airplane from their app record does the same. The choice lasts for that tab only (until "Show all aircraft"), so it never carries over to the next person or visit.

**Members only.** The site is for PRP Aviation's active training clients and PRP staff. `index.html` holds no study material: it signs the visitor in with the PRP Training app's sign-in (students get a 6-digit email code, staff use Sign in with Microsoft), then loads the material from PRP's Supabase function `study-site`, which checks the person first. Inactive clients can request reactivation from the page; anyone else sees "Contact PRP Aviation". A link from the app carries a one-time `?pass=` so students land signed in. Every time a client opens the site, their progress from the app record comes with the material, so the blocks start out as their instructor marked them even when they sign in here directly. The first time a person signs in on a browser, the app's marks color the board. After that their own taps stay; a block changes only when the instructor changes its mark in the app. Marks are kept per signed-in person (students and staff), so people sharing a browser don't change each other's boards. A staff member's app link for a student shows that student's marks. Every course is listed; a client opens their own courses, Flight Review and IPC, plus any an instructor unlocks in the app. Other courses show locked with Request access, and their material is never sent. PRP staff open everything. Only the project's publishable key is in this page. Who gets in, and how to edit the material, is in the PRP Training app repository (`supabase/README.md`, "The Building Blocks study site").

The full page with the material built in is the project's `building-blocks/website/members-only/prp-building-blocks-full.html`; `split_site.py` in the app repository turns it into this `index.html` and the function's content.

`policy.html` is the PRP Aviation Student Responsibility Policy and Terms of Use. The first visit shows a one-time "I understand" notice, remembered in that browser. Links from the PRP Training app carry `?ack=1` once the student has accepted in the app (where each acceptance is recorded per student), so they skip it. Every page has the copyright line and a Terms of Use link in its footer.

Copyright (c) 2026 PRP Aviation. All rights reserved.
