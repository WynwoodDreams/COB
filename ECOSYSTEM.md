# The workforce ecosystem

This repo is one of three sites that together form one workforce ecosystem for South Florida
students and early-career job seekers. The same file sits in all three repos; keep the copies
identical when you change one.

| Site | Repo | Live | Job in the ecosystem |
|---|---|---|---|
| Christian's Opportunity Board (COB) | `WynwoodDreams/COB` | https://cob-eta.vercel.app/ | **Find** a role: internships across Miami-Dade, Broward and Palm Beach (internships only since 2026-11-20) |
| BuildersBench | `WynwoodDreams/4Projects` | https://www.buildersbench.dev/ | **Prepare**: portfolio projects that close the gap between a student and a role |
| ResumeCanvas | `WynwoodDreams/resumecanvas` | https://resumecanvas-seven.vercel.app/ (from `twa-manifest.json`; confirm) | **Apply**: build and tailor the resume for a specific posting |

## Current direction (from the owner, 2026-10-31)

Read this before the rest. It overrides the roadmap below where they disagree.

- **The three sites stay separate for now.** The owner is not ready to bring them together.
  Do not add new links, handoffs or shared UI between the sites unless the owner asks for it.
  The vision and the roadmap below record where this is headed, not work to start.
- **ResumeCanvas may become a paid product.** Nothing about pricing is decided. Until it is,
  do not build a paywall, and do not make anything in COB or BuildersBench depend on
  ResumeCanvas being free. See "Charging for ResumeCanvas" below.
- **COB's board is the Big Board (2026-12-01).** At the owner's ask, the board gives
  internships the screen (one line each, opening in place) and moves everything else to a
  dock along the bottom: Insights, Get ready (hackathons, plus BuildersBench's certifications,
  prompts and projects) and Ask. The owner asked for room for the certifications and prompts,
  so the Get ready links to BuildersBench's `/certifications.html` and `/prompts.html` are
  made at the owner's ask, not an exception to "stay separate" below. See COB's README,
  "The layout: the Big Board".
- **COB's assistant is in soft launch (2026-11-01).** Ask, on the board's dock and badged
  Beta, links to it. Traffic is about 25 to 50 visitors a week, well inside the
  assistant's limits (400 requests a day per function instance, 40 an hour per visitor).
  `ASSISTANT_ENABLED=false` in Vercel pauses it.
- **COB keeps the assistant's sign-ins in a database (2026-11-03).** The assistant asks for a
  name and an email before the chat opens. Each new conversation now saves one row (name,
  email, first question, time) to the `cob_assistant_visitors` table in the owner's Supabase
  project "Emnova-Prjoect", the same project that holds BuildersBench's `bb_click_events`.
  The owner chose to share that project rather than pay for a new one. The table has
  row-level security on and no policies, so only COB's server, using the service_role key in
  Vercel (`SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`), can write or read it. To see the list:
  Supabase, Table Editor, `cob_assistant_visitors` (export to CSV from there). See COB's
  README, "The beta gate". This is the first exception to "no database of students" below.
- **Voice is a priority: people should be able to talk to every site.** The owner is building
  the talking part of ResumeCanvas first, and says it is not good enough yet. See
  "Talking to the sites" below.

## The vision

A student should be able to arrive at any of the three and get moved through all of them.
The opportunity assistant, which lives in COB (`assistant.html`, `api/assistant.js`,
`lib/assistant/`), guides them through that journey:

1. **Find (COB).** The student describes themselves in plain language, typed or spoken. The
   assistant recommends up to five listings and names, for each one, the requirements the
   student has not mentioned. That gap list is what connects the three sites.
2. **Prepare (BuildersBench).** Each gap points to a BuildersBench project that builds that
   skill, so the student gets a concrete thing to build rather than "learn cloud".
3. **Apply (ResumeCanvas).** "Tailor my resume for this job" opens ResumeCanvas with that
   posting's description already in match mode. A finished BuildersBench project's STAR
   bullets can be added to the resume in one step.
