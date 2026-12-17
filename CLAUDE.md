# Notes for Claude: Westwood Women’s Soccer Boosters website

This repository is the live site at https://wwsboosters.org, published by GitHub Pages from `main` (root). Every push to `main` goes live within a couple of minutes. The person asking is a booster parent volunteer, not a developer: explain in plain words and skip git jargon. See README.md for the full handbook and account list.

## Files
- `index.html`: the whole site (HTML, CSS and JS in one file). It is the single master copy. Edit it directly; there is no build step.
- `CNAME`: must contain exactly `wwsboosters.org`. Never delete or change it.
- `favicon.png`, `apple-touch-icon.png`, `og-image.png`: icons and the link-preview image (1200×630).
- Sponsor logos or photos, if added, go in folders like `sponsors/` and `photos/`, referenced with relative paths.

## Where the data lives in index.html
- `EVENTS`: schedule. Fields: `d` (YYYY-MM-DD), `end` (multi-day), `t`/`tEnd` (24h "HH:MM"), `title`, `team` (`varsity` | `jv` | `both` | `all` for booster club), `kind` (`game` | `event`), `ha` (`Home` | `Away` | `Tournament`), `where`, optional `map`, `desc`, `note`, `bye`, `link` ({url,label} shows a button such as "Get tickets"), `flyer` ({src,alt}; image in `flyers/`, alt text must include all the flyer’s details). Helpers: `pair(date,title,ha,where,note,jvTime,vTime)` makes a JV + Varsity game; `bye(date)` makes a BYE. Default district times: JV 4:45 PM, Varsity 6:30 PM; scrimmages and tournaments use their printed times. Home venue is `HOME` ("Warrior Bowl").
- `MEETINGS`: first Wednesday of each listed month, 6:30–7:30 PM, online only (Google Meet). December is intentionally skipped. To move one meeting, add it to `MEETING_MOVES` ("original date":["new date","note","start","end"]; times optional). `MEETING_MEET` is the recurring Google Meet link shown on every meeting.
- `RESULTS`: `"YYYY-MM-DD|varsity":"us-them"`. Scrimmages (title contains "Scrimmage") are listed but not counted. District = Home/Away non-scrimmage games from Jan 22 to Mar 9, 2027.
- `ROSTER`: `{varsity:[{num,name,pos,grad,cap}], jv:[...]}` (`cap: true` marks a captain). Minors: post only number, name, position and graduation year.
- `SPONSORS`: `{name, tier:"warrior"|"orange"|"white", url, logo, slogan, bg}` (`bg` is optional, e.g. "#000" for a white-on-black logo). Warrior and Orange get logo, link and the weekly Featured Partner spotlight; Warrior also appears in the band right under the header (`#warrior-band`); White is listed by name and slogan, with a small logo if one is given; it links only if `url` is set. A Warrior or Orange sponsor with no `url` shows with no link at all (never the Cheddar Up page).
- `TIERS`: sponsor levels and perks. Must match the Cheddar Up sponsorship page.
- Season-specific links: the Cheddar Up dues link (Support section), the sponsorship links (`SPONSOR_PAY_URL` = the Cheddar Up business sponsorship page, used ONLY inside the Sponsors section: tier cards and "Your logo here" tiles, with the `.tiers-note` telling parents to pay dues elsewhere; `SPONSOR_URL` = a mailto to the board email, used everywhere else, e.g. the Support "Become a Sponsor" card, so parents don’t pay on the sponsor page by mistake) and the SignUpGenius links (`#signups`) are for 2026–27 only. Each new season they get new links; ask the user for them rather than reusing old ones.
- `SPOTLIGHT_PINS`: `{"<Monday YYYY-MM-DD>":"Sponsor Name"}` to pin a sponsor to a week.
- `MAPQ`: venue name → Google Maps search text.
- Page order: hero, Warrior band, orange "Team families" notice, quick-action strip (`.quick`: Pay booster dues → Cheddar Up dues link, Volunteer → `#signups`, Join Stack Team App → `#team-app`), Schedule, Featured Partner spotlight, Support the Team (`#support`), Results, Rosters, Sponsors, Board, footer (Instagram and X links live in the footer `.socials`, not as cards).
- Top menu: Schedule, Volunteer (`#signups`), Results, Rosters, Sponsors, Board, plus the orange "Pay dues" button (`.nav-cta`, Cheddar Up dues link). Below 960px it collapses into the Menu button.
- Schedule: phones/tablets (≤860px) get a List | Calendar toggle (`#sched[data-view]`, list by default); desktop shows both side by side. The "Coming up" list shows 6 items with a Show more button, and with the All team filter same-day JV + Varsity games (same title, home/away and place) merge into one "V + JV" card (`mergePairs`). EVENTS data itself stays one entry per team.
- Support section (`<section id="support">`), in this order: volunteer sign-ups (`<div class="signups" id="signups">`), the link cards (Pay Dues & Fees, Stack Team App `#team-app`, Become a Sponsor, Reimbursement), then yard signs (`<div class="yardsign" id="yard-signs">`, sample image `photos/yard-sign-2026-27.jpg` and the dues link; replace both each season). Board: `<ul class="board-list">`.
- Volunteer sign-ups: only sign-ups with a real link go in the `<ul>` (order: Committees and Coaches’ Meals, then Varsity, then JV). Sign-ups still waiting on a link are named in the one-line `.su-coming` "Coming soon" note; when a link arrives, move it from that line into the list. Remove the note when it’s empty.
- The Cheddar Up dues link appears in four places: the Pay dues menu button, the quick-action strip, the Pay Dues card and the yard-sign button. Update all four each season.

## Rules
- Keep it accessible (WCAG 2.1 AA) and phone-friendly: alt text on every image, no auto-moving carousels, colors from the CSS tokens at the top of the style block, light and dark themes both working.
- Stack Team App is the source of truth for game times. Keep the orange "Team families" notice at the top of the page (under the Warrior sponsor band); the one under the schedule was removed on purpose.
- Never put the SignUpGenius committee access code, passwords or personal phone numbers on the site or in this repository (it’s public).
- Don’t add a card whose link is a placeholder (`href="#"`); leave it out until the real link exists.
- After editing, sanity-check the script (no syntax errors), then commit with a short plain-English message and push to `main`. Tell the user what changed in one or two sentences.
