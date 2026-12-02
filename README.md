# PRP Building Blocks

PRP Aviation's Building Blocks study guide for every program: Private, Instrument, Commercial, CFI, CFII, Cirrus Transition / TCI, UPRT, Flight Review and IPC. Each block lists what to read, the regulations, the ACS standard and what to show your instructor.

Live at https://sweeneyf15.github.io/prp-building-blocks/

Deep links: a program's board is `#ppl`, `#ins`, `#com`, `#cfi`, `#cfii`, `#sr`, `#uprt`, `#fr` or `#ipc`, and a block's page is its id, such as `#ppl-solo` or `#ins-7`. The PRP Training app links to these, so keep ids stable when editing.

Blocks also cite aircraft manuals by section and page (Cessna 172K, Cirrus SR20 G6 and G7) under "Check it in your airplane's POH". The manuals themselves are not hosted here. To add an aircraft, add it to `AIRCRAFT` and its pages to `POH` in `index.html`; `BLOCK_POH` maps each block id to POH topics. The app can add `?ac=c172` or `?ac=sr20` (or `sr20g6`, `sr20g7`) to show only the student's aircraft; the browser remembers it until the next app link or "Show all aircraft".

`index.html` is a single file with its data and logo built in. Its source is the project's `building-blocks/website/prp-building-blocks-all-programs-beta.html`.

`policy.html` is the PRP Aviation Student Responsibility Policy and Terms of Use. The first visit shows a one-time "I understand" notice, remembered in that browser. Links from the PRP Training app carry `?ack=1` once the student has accepted in the app (where each acceptance is recorded per student), so they skip it. Every page has the copyright line and a Terms of Use link in its footer.

Copyright (c) 2026 PRP Aviation. All rights reserved.