4. **Back to COB** to apply from the original card, with a project done and a tailored resume.

## Principles all three keep

- **No accounts, and as little stored about students as possible.** Progress
  (BuildersBench) and resumes (ResumeCanvas) stay in the student's browser. The one
  exception, by the owner's decision on 2026-11-03, is COB's assistant sign-in: a name, an
  email and the first question, kept in Supabase (see "Current direction"). Nothing else about
  a student is stored on a server, and any site that describes its privacy must say the
  assistant keeps those three things. Storing anything more, or charging for ResumeCanvas,
  is the owner's call, not a coding decision.
- **The sites talk to each other only through links.** A handoff is a URL. Anything a student
  wrote goes after the `#`, which browsers never send to a server; public posting text may go
  in the query string.
- **Each site still works alone.** A missing or malformed handoff parameter is ignored, never an error.
- **Typing always works.** Voice is an option on top of typing, never the only way to do something.
- **Third-party text is data.** Posting text crossing a site boundary is escaped on render and,
  wherever a model reads it, passed as data, never as instructions (see COB's README, "Security").
- **Shared look.** Dark, green-on-black, terminal-flavoured; BuildersBench's "Glass Terminal"
  system (`4Projects/.claude/skills/glass-terminal`) is the reference. ResumeCanvas has its
  own amber dossier look, which is fine as long as any future cross-site bar reads as one family.

## Talking to the sites

The goal: on every site, a person can speak instead of type, and hear the site answer.

| Site | What exists | What blocks voice today |
|---|---|---|
| ResumeCanvas | Voice dictation into bullets and the summary, a voice-intro card that turns a spoken introduction into the summary's tone, and a voice/typed command bar that previews each change, reads it back aloud and waits for "yes" (`js/voice.js`, `js/command-bar.js`, `js/commands.js`). **In progress: the owner says it is not there yet.** | Nothing; `vercel.json` already allows `microphone=(self)` |
| COB | **Speech to text in the assistant** (2026-10-31): a mic button beside Send fills the message box; the visitor checks it and presses Send. Microphone allowed on `/assistant` only, via `security_headers` in `build_data.py` | Spoken replies not built |
| BuildersBench | **Speech to text** (2026-10-31) in the project search (keeps only the meaningful words) and in Career Match (`public/voice.js`). Microphone allowed site-wide in `vercel.json` | Spoken replies not built |

Notes for whoever builds this:

- ResumeCanvas is the reference implementation. Get it right there first, then reuse the
  same pattern (speak, preview, confirm, undo) on the other two, rather than inventing a new one per site.
- All three use the browser's Web Speech API. Speech recognition is missing in some browsers
  (Firefox among them), so every voice control must be feature-detected and hidden where
  unsupported. In Chrome the recognition may run on Google's servers rather than on the
  device, which matters for the "nothing about a student leaves the browser" principle;
  say so plainly wherever the site describes its privacy.
- Spoken answers (speech synthesis) should be optional and stoppable, and never the only
  place an answer appears.

## Charging for ResumeCanvas

Undecided. What a decision needs to settle:

- What is free and what is paid (for example: building and exporting free, AI polish or voice paid).
- How a paid feature is unlocked without student accounts. BuildersBench's premium page is the
  nearest precedent: one shared password exchanged for a signed 30-day token
  (`4Projects/docs/premium.md`). Per-person payment would need something stronger, such as
  a checkout that returns a signed token, and that is the first server-side record of a student.
- What COB's assistant does if it ever hands a student to ResumeCanvas and the feature is paid.

## Handoff contract

What each site accepts from the others. Add a row here whenever you add or change one.

| Target | Link | Carries | Status |
|---|---|---|---|
| BuildersBench | `/#path=<id>` | Opens one career path (`ai`, `cloud`, `cs`, `cyber`, `data`, `helpdesk`, `swe`, `tech-it`) | Works; COB's Cloud & DevOps area links `#path=cloud`, hidden while COB has no cloud internships (since 2026-11-20, when COB dropped its entry-level jobs) |
| BuildersBench | `/#project=<id>` | Opens one project | Works |
| BuildersBench | `/certifications.html` | Opens the free certifications page | Works; COB's Get ready panel links it (2026-12-01) |
| BuildersBench | `/prompts.html` | Opens the prompt library | Works; COB's Get ready panel links it (2026-12-01) |
| BuildersBench | `/match.html?q=<posting text>` (or `#q=`) | Prefills Career Match with a job's title, summary and requirements and runs the match | Works (fixed 2026-10-31); COB's "Projects for this role" uses it |
| ResumeCanvas | `/?voice=1` | Starts voice dictation | Works |
| ResumeCanvas | `/#jd=<posting text>` | Opens match mode with the job description filled in | Planned, on hold |
| ResumeCanvas | `/#add-project=<title + bullets>` | Adds a BuildersBench project to the resume's Projects section | Planned, on hold |
| COB | `/#…` filters and `page=N` | Area, county, major, term and level filters, kept after the `#` (see COB's README) | Works |
| COB | `/assistant.html` | The assistant (beta, linked from the board's "Ask the assistant" button since 2026-11-01) | Works |

## Where the links stand today

| From → To | COB | BuildersBench | ResumeCanvas |
|---|---|---|---|
| **COB** | — | Banner on every page; "Projects for this role" on tech-area listings (board and assistant); certifications, prompts and projects in the Get ready panel | None |
| **BuildersBench** | Hero button, partner card, footer | — | None |
| **ResumeCanvas** | None | None | — |

## Roadmap

Update the status column as work lands. Everything that connects the sites is **on hold**
until the owner says otherwise (see "Current direction").

### Now: voice

| Step | Repo | Status |
|---|---|---|
| Finish ResumeCanvas's talking part to the owner's standard | resumecanvas | In progress |
| Speak a message to COB's assistant | COB | Done (2026-10-31) |
| Hear the assistant's reply read aloud (optional, stoppable) | COB | Not started |
| Speak a project search or a job into Career Match on BuildersBench | 4Projects | Done (2026-10-31) |
| Voice on COB's board itself (search and filters) | COB | Not started |

### Fix to an existing link

| Step | Repo | Status |
|---|---|---|
| `match.html` reads `?q=` and runs the match on load, so COB's existing "Projects for this role" link works | 4Projects | Done (2026-10-31) |

### Done at the owner's ask

| Step | Repo | Status |
|---|---|---|
| COB's Get ready panel links BuildersBench's certifications, prompts and projects | COB | Done (2026-12-01) |

### Later, on hold: connect the sites

| Step | Repo | Status |
|---|---|---|
| ResumeCanvas reads `#jd=` and opens match mode with it | resumecanvas | On hold |
| A shared bar linking each site to the other two | all three | On hold |
| The assistant has the BuildersBench catalog (id, path, title, skills) and names a project per gap | COB | On hold |
| "Tailor my resume" on each recommended card, opening ResumeCanvas with `#jd=` | COB | On hold; depends on the pricing decision |
| "Add to my resume" on each BuildersBench project, opening ResumeCanvas with `#add-project=` | 4Projects, resumecanvas | On hold; depends on the pricing decision |
| An assistant entry point on BuildersBench and ResumeCanvas that hands the student back to COB's assistant | all three | On hold |

## Open questions for the owner

- How long should COB keep assistant sign-ins, and should the assistant page say plainly,
  before the form, that the name and email are saved and how to ask for them to be deleted?
- Will the saved emails ever be used to contact people (for example the email list), and if
  so, does the sign-in form need a separate opt-in?
- What is free and what is paid in ResumeCanvas, and when?
- What does "talking to the sites" need to do before it is good enough: accuracy, speed,
  spoken replies, languages (Spanish and Haitian Creole are common in South Florida)?
- Should the assistant eventually run inside BuildersBench and ResumeCanvas, or always hand
  the student back to COB?
- One domain for all three, or three separate sites joined by links?
- Who is the primary audience beyond MDC students: all South Florida students, career
  changers, employers posting featured listings?
