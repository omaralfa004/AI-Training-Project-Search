# Platform workflows

The workflow does three things equally: set up accounts, search listings and submit applications. Platforms differ in which of these they allow. Check the mode before offering help on a platform.

"The assistant" means whichever AI app you are using. The modes below say what each platform allows. What the assistant can actually do also depends on its tools (see "Check your tools" in `skills/ai-training-platforms/SKILL.md`). If it cannot click through web pages or read email, it prepares everything and hands the last step to you.

Assessments and AI interviews are always the applicant's. Mercor and micro1 are tested. Every other mode comes from the platform's own help pages or from guides that cite them (December 2026). Confirm on first use and log any difference in `data/platform-corrections.md`. Per-platform steps live in `skills/ai-training-platforms/references/platforms.md`.

## Modes

| Mode | Platforms | Account setup | Listing search | Applications |
|---|---|---|---|---|
| Full workflow | 14 | Assistant does it | Assistant does it | Assistant does it |
| Apply on listings | 17 | Usually not needed | Assistant does it | Assistant does it |
| Matched after sign-up | 27 | Assistant does it | Not available | Not available |
| Selective entry | 2 | Assistant prepares, you finish | Not available | Not available |
| Open contribution | 4 | Assistant helps with sign-up | Not available | Not available |
| Reference only | 11 | Not needed | Not available | Not available |

A platform's Notes below override these defaults. Where a Matched platform has an Opportunities, Projects or Jobs page, the assistant never promises listings, but it checks that page after sign-up and uses it if it exists.

## What each mode means
- Full workflow: set up the account if missing, search listings, show choices (Apply, Dismiss, Manual Apply), submit the approved ones.
- Apply on listings: search the careers page or board, show choices, fill and submit approved applications. Do not create an account unless the site requires one.
- Matched after sign-up: create the account, complete the profile, link the screening steps. Never promise listings. After sign-up, check the dashboard for an Opportunities, Projects or Jobs page and use it if one exists. Otherwise tell the applicant that work is assigned after they pass.
- Selective entry: do not create the account or look for a way around the screening. Prepare the applicant's details, link the start page and say the screening is theirs and passing is not guaranteed. For an existing account, keep the profile current.
- Open contribution: help with sign-up, then hand over.
- Reference only: link the page, keep it on the list, and say plainly that nothing can be automated.

## All platforms

### Large expert and RLHF vendors

| Platform | Mode | Notes |
|---|---|---|
| Surge AI | Selective entry | DataAnnotation gates sign-up with a Starter Assessment that you take yourself, so the assistant cannot create an account that will be accepted. It fills in your details, links the start page and tracks the result. Work appears on your dashboard after you qualify. For an existing account, it can still keep the profile current. |
| Scale AI | Full workflow | Outlier: apply to a listing at app.outlier.ai/opportunities, then profile, skill screenings and an ID check that you complete. Human Frontier Collective is a separate application with a challenge task and interview for senior experts. |
| Mercor | Full workflow | Tested. Profile setup, finding listings by name and submitting applications you approve. Application Users roles end in a screenshared interview that only you can take. Many full-time roles ask for exclusivity. |
| micro1 | Full workflow | Tested. Searches listings, fills each short form, reads the email code and submits. The AI interview at the end is yours. |
| Handshake AI | Matched after sign-up | Sign up through a Handshake account and complete the profile. Projects are offered by match. It has an Opportunities section (see the platform entry), where the assistant prepares interest forms and you finish. |
| Turing | Full workflow | Assessments and interviews stay with you. |
| Invisible Technologies | Full workflow | Apply through the project postings on invisible.co or the Meridial job board. Assessments, the camera confirmation step and the Statement of Work are yours. |
| Alignerr | Full workflow | Sign in with Google at app.alignerr.com. Jobs are on the jobs board. Zara AI interviews, assessments, voice samples and the ID check are yours. |
| Snorkel AI | Matched after sign-up |  |
| Toptal ExpertCrowd | Selective entry | Toptal screens people before they join its network, and the screening is long. The assistant prepares your details and links the start page. You take every screening step. |
| iMerit Scholars | Matched after sign-up | Scholars has a jobs list on its sign-up site. The assistant can read it and prepare, you finish. Expect screening and invites to decide who gets work. |

### Expert marketplaces and networks

