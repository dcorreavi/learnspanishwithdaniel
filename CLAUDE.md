# learnspanishwithdaniel website

The public website for my business, Español Simple: Spanish lessons for Russian speakers. Live at https://espanolsimple.online.

## About me (the owner)

I'm not a programmer. Explain changes in plain language, and tell me in a sentence or two what changed and how to see it. Before anything big or hard to undo, tell me the plan and wait for my OK.

## What's here

- `index.html`: the landing page. It includes the game teaser, the reviews and the booking links.
- `live-lessons/index.html`: the page for one-to-one lessons with Daniel, built on the landing page's design (same CSS, sections and EN/RU switch). Its main call to action is the free consultation (`/book/`, opened in a panel). The lesson pack prices on it must match the student area (`~/dev/lms/config.js`, `prices.oneToOne`): change both together. The landing page links to it from the footer.
- `level-test/index.html`: the page behind "Level test" in the landing page's menu. The visitor picks one of the three free tests: the full test, the Palabra word game or the speaking check.
- `placement-game/index.html`: Palabra, the placement game. It ends with an email gate, then shows the player's level.
- `book/index.html`: the booking page for the free 20-minute consultation (it replaces Calendly). The landing page opens it in a panel; the games link to it. It calls the `booking` Supabase function in the student-area repo (`~/dev/lms`), which reads Daniel's Google Calendar, creates the event with a Google Meet link and sends the emails. Links in the confirmation email (`?b=…&t=…`) open the same page to reschedule or cancel.
- `speaking-club/index.html`: the weekly speaking club (a free group call on Jitsi Meet, Thursdays 19:00 Madrid time), built from Daniel's design. It lists the coming dates with places left, topic and level, signs people up (name + email) and handles the cancel link from the emails. The data comes from the same `booking` function as `/book/` (contract: `~/dev/lms/supabase/functions/booking/CLUB_API.md`); Daniel sets topics, levels and rules in the student area's editor.
- `speaking/index.html`: the speaking check. Spin a topic, answer aloud for up to a minute, then get a level and corrections. It calls a Cloudflare Worker that lives in its own repo, `~/dev/speaking-worker`, which holds the OpenAI key and the daily limits.
- `placement-test/index.html`: the full placement test (about 10 minutes). Grammar (adaptive blocks of 3 questions per level, starting at A2) sets a starting level; reading and listening then show texts and clips around it, and are scored in the page. Writing and the speaking recording go to the same speaking worker (route `/placement`), which assesses both in one call. It ends with an email gate (Brevo fields `PLACEMENT_TEST_LEVEL` and `PLACEMENT_TEST_PROFILE`), then a level per skill, an overall level and a recommended format. The listening clips in `placement-test/audio/` were made with ElevenLabs native voices; their scripts are in the page (`LISTENING`), so any change to a script means remaking that clip.
- Shared files at the root: favicons, `social-preview.jpg` (the link preview image) and `avatars/` (the reviewers' photos).

Every page is a single self-contained HTML file with its CSS and JS inline, and there is no build step. Keep it that way unless there's a clear reason not to.

## Content and language

The site and both games are in English and Russian, with Spanish words as the learning content. English is the default; browsers set to Russian, Ukrainian, Belarusian or Kazakh get Russian, and an EN/RU switch saves the visitor's choice in `localStorage` (`lang`), shared by all pages. The Russian text stays in the HTML. On the landing page the English sits in the `I18N_EN` dictionary (keys in `data-i18n` attributes); in the games each string is written as `EN?'English':'Russian'`. Any new copy needs both languages, matching the tone of the existing text.

The speaking check sends `lang` to the worker, which answers in that language.

## Services the pages use

- **Brevo** collects the email from the placement game's gate. It is sent the same way Brevo's own form sends it.
- **Booking**: our own `/book/` page (Google Calendar + Google Meet, through the student area's Supabase). Calendly stays only as the fallback link on that page while it's phased out.
- **Google Analytics (gtag)** and the **VK pixel** (`top-fwz1.mail.ru`) handle analytics. If you add or rename a tracked event, tell me so I can update my ad campaigns.

## Publishing

GitHub Pages publishes `main` to the domain in `CNAME`. Anything committed to `main` is public, so:
- Never commit secrets, drafts or marketing material that isn't meant to be on the site.
- Make changes on a branch, preview them, then open a pull request. Merging it publishes the change.

Preview locally with the `static` launch config (`.claude/launch.json`), which serves the folder at http://localhost:8765.

## What belongs in this repo

Only static pages served on this domain: the site, small games like the placement game, and a blog later on. Anything that needs a server, secret API keys or lots of art gets its own repo. For example, the situations game lives in `~/dev/situations-game`.
