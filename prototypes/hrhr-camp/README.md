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

## Round 10: portal links, Position Academy, Get Ahead, Recruit Mail

- **Portal links.** Each link opens one portal with the other tabs hidden: `#athlete-app`, `#parent-app`, `#trainer-app`, `#head-app`. HQ → *Links & name* has copy buttons, and lets the head trainer set the name the app uses (e.g. "Coach Thomas"). The head portal still checks `isOwner`. Anyone opening a link needs access to the artifact. The launch app gives each portal its own sign-in.
- **Position Academy** (athlete app → Train → Academy). Covers QB, RB, WR, TE, OL, DL, OLB, MLB, CB, SS, FS, K, P and ATH. Each position has:
  - what college coaches look for;
  - lessons on stance and alignment, footwork, technique and the player's job (+10 XP each);
  - rules to know, with a note that rules differ by level;
  - common mistakes;
  - linked Motion Lab drills;
  - a quiz that explains wrong answers;
  - a follow-along animated figure. New animations: three-point stance, two-point stance and kicking approach.
- **AI Coach** (`sample` capability). Sends no athlete name, only grade and position. It answers in plain words under 120 words, uses high-school rules, never diagnoses injuries, and falls back to the HR² playbook when AI isn't available.
- **Get Ahead** (Recruit tab). 4 steps per grade, 6th–12th: body, skill, school & mind, character. +15 XP each.
- **Recruit Mail** (HQ only):
  - 7 templates: intro, season, academic, new film, camp follow-up, testing & growth, thank-you.
  - Every position, in two voices: the head trainer, or the athlete.
  - 5 recipient roles (position coach, recruiting coordinator, GM / personnel, head coach, area recruiter), each with its own closing question.
  - Auto-filled from verified measurables, season totals, the last game, academics (respecting the athlete's share settings), the film link and a "what to watch" line for the position.
  - Copy, open in an email app, or log as sent (saved to `hq/maillog`).
  - Owner-only contact book (`hq/contacts`) with title, role, email, official source link and the month it was verified. Seeded with one verified example (Brian Nance, Texas Tech).
- **Not included:** an automatically updated directory of every FBS/FCS staff member. There's no reliable free source, and scraping athletics sites breaks their terms. Add contacts from official staff pages, or license a coach-contact data service for the launch app.

## Round 11: 3D training partner, 111-exercise library, auto-built sessions

- **3D training partner (Motion Lab demos).** Built with Three.js r128, loaded from cdnjs only when a demo opens. Every exercise drives the same rig as the 2D figure, so all 111 movements play in 3D.
  - **Anatomy:** 59 individual muscles (quads with three heads, hamstrings, adductors, calves with two heads, tibialis, three-head delts, biceps, triceps, forearms, pecs, six-pack, obliques, lats, traps, rhomboids, rotator cuff, spinal erectors, glutes, glute medius, hip flexors, neck).
  - **Muscle feedback:** working muscles glow gold and swell with effort through each rep; stretched muscles glow teal.
  - **Face:** nose, mouth, eyes, brow, ears and jaw.
  - **Controls:** drag to rotate, pinch or scroll to zoom, camera presets (3/4, side, front, back, top, spin). Tap a muscle to learn what it does and whether it's working, stretching or supporting in this move.
  - **Views:** *Athlete* (skin, shorts, shoes; sports top on the female figure), *Muscles* (red anatomy chart with fiber texture), *Classic* (the 2D figure).
  - **Customize** (saved on the device): male or female; four original builds (Power, Explosive, Long & lean, Sprinter); 6 skin tones; 10 hair styles (bald, buzz, fade, waves, afro, locs, braids, ponytail, bun, puffs); 7 hair colors; a partner name.
  - **Builds aren't real people.** They're original body types, not likenesses of real athletes.
  - **Fallback:** if WebGL or the library is unavailable, the page falls back to the 2D figure automatically.
- **2D figure upgrade** (thumbnails and fallback): tapered muscle bellies (quads, hamstrings, calves, biceps, deltoids, glutes, chest), a face profile with nose and chin, hair in the chosen style and color, and definition lines. Thumbnails now zoom to fit the figure.
- **Library grew from 56 to 111.**
  - 55 new exercises, each with its own animation, cues, dose, joints, equipment and target muscles.
  - New **Stretch** category: 16 stretches, from the seated hamstring and half-kneeling hip flexor stretches to thread the needle and downward dog.
  - Also new: lunges (forward, reverse, lateral), single-leg RDL, step-ups, kettlebell swings, carries, bear crawls, burpees, plyometrics (skaters, tuck jumps, pogo hops, split jumps, snap-downs, med ball slams), core work (hollow hold, V-ups, Russian twists, shoulder taps, Superman), sprint drills and shoulder prehab.
- **Auto-build a day** (HQ → Plans). Pick a focus (Speed, Strength, Power, Conditioning, Position, Recovery), a length (30, 45 or 60 minutes) and equipment (bodyweight + bands, or full gym). The app builds a warm-up → main work → prehab → core → cool-down stretch session into the plan. Edit it, then save.
- **Testing note:** the build sandbox can't reach cdnjs, so tests serve the same Three.js r128 file from npm.

## Round 12: HR² Hero look (green toon athlete)

- New default **HR² Hero** look for the 3D partner. It's an original character with green skin, a bald head, glowing white eyes, cel shading and ink outlines. He wears black joggers with a gold waistband and drawstrings, gold wristbands, and black sneakers with gold soles.
- Customize → **Look** switches between HR² Hero and Realistic. Hero mode has 3 green shades. Picking a hairstyle shows hair; the default is bald.
- Working muscles glow gold and stretching muscles glow teal. Leg muscles sit under the joggers in Hero mode; **Muscles** view shows the full anatomy.
- How it works: three.js MeshToonMaterial with a 4-step gradient. Outlines are inverted hulls drawn with a shader that keeps line width constant on screen. Tone mapping is turned off in Hero mode so colors stay clean.
- The Classic 2D figure and library thumbnails also use the green.
- Camp and showcase research is in progress: see `RESEARCH_NOTES.md`.

## Round 13: Mind Gym (sports-science brain training)

A new **Mind** tab in the athlete app. It has 8 football-specific brain games and 2 mental skills. Every game has 10 levels, and 80% accuracy unlocks the next one. Below 50%, a reteach tip appears with a suggestion to drop a level.

| Game | Trains | Football link |
|---|---|---|
| Coverage Read | Pattern recognition under a short look | Count the safeties, read corner depth. Cover 0–4, plus post-snap rotation from level 7 |
| Route Recall | Visual memory and chunking | Real concepts: Smash, Mesh, Flood, Drive, Dagger. Two-play scripts from level 7 |
| Read & React | Choice reaction and not biting on fakes | Gold arrow = break, red = pump fake. Head fakes from level 4 |
| Eyes Up | Peripheral vision | Read the middle number and find the open WR at the edge, with decoys |
| Progression Memory | Working memory span | Read order across 9 field zones. Reverse order from level 8 |
| Track the Receivers | Tracking several moving players | Follow 2–5 players among 8–11 |
| Snap Count | Get-off speed and false-start control | Tap on HIKE; a red HUT is a hard count |
| Audible | Ignoring distractions and switching rules | Follow the arrow or the word; the rule flips on "AUDIBLE!" |
| Reset Breath | Calming down | Box breathing or the calming sigh |
| Mental Reps | Visualization | First-person scripts for QB, WR/TE, RB, DB and other positions |

- **Mind Rating** (0–100) comes from 4 pillars: React, Memory, Field vision and Composure. Each pillar uses the best of the last 5 sessions per game. There is also a mind streak and a "today's mind workout" picked by position (about 6 minutes).
- **Pre-snap routine** and **Confidence bank** (one saved win a day) are also on the tab.
- Data lives in the athlete doc (`app/<id>.mind`). Each session earns +10 XP. There are new badges (Mind Gym, Field General). The head trainer sees the Mind Rating, pillars and levels in the athlete sheet. The Today screen has a Mind Gym card.
- An in-app science card states the evidence and its honest limits. Main sources: Mann 2007, Vestberg 2012, Faubert 2013, Simons 2016 and Mah 2011.

## Round 14: Smooth HR² Hero figure + 296-exercise database

**Smooth figure**
- The Hero is now one smooth, tight-built body in a darker green. There are no separate 3D muscle shapes, no bulging eyes and no outlines.
- The torso is a single sculpted shape (superellipse rings on a Catmull-Rom profile). It breathes slightly while idle.
- The eyes are flat glowing marks on the face.
- Working muscles **light up as a soft glow on the skin** instead of sticking out: gold while working, teal while stretching, white when you tap a muscle. Only the top 3 muscle groups for each exercise glow. This is done in a shader using capsule-distance falloff.
- Motion: patterns with 3 or more keyframes now flow through each frame (Catmull-Rom blended with ease), so lifts and jumps look less robotic.

**Exercise database**
- The library grew from 111 to **296 exercises**. The new ones cover:
  - Barbell: bench, squat, front squat, deadlift, sumo, RDL, rows, overhead press.
  - Olympic lifts: clean, snatch, jerk, thrusters.
  - Machines: leg press, leg extension and leg curl, lat pulldown, cable row, pec deck, hack squat, calf machines.
  - Cables, dips, pull-up variants, arms and core, plus more stretches.
- New equipment options: **Barbell & plates** and **Gym machines**.
- 40 new 3D movement patterns and gym props: barbell with plates, back/front rack, flat and incline bench, seat, back pad, leg-press sled, dip bars, lat-pulldown bar, ab wheel, hyperextension bench, hip-thrust bench and rear-foot bench.
- Motion Lab has search, a **Body** filter (Chest, Back, Shoulders, Arms, Legs, Glutes, Core), and a live count.
- About sources: exercise *names* are standard, common movements. Every description, cue, "what you'll feel" and "why it matters" line was written fresh by HR². Nothing was copied from JEFIT or any other app's database, because that text is copyrighted.

## Round 15: Friendly, expressive face

- The head is one smooth sculpted shape (cranium, cheekbones, tapered jaw, soft chin). Nothing pokes out: the old 3D eyes, nose and lips are gone.
- The face is **drawn** onto the head on a live canvas texture:
  - Almond eyes with white sclera, gold irises, pupils, catchlights, lids, creases and lashes.
  - Thick brows, a shaded nose with nostrils, and lips with corners, a lower lip and teeth.
- **Expressions follow the workout:**
  - calm (slight smile) at rest
  - focus during reps
  - effort (furrowed brows, gritted teeth) at peak effort
  - happy (big smile) when flexing
  - breathe (soft, half-closed eyes) on stretches
- The face blinks every few seconds and the eyes drift naturally.
- Other changes:
  - New **Face** camera button for a close-up.
  - The head is slightly larger and the neck thicker, so the proportions read as athletic.
  - Soft muscle definition is painted on the torso (chest, abs, obliques, spine, shoulder blades) as shading only.

## Round 16: Front doors + HQ Data room (analytics)

Theme borrowed from the coach's film-room science portals (layout and feel only; no units or TEKS), recoloured in HR² black, gold and white.

- **`#portals` front door.** Animated gold turf canvas (static under reduced motion), glass clock chip, light/dark toggle, live counts (no hard-coded claims) and a tabbed panel: **Athlete** (`#app`), **Family** (`#family`, own sign-in), **Camp** (`#parent`, plus camp coach and camper card) and **Coach HQ** (`#head`). Default landing is unchanged so existing links keep working.
- **HQ › Analytics.** Time frame (7 / 30 / 90 days, season since Aug 1, all time), grade filter, single-athlete filter, "organize by" grade level, class, training group, program or position.
  - KPI tiles: workouts (with change vs the previous period), completion, active athletes, verified tests, profile completeness.
  - Line chart: workouts, completion % or active athletes per day/week.
  - Bar chart: compare the chosen groups by completion, workouts per athlete or profile %.
  - Donut: program mix, position mix (top 3 + Other), weekly status vs plan, or today's camp session.
  - Per-athlete testing line (40, shuttle, vertical, broad, bench, squat, weight) with change since first test.
  - Roster grouped by the chosen dimension, sortable, rows open the athlete, CSV download.
  - Every chart: hover/keyboard tooltip, Table view, one axis, validated 4-colour palette (separate dark and light steps).
- Demo data now carries ~20 weeks of fictional workout history and monthly testing so time frames have something to show (separate RNG, existing demo values unchanged).
- Head coach name defaults to **Coach Thomas** (still editable in Links & name).
- Test: `scratchpad/an.cjs` (portals + analytics, 390px and 1280px, dark and light).

## Round 17: The Climb (athlete + family progress room)

- **The Climb.** On the Progress tab in the athlete app and the Family portal. A night-to-dawn mountain with a switchback trail; the climber animates to today's **climb score** (0–100), gold dots mark the end of each month this season, and camps B–4 light up as they're reached. The **summit only lights up with a real college offer** (a target at Offer or Committed). The goal is editable: full-ride (default), athletic scholarship, academic scholarship + play, roster spot, or a custom goal.
  - Score = training on plan (30, last 28 days) + physical gains since first test (25) + Mind Gym rating (15, last 28 days) + daily missions (10) + recruiting (20: profile + furthest college stage, counted at today's level). Capped at 92 until an offer.
- **Body charts** (Strength: bench, squat, power clean · Speed: 40, shuttle · Power: vertical, broad): diverging bar of change since first test (gold better, orange worse), line of every test, donut of improved / held / dropped across every retest. Power Clean added to the measurements.
- **Mind charts:** Mind Gym weekly rating line, rating by skill bar, session mix donut · Daily habits: workouts per week vs plan, move/fuel/grind days, mission-day donut · Character: weekly 1–5 rating line and latest trait bar, plus a weekly rating form (parent or self) for respect, persistence, ambition, discipline, camaraderie and integrity.
- **Family Today:** "A few things you need to know" (data-driven, each with a "say it" line) and the **Parent playbook** (be direct, be stern, be encouraging, push; character pillars; a clear line on pain and burnout).
- Demo data adds fictional Mind Gym history, weekly character ratings and older daily missions (separate RNGs).
- Test: `scratchpad/climb.cjs`.

## Round 18: HQ Data log

- New HQ section **Data log**: one row per athlete action (workout, test, Mind Gym session, daily mission, character rating) in the same column shape as a portal activity sheet: `time · coach · group · athlete · number · type · category · detail · entered_by`.
- Filters: today / 7 / 30 / 90 days, type, group, athlete. KPIs (entries, active athletes, parent-entered, last entry), activity-over-time line, entries-by-type bar, paged table (rows open the athlete).
- **Copy for Sheets** (tab-separated, paste into A1) and **Download CSV**.
- Built from the shape of the coach's science-portal log export only; no rows or student information from it were used.
- Test: `scratchpad/lg.cjs`.

## Round 19: Three separate portals

The top menu is now **Portals · Camp · Performance App · HQ**. Old links (`#coach`, `#parent`, `#athlete`, `#family`) still work.

1. **Camp portal (`#camp`)**: its own accounts, separate from the app.
   - Parents create an account with a camper code (`CAMP-<number>-<id>`, listed per camp in HQ), add more campers, and set a 4-digit camper PIN.
   - Campers sign in with their camp code + PIN and see only their own card.
   - Parent tabs: Progress (the full camp report), Sessions (every one of the camp's 8 or 12 sessions with status and shout-outs), Camper view, Message coach, Account.
   - The camps set up in HQ are listed on the sign-in screen.
2. **Sports Performance App (`#app`)**: one sign-in for both.
   - Athletes use their athlete code and create a password the first time.
   - Parents use the family account and continue to the parent view (`#family`).
   - The head coach sees a "Coach preview" with the demo switcher, plus a button to view the sign-in screen.
3. **Head coach HQ (`#head`)**
   - **Camps**: every camp and group session with session progress, rating status, average overall, portal codes, and an "Add a camp or group session" form (8 or 12 sessions; type camp or QB/WR/RB/DB/LB/line group; ages).
   - **App athletes**: climb score and monthly change, workouts vs plan, Mind rating, character, open parent requests. Sort by climb, needs attention or grade.
   - **Parent voice**: requests and feedback from both portals (Request / Question / Feedback / Concern), reply (families see it in their portal), mark handled; plus this week's family check-ins.
- 12-session programs use their own session plan (`SESS12`); every 8-session assumption in the camp engine now reads the camp's session count.
- Limits (prototype): camp, athlete and family accounts are stored on the device that created them. Parent requests use the existing shared `app` collection, so anyone with access to the page could read them. Before real families use it, move accounts to a real sign-in and give requests owner-only read rules.
- Test: `scratchpad/portals3.cjs`.

## Round 20: Mind Gym grows to 50 games and adds a recruiter Mind Profile

- **40 new games, 10 per pillar**, each with what / how / why / coach's tip, 10 levels, and an 80% bar to unlock the next level. They run on 7 shared engines (choice trials, span, timing, vigilance, hold-and-release, pursuit tracking, trail scan) in `chunkX`, so ratings, levels, streaks, charts, the HQ Data log and the Climb pick them up automatically.
  - **React**: Lights Out (PVT vigilance), Green Light Red Light (go/no-go), Whistle Stop (adaptive stop-signal), Crowd Noise (flanker), Color Clash (Stroop), Switch It (task switching), First Step (4-choice with reversal), Sort It (rule mapping), Rule Flip (unannounced reversal), Beat the Ball (coincidence timing).
  - **Memory**: Pattern Flash, Play Call Digits (forward span), Rewind (backward span), Number Back (1/2/3-back), What Changed? (change detection), Sideline Signals (paired associates), Locker Room List (recognition), Running Tally (updating), Audible Chain (route sequence), Where Was He? (spatial).
  - **Field vision**: Odd One Out, Blink Spot (RSVP / attentional blink), Find the T (search), Ball Flight (occlusion), Flip the Play (mental rotation), Count the Box (subitizing), Leverage Read (numerosity), Dot Drift (coherent motion), Look Away (antisaccade), Scan Order (trail making A/B).
  - **Composure**: Two-Minute Drill (math vs clock), Hostile Crowd (Stroop + taunts), Next Play (post-setback accuracy), Quiet Eye (hold and release), Lock On (pursuit under distraction), Six Breaths (slow-breathing skill), Flip the Script (self-talk choices for sport, school and life), Mental Rep: Any Arena (game, test, tryout or speech), Gold Count (sustained attention), Pressure Kick (calm vs clutch timing).
- 16 games use football pictures (Football IQ). The other 34 are general brain builders. The Mind tab has filter chips (All, each pillar, Football IQ, Brain builders) and shows 4 per pillar with a "See all" button.
- **Mind Profile on the recruiting profile** (preview and "Copy profile for a coach email"): Mind Rating, Football IQ vs Brain processing, the four pillars, rank among HR² athletes only, training days, improvement, levels unlocked, top strengths, and a plain disclaimer. Athletes can turn it off under "What coaches can see" (`share.mind`).
- Honesty rules: no national norms or percentiles are claimed. Scores are labeled as training data, not a medical, clinical or selection test. Football IQ is listed first because research finds sport-specific decision tasks separate skill levels better than general cognitive tests (Kalén et al. 2021 meta-analysis; Scharfen & Memmert 2019).
- Demo history for the new games uses its own RNG, so earlier demo charts do not shift.
- Test: `scratchpad/mindx.cjs` plays all 40 games at 390px and checks filters, recruiter card, email text, the share toggle and the Data log. `mind.cjs` now expects 16 cards.

## Round 21: Home 2.0, sub-tabs, first-time guides, 7-a-day limit

- **New Home tab** (bottom bar now says Home) for athletes and parents:
  - **Hero**: a digital field background (perspective grid, network lines, scan light). It shows name, number, level, dream school, and three rings: Climb, Mind, and Today `n/7`. Below that sit streak, workouts this week, profile %, and a Scripture / Legends toggle using the existing KJV verses and sourced athlete quotes. "Mark read" checks off the Fuel mission.
  - **3 daily challenges**: one body, one position-based mind game, and one bonus. Body challenges use big tap buttons (−, +1, +5, quick picks near your best), a 60-second timer, a stopwatch, or "I did it". No typing.
  - **Feedback after every activity** (body challenges, workouts and mind games). It gives a score ring, a personal-best or "beat your best" message, a coaching cue, a chart of the last tries, today's count, and Retry.
  - **Tabs instead of scrolling**: To-do, Coming up (next 7 days plus later school dates) and Stats. Stats has a 14-day line chart (Mind or Climb), a 7-day bar chart of first tries vs retries, and today's attempts with Retry buttons. Parents get a 4th tab, **Parent tips**, with check-ins, life-context chips, conversation guides, things to know and the playbook.
- **Sub-tabs** so each screen shows one thing:
  - Mind: Play / Scores / Tools / Science.
  - Progress: Climb / Body / Mind / Level.
  - Recruit: Profile / Film / Schools / Roadmap / Share.
- **First-time guides**: a spotlight tour on Home (athlete and parent), Train, Mind, Progress, Recruit, Fuel and HQ. Each runs once per device and replays from the "?" button. Esc or Skip closes it.
- **Daily limit**: free accounts get 7 activities a day, counting workouts, challenges, mind games and retries. Change `FREE_MAX` to adjust. Pro accounts are unlimited. HQ turns Pro on per athlete (HQ → App athletes). Athletes and parents can tap "Ask Coach about Pro", which lands in HQ Parent voice.
- **HQ hero**: active today, average Climb, open requests, activities today, Pro accounts and the next event.
- Prototype limits: Pro is a flag only, with no payment. The limit is enforced on the device, so the launch version must enforce it on the server. Guides remember "seen" per device.
- Tests: `scratchpad/home2.cjs` (new). The older suites were updated for sub-tabs and the feedback sheet. Sub-tab state now lives in `state.pt`, so picking a chart category no longer resets the tab.

## Round 22: Forest-green titles, Team community, family friends, messages, parent feedback

- **Forest green for important titles**: card section titles get forest green with a small green bar, and eyebrows (small labels above titles) and step circles are green too. Text uses `#4CB86A` in dark mode (7.5:1 on cards) and `#1E6B35` in light mode (6.5:1). The recruiter card keeps its own colors.
- **Team tab** (7th tab in the app bar; Community tab in the family portal):
  - **Feed**: posts are Win, Growth, Evolution, Setback, Testimonial, Photo or Concern. People can Encourage 💪, comment, or report ⚑. "Top" ranks positive and impactful posts first. The score adds post type, positive and growth words, encouragements and positive comments, and a coach bonus. It subtracts negative words, reports and age. Concerns sink. Setbacks rise when people rally around them. The coach can pin posts to the top. Comments are sorted positive-first.
  - **Messages**: parents can message any parent or the coach without being friends. Athletes can message the coach only. There is an unread badge on the Team tab.
  - **Families** (parents): add a family friend, accept requests, or message.
  - **Feedback** (parents): 3 taps (topic, how it feels, what you need) plus a message. The tone is Praise, Good comment, Moment of growth, Frustration / concern or Bad comment, either picked by the parent or auto-detected from keywords. The parent sees status and the coach's reply under "Your notes".
- **HQ → Feedback**: tone bars that work as filters, a topic filter, and Open / Done / All. Urgent, "call me" and "need an answer" notes sort first. The coach can reply inline, mark seen or mark done. 5 sample notes are labeled Sample and can be hidden.
- **HQ → Community**: a review queue for athlete photo posts and reported posts, the full feed with Pin / Hide / Approve, and the coach's messages.
- **Safety**: profanity and contact info (phone, email, street address) are blocked in public posts. Athlete photo posts wait for coach approval. Two reports hide a post until the coach reviews it. Community guidelines are shown in the feed. Only parents appear in Families.
- Storage: `app/post-`, `cm-`, `ch-`, `pm-`, `rp-`, `fr-`, `dm-`, `fb-` and `fbst-` docs in the existing shared `app` collection. No capability change was needed.
- Prototype limits (GAP): anyone with the page link can read the shared store, so messages are not truly private. Moderation docs are not owner-locked. Tone detection is a keyword list, not AI. The launch version needs real accounts, server-side access rules and a moderation backend.
- Test: `scratchpad/team.cjs` covers the feed order, encourage, comments, contact block, held photo, messages, friends, unread badge, feedback with auto tone, HQ filters, reply, approve and pin, the guide, and forest green in both themes.

## Round 23: Living background behind every portal + matching section accents

- **One animated background layer** (`#hrbg`) sits fixed behind Portals, Camp, Performance App, HQ and the Family portal. It uses the same look as the Home hero: a perspective field grid that slowly drifts, a gold constellation of network nodes that twinkle, a scan light sweeping down, rising gold particles and soft gold, blue and forest glows. Dark mode is deep forest black. Light mode is cream with faint green lines. Content sits above it (`z-index:1`). The header and demo bar are slightly see-through and blurred, so the motion shows behind them.
- **Section accents** are the same design language at low strength. They rotate in a 4-card pattern, so neighboring sections differ:
  1. Field-grid corner (top right) with a gold-to-green underline.
  2. Node network (bottom right) with a green top line and a green outline.
  3. Field-grid corner (bottom left) with an underline on the right.
  4. Node network (top left) with a gold edge line and a gold outline.

  They apply to every `.card` and HQ `.tile` in every tab. Cards nested inside cards stay plain. Section tab bars get a green-to-gold underline. Special cards (heroes, feedback items, pinned posts) keep their own styling, because the accent rules have zero specificity.
- Performance and accessibility: only transform and opacity animate. `prefers-reduced-motion` stops all background motion and hides the particles. The art is under 40% opacity, so text contrast is unchanged. The art is inline SVG data (no downloads).
- Test: `bg.cjs` (scratchpad) covers all 5 portals in dark and light at 390px, the layer order, that the background animates, that the accents render, that guides and sheets still sit on top, and reduced motion. The earlier test scripts lived in the previous session's scratchpad and were not carried over.

## Round 24: Bold labels everywhere + guides corrected

- **Bold "Label:" text across all portals.** One small routine (`lblNode` / `lblScan`) bolds any label that starts a sentence and ends in a colon: "**Train:** workouts", "**Gold GO:** tap fast", "**Targeting:** …", "**For families:** …". It covers guides, game instructions, drills, rules and portal descriptions, including content added later, because a MutationObserver scans only newly added nodes and never re-scans the whole page.
  - People's own words are never changed: posts, comments, messages, feedback notes, form fields and dropdown options.
  - Labels are up to 4 words starting with a capital letter, so times like 10:30 are never touched.
- **Every guide rewritten** in the same "**Tab:** what it does" format, matching the current tab names:
  - **Home guide:** now includes **Home** and **Team** in the main-tabs step.
  - **Train guide:** adds **My equipment**.
  - **Fuel guide:** adds **HR² words**, **Listen** and **Saved**.
  - **Team guide:** explains **Families** and **Feedback** (parents only).
  - **HQ guide:** now lists **Community** and **Feedback**.
- Test: `lbl.cjs` (scratchpad) covers the main-tabs step (all 7 bold), game instructions, posts left as written, the HQ guide, and no JS errors.