| Platform | Mode | Notes |
|---|---|---|
| Terac | Full workflow | Sign in with LinkedIn or Google at terac.com/join (no password). Voice screeners are yours. |
| AfterQuery | Matched after sign-up |  |
| Aligned Labs | Matched after sign-up |  |
| Pasiflora AI | Matched after sign-up |  |
| Weekday | Apply on listings | Account needed. Roles are posted for its clients, so check the client before sharing details. |
| Rise Data Labs | Full workflow | Profile at experts.risedatalabs.com. The AI interview, assessment and ID verification are yours. |
| Mindrift | Full workflow | Apply to a project with your CV at mindrift.ai. An invitation email follows. Skills and experience decide profile match. Assessments and ID checks are yours. |
| Begun (formerly Ethos) | Full workflow | Sign up at app.begun.com. The AI voice screen, per-project screening, tutorial and ID check are yours. Never submit AI-written work, which Begun forbids. |
| Pareto AI | Matched after sign-up |  |
| Deccan AI | Matched after sign-up |  |
| Applied Work | Matched after sign-up |  |
| Volga Partners | Apply on listings | Freelance expert roles with project assessments. No account needed. Pay and schedule are not published. |
| IXO | Matched after sign-up |  |
| RealTrainAI | Matched after sign-up |  |
| RemoExperts | Full workflow | Account at portal.rex.zone. The one-attempt Entry Exam and ID check are yours. No VPN and no AI tools. |
| Sovrano AI | Full workflow | Browse app.sovrano.ai/opportunities, complete the profile (PDF CV, real mobile number) and apply. The AI interview or survey is yours. |
| Anyone AI | Apply on listings | Apply on jobs.anyoneai.com for your country. The Application tab needs no account. The interview is yours. |
| Braintrust | Apply on listings | Account needed. Proposals you approve are submitted from the job board. |
| Vetto | Matched after sign-up |  |
| Hashlist | Reference only | No public AI training page was confirmed. |
| SuperAnnotate | Full workflow | Account at sme.careers. The recorded AI interview, exams, Deel ID check and bootcamp are yours. |
| Welo Data | Matched after sign-up |  |
| Perle Labs | Matched after sign-up |  |
| Prolific | Matched after sign-up | The profile decides which studies you see. Studies are assigned by match. |
| CleverX | Matched after sign-up |  |

### Coding and RL-environment work

| Platform | Mode | Notes |
|---|---|---|
| Datacurve | Matched after sign-up |  |
| Fleet AI | Apply on listings |  |
| Prime Intellect | Open contribution | Contributors build environments on the open Environments Hub. Confirm payment terms on the hub before you build. |
| rustLabs | Matched after sign-up |  |
| Mechanize | Reference only |  |
| Mecka | Reference only |  |
| XDOF | Apply on listings |  |
| Encord | Apply on listings |  |

### Rater, linguist and language communities

| Platform | Mode | Notes |
|---|---|---|
| OneForma | Matched after sign-up |  |
| Appen | Matched after sign-up |  |
| TELUS Digital AI Community | Full workflow | Apply to a country and language listing at jobs.telusdigital.com. Residency rules apply. The qualification exam, ID check and Rater Academy are yours. |
| Welocalize | Apply on listings |  |
| Lionbridge | Matched after sign-up |  |
| RWS TrainAI | Matched after sign-up |  |
| TransPerfect DataForce | Matched after sign-up |  |
| Sigma AI | Apply on listings | Apply at careers.sigma.ai only. Emailed tests are mandatory and are yours. No rate is posted, so ask for rate, unit and schedule in writing. |
| Innodata | Apply on listings |  |
| Defined.ai | Matched after sign-up |  |
| Shaip | Matched after sign-up |  |
| Sama | Apply on listings |  |
| DATAmundi | Matched after sign-up |  |
| Uber AI Solutions | Matched after sign-up | Projects are assigned by match. |

### Direct employer programs

| Platform | Mode | Notes |
|---|---|---|
| xAI Grok tutors | Apply on listings |  |
| Anthropic expert fellowships | Apply on listings | A research fellowship with a normal application, not hourly annotation work. Selection is competitive. |
| Mistral AI | Apply on listings |  |
| Cohere | Apply on listings |  |
| Edison Scientific | Apply on listings |  |
| LinkedIn AI trainer marketplace | Reference only | LinkedIn runs an AI trainer program through prompts inside LinkedIn. The assistant prepares your profile and links it. You click, because LinkedIn forbids automation. |
| Upwork Lifted | Apply on listings | Lifted works through invitations and roles also shown on Upwork with a Lifted icon. Proposals go through Lifted. |

### Niche and domain-specific

| Platform | Mode | Notes |
|---|---|---|
| Elsevier Health | Reference only |  |
| Limbic | Reference only |  |
| Trellis | Reference only |  |
| PointClickCare | Reference only |  |
| EvolutionIQ | Reference only |  |
| Kastle | Reference only |  |
| Inworld AI | Reference only |  |
| Atlas Capture | Open contribution | An iPhone app: you install it and sign up on your phone. The assistant reads the opportunities page for open cities and walks you through it. Account and listing search: it prepares, you finish. |
| micro1 Roots | Open contribution | Started with a waitlist. The assistant can submit the waitlist form for you to approve. You install the app when you are invited. |
| Wirestock | Open contribution | Sign up as a creator. Pay is per asset. The assistant does not upload your work. |
