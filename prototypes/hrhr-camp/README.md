# HR² Summer Camp Tracker (prototype)

A clickable prototype for High Risk High Reward (HR²) Sports Performance & Fitness summer camp
(Prosper Rec Center + Plano Oak Point Rec Center, 2 days a week for 4 weeks, ages 8–11, boys and girls).
It is a separate product from FlagFinder and shares no code or data with it.

Open `index.html` in a browser.

## Brand
Taken from hrx2performance.com: black sections, gold accents (#D4C618, #C7B426, #E6DB49), bronze #B47D2C,
Audiowide headlines and Poppins text. The logo can be uploaded in Coach → Brand (the site's logo is on a CDN this build sandbox cannot reach).

## Portals
- **Head** (`#head`): private to the artifact owner (the head instructor). Trainers do not see the tab, and `#head` shows "This portal is private" to anyone else. Four tabs:
  - *Today*: shared camp timer, live feed of trainer entries, trainer status, messages to trainers with read receipts, athlete board.
  - *Players*: search by number, name, position, pod or parent. Each player opens a profile: edit player info (number, name, positions, pod, division, age, site), private parent contact, your inputs (camp goal, note for parents, private diagnosis), on-field flags and focus messages, rate them yourself, diagnosis, and previews of their pre- and post-session emails. Add or import athletes.
  - *Parent emails*: pre-session (theme, the kid's focus today, how to help, arrival and what to bring) and post-session (shout-out, strength, work-on with home drill, tests, your note, goal, mission, Fall 2027 outlook) emails, personal to each family. Add a message for every family, select families, open in the email app, copy, copy all addresses, download a mail-merge CSV, mark as sent (post-session also unlocks the update in the parent portal). Email history.
  - *Settings*: pods and trainers, who sees what, parent portal status, brand and logo, clear live data.
- **Coach** (`#coach`, opens first). Boys | Girls tabs, then site and session.
  - *Home*: synced timer (also pinned to the bottom of the screen), messages from the head instructor (phone buzzes, "Got it" sends a read receipt), My pod with flags, latest updates from all trainers.
  - *Rate today*: 3 focus categories per session; the other 12 carry over. Each card reads "#7 Mason T. QB".
    "Save · next" moves through the roster. *By station* rates the whole group on one category.
  - *Roster*: read-only roster (number, name, positions, pod, age). No parent contacts.
- **Parent** (`#parent`): grade ring, latest update, growth plan, **Fall 2027 season outlook** (readiness level, readiness by area,
  position fit, August targets, 6-week summer plan for Jul 5–Aug 15), 4 pillar grades, full 15-category breakdown (Now → Next), tests, trend.
- **Athlete** (`#athlete`): number, level/XP, kid-friendly plan, personal bests, badges, road to fall.

## The 15 categories (rated 1–5 with a written description per level)
- Mindset: Compete Level, Mental Toughness, Focus & Discipline, Confidence, Drive & Love of the Game
- Character: Coachability, Teammate, Leadership, Work Ethic, Respect & Sportsmanship
- Football Skills: Stance & Start, Footwork & Change of Direction, Ball Skills, Football IQ, Position Technique

Plus 4 measured tests: 20-yard dash, 5-10-5 shuttle, broad jump, push-ups in 30 s (age-band benchmarks, same for boys and girls at 8–11).

## Scoring
- Rating → 100-point scale: `44 + 10.8 × rating`. Category score = average of the last two sessions.
- Tests: age-band floor = 55, elite = 98. Benchmarks are starting estimates to recalibrate with real camp data.
- Overall = equal parts Athletic, Mindset, Character, Football Skills.
- Fall 2027 readiness: Fall-ready 88+, On track 78+, Developing 68+, Foundation below that.

## Live sync
The page uses the artifact's shared database: timer, messages, read receipts, flags, head notes, ratings, sent status, feed and added athletes sync to every device that has the page open. Storage rules: `hq/` (parent contacts, head notes and goals, email log) is readable and writable by the owner only; Editors and trainers get nothing. Timer, flags, messages, player info and sent status are writable by the owner only. Contributors (trainers) write ratings, feed and read receipts. Without the database (local file, preview) everything runs on one device, and tabs on that device stay in sync.

## Identifying kids
Every athlete has a pod (pinnie color: Red, Blue, Green, White) run by one trainer, plus jersey number, name and preferred position.

## Limits
- Demo data only (fictional athletes and families). Base demo ratings live in each browser; new ratings sync live. "Send" does not deliver messages yet.
- No body-type rating. Position fit uses tests and ratings only.
- Real use needs a backend, family and coach logins, parental consent, and a text/email service.
  Store jersey number, first name + last initial, division, age group, position and one parent contact. Never birthdates.

## HR² platform (HQ + athlete app)
- **Head → HQ** (owner only): a home screen with tiles for Camps, Personal training, Group training, Recruiting and Workout plans; today's verse and quote; a composer that sends to all athletes, one group or one athlete's app; and live athlete activity.
  - *Personal* / *Groups*: client cards (plan, workouts this week, recruiting-profile ring). A client profile has plan assignment, testing with Verify / Save as verified, a recruiter evaluation, a message to the athlete and private notes. Groups have a group plan and a group message.
  - *Recruiting*: filter by class year; GPA, 40, profile %, school list; a one-page **Recruiter view** with a "copy for an email" button.
  - *Plans*: plan builder (name, weeks, level, progression note, days, add/remove exercises, save) and a 26-exercise library (what, how, cues, why).
- **App** (`#app`, athlete or parent mode): **Today** (fuel, Coach Niko's messages, today's workout, profile ring, next roadmap step, reminders) · **Train** (assigned plan, library) · **Progress** (9 measurables with trend lines and a verified or self-reported label, result logging, workout history) · **Recruit** (athletic, academics, film & stats, character and contacts; target schools with status; 9th–12th-grade college roadmap linking to official NCAA, College Board and FAFSA sites) · **Fuel** (KJV scripture, sourced quotes from legends, HR² words for real moments, themes, favorites, reminders).
- Quotes carry their documented source (commercial, book, speech, epitaph); unclear origins are labeled "attributed". Scripture is the King James Version (public domain).
- Storage rules: inbox, evaluations, plans and assignments are owner-write; app data (`app/`) is written by athletes and parents.

## Path to the real app
This prototype keeps every athlete's data readable by anyone with page access, so use fictional athletes only. The live version needs: per-family accounts (athlete + parent) with each athlete's data private to that family and HR²; parental consent (COPPA under 13); the athlete choosing what a recruiter link shows; push notifications (installable PWA or native app); email/text sending from the HR² domain; and payments and licensing for other trainers.

## Motion Lab, calendar and recruiting upgrades
- **Motion Lab:** 53 exercises (speed, agility, power, strength, core, prehab, mobility, conditioning, position work) covering bodyweight, mini bands at the ankles or knees, long bands, dumbbells, kettlebell, med ball, cable, pull-up bar, bench, box, sled and trap bar. Each has an animated figure (male or female, side or front view) that loops the movement with a coaching cue for each phase and glows on the target muscles. It also lists "feel it here", the joints it trains (knees, hips, ankles, shoulders, elbows, neck, core, back), equipment and a no-equipment swap. Filter by category, by joint or by "what I can do".
- **My equipment:** athletes check off what they have. Plans swap exercises automatically, and Coach Niko sees the list (plus missed workouts this month) on the client profile.
- **Calendar:** month view with planned, done and missed workouts; HR² events (HQ → Calendar, plus camp sessions added automatically); personal camps, showcases and games; school dates; and a month-by-month "what to do now" guide filtered by grade.
- **Roadmap:** now starts in 6th grade (middle-school steps plus 9th–12th).
- **Recruiting:** up to 3 profile photos (made smaller on the device), film cards for each season with an HR² thumbnail, an intended-major typeahead (about 130 majors), and a school directory typeahead (every FBS and FCS program plus regional D2, D3, NAIA and JUCO; 304 schools; division auto-fills). Each school has a coach-contact planner by position (position coach, area recruiter, recruiting coordinator, head coach), a link to the official staff directory, a ready intro email, and "emailed" tracking. A photo switch sits under "What coaches can see".
- **Not included:** daily-updated coach emails for every program. No reliable free source exists, and scraping staff pages breaks those sites' terms. A licensed coach-contact data service is the right add for the launch version. Preview images from Hudl and YouTube can't load in this page.

## Family accounts, parent coaching, game log, Live Growth
- **Family tab (`#family`)**: sign-up and sign-in built for password managers (`autocomplete` username / current-password / new-password) with "Keep me signed in on this device". Plans cover 1, 2, 5 or 10 athletes, priced as first athlete plus each additional (example prices; the head sets real ones in HQ → Settings). Athletes are added with the family code shown on each client profile (e.g. HR2-12-28). Families see only their own athletes and no head-instructor content.
  - **Preview security**: accounts are stored on this device only; passwords are salted and SHA-256 hashed, never stored as typed. The launch version needs server sign-in (FlagFinder already uses Better Auth), password reset, passkeys, payments and push notifications.
- **Parent nudges**: missed yesterday, missed several, no training in 3+ days, game stats due, coach messages, upcoming events, low profile completeness, and celebrations. Each has a "How to talk about it" guide (body, mind, ask, try saying, plan, avoid, spirit). Guides adapt to the family's goals (dream school, "why") and to "What's going on this week" (exams, soreness, illness, confidence, playing time, coach conflict, social, busy week, burnout, fired up). They include a not-medical-advice note.
- **Game log**: position-specific stats (QB, RB, WR, TE, OL, DL, LB, DB, flag C and Rusher), season totals, and checks that completions ≤ attempts and the score matches the result. Shown on the recruiter view and in the copied profile.
- **Urgent stats reminder**: after a Game event, or on fall weekends with no game logged, the athlete gets an urgent banner, a three-tone chime and a strong vibration pattern (sound plays after the first tap, as browsers require).
- **HQ → Live Growth**: publish per athlete. The college view shows verified-vs-self-reported testing charts over time, workouts per week (8 weeks), the last game and season totals, film, evaluation, academics, a coach growth note, and "Copy update for coaches". In the launch version, each athlete gets a private link a coach can open without logging in.
