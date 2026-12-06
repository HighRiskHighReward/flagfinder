# HR² app: persona walkthrough and design rationale

Ten personas (5 athletes, 5 parents) were walked through the app as scripted end-to-end tests
(`personas.cjs` in the build scratchpad: 28 checks, all passing, 0 JavaScript errors, every portal fits a 390 px phone).
All people below are fictional.

## Athletes

| Persona | Who | What they needed | What changed |
|---|---|---|---|
| A1 Marcus J. | QB, junior, wants Division I | A reason to open the app every day; to know how he stacks up | Dream school and "why I grind" on the Today hero; daily mission (Move, Fuel your mind, Grind in class) with a streak; Progress shows his class average, the HR² average and his rank on every test |
| A2 Destiny W. | Flag-football WR, senior | Track visits and deadlines; control what coaches see | Next-step note and date on each target school; dated items appear under "Coming up" on Today; "What coaches can see" toggles for GPA, test scores and contacts, honored by the recruiter view and the copied profile |
| A3 Isaiah M. | RB, 9th grader | Something fun to chase | Levels (Rookie → HR² Elite), XP for every good habit, 10 badges, a 7-day mission strip |
| A4 Caleb R. | LB, senior | Manage offers; know what's next | Offer and Committed statuses; roadmap highlights his grade and labels missed steps "catch up" |
| A5 Aaliyah K. | Flag-football QB, sophomore, busy | Keep grades front and center | GPA history line; SAT and ACT range checks; the "Grind in class" mission every day |

## Parents

| Persona | Concern | What changed |
|---|---|---|
| P1 Marcus's dad | "What can I do this week?" | Parent mode shows a "How you can help" card built from real data (workouts left, next profile item, next roadmap step, unread coach messages) |
| P2 Destiny's mom | Privacy | Clear sharing controls; contacts hidden shows "Family contact: through HR²" |
| P3 Caleb's mom | First-generation college family | "What does this mean?" glossary: FBS, FCS, D2, D3, NAIA, JUCO, Eligibility Center, core courses, visits, verbal vs signing, preferred walk-on, test-optional, FAFSA |
| P4 Isaiah's parent | Logs for a younger athlete | Parent entries are labeled "logged by parent" everywhere coaches see them |
| P5 Aaliyah's dad | Wants the podcast | The Listen tab, with an honest empty state until episodes are added; episodes sync live from HQ |

## Bug found and fixed
- "4/2 workouts this week" when an athlete passes the weekly goal → now shows the count with "goal met".
- Live redraws closed any open section → open sections now stay open.

## Why it pulls athletes back (and stays healthy)
- **Clear goals and visible progress** (dream school, profile ring, XP bar). People work harder as a goal gets closer.
- **Small daily wins** (3-item mission). Easy to start, satisfying to finish.
- **Streaks with a fair rule**: rest days count when the athlete does recovery, so there's no pressure to train every day.
- **Mastery and identity**: levels, badges and "HR² verified" numbers build "I am an HR² athlete."
- **Belonging**: messages from Coach Niko, group averages, the podcast.
- **Meaning**: faith and sourced words from legends, plus "why I grind."
- **No shame**: nothing says "you failed." Missed roadmap steps say "catch up". Comparisons are only to HR² athletes, never invented national numbers.
- **Celebration**: confetti on finished workouts, completed missions and profile milestones. It respects the phone's reduce-motion setting.

## Brand
Black base, HR² gold (#D4C618 / #E6DB49 / #C7B426) with a bronze gradient (#B47D2C) on hero numbers, fine white edge highlights,
Audiowide display type and Poppins text (from hrx2performance.com).

## Podcast
"The Athletes Mission Podcast" could not be found in public directories, so no episodes or links were invented.
Coach Niko adds show links (Spotify, Apple, YouTube), episodes (takeaway and reflection question) and recommended shows in HQ → Podcast.
