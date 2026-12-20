# Platform playbooks

Last checked: December 2026. Pages change, so when a step differs from what is written here, trust the page, finish the task, then log the correction with the date in `data/platform-corrections.md`. This file stays read-only.

One entry per platform. Read the entry before touching a platform. Each entry says what the platform lets the assistant do (account, listings, applications), what only the applicant can do, and where the facts came from. Check `data/platform-corrections.md` too. A dated correction there beats the entry.

**Basis tags**

- Tested: run end to end by an assistant with a browser. Other AI apps may behave differently, so still confirm each step.
- Help pages: read from the platform's own help or FAQ pages, December 2026.
- Guides: read from third-party guides that cite the platform. Treat as likely and confirm on first run.
- General: limited public information. Confirm on first run.

**Rules that hold everywhere**

- The applicant types every password. Sign-in codes come from their email (through the app's email connector if it has one, otherwise the applicant pastes the code).
- Assessments, AI interviews, voice screens, proctored tests, qualification exams and ID checks are the applicant's. Link them, mark "waiting on you", move on.
- Never open a second account on a platform that allows one attempt. Never use a VPN during a platform's ID check.
- Many platforms say work is not guaranteed after approval. Say so plainly.

After the account exists, check the dashboard for an Opportunities, Projects or Jobs tab. If one exists, treat it as a listings source even on a Matched platform.

---

## Full workflow platforms

### Mercor

- Mode: Full workflow. Basis: Tested.
- Entry: https://work.mercor.com/explore. Search by listing name. Paging reorders results and is slow.
- Account: sign in, complete the profile. Sign-in codes go to the applicant's email. Read the newest.
- Listings: explore page. Open a listing, press apply in the panel, confirm in the modal (its button sits slightly lower when a long title wraps onto a second line).
- Apply: "Start application" opens an apply flow with a sidebar of steps. Full-time W-2 roles show an "Availability & Work Samples" form: commitment questions, role checkboxes, a free-text experience box and a rate.
- Your steps: Application Users roles end in an 11-minute screenshared interview that only the applicant can take. Stop there and mark "waiting on you".
- Watch: ask for the rate each time, never use a prefilled rate. Many full-time roles ask for exclusivity, so answer from the saved commitment rule. Some roles ask for NDAs, current engagements or a short story about an AI failure. Put new questions in one form and save the answers.

### micro1

- Mode: Full workflow. Basis: Tested.
- Entry: listings at jobs.micro1.ai/post/... Each application is a short form: resume upload, then portfolio link.
- Account: an email code arrives during sign-in. Read the newest one.
- Typical questions: US-based, annotation or rubric experience, paid-per-task agreement, privacy agreement for test data. Reuse saved answers.
- Your steps: the application ends in an AI interview. Stop there, mark "waiting on you", close the interview tab.
- Watch: some roles need a specific device (for example a US iPhone with iMessage). Skip those and say why. Ask for the rate each time.

### Turing

- Mode: Full workflow. Basis: Help pages.
- Entry: https://work.turing.com/jobs. Create the account with a personal email and open the verification link. A used email cannot open a second account.
- Account: upload a resume in English, finish and submit the profile. You cannot apply or test until it is submitted.
- Listings: Jobs page, filter by skill or category such as ML/Data/AI. Read the hours: most roles want about 40 per week.
- Apply: "Apply Now", then a short form (under 2 minutes) that includes the hourly rate asked. Applications cannot be withdrawn, so confirm before each one.
- Your steps: proctored tests (full-screen share, camera on, no incognito, no VPN), AI interviews, live interviews.
- Status path: Pending Review, In Review, Shortlisted, Selected for Job, or Archived. Reviews take 48 hours to 6 weeks. No word after 6 weeks usually means not selected.
- Watch: you cannot apply to new jobs while working on one. Onboarding after selection (terms, 2FA, ID, W-9 or W-8BEN, bank details) is the applicant's.

### Alignerr

- Mode: Full workflow. Basis: Help pages.
- Entry: app.alignerr.com. Sign in with Google, upload a resume, check the profile it fills in (location above all), pick skills and fields.
- Listings: alignerr.com/jobs and the in-app jobs list. Each listing shows requirements and pay.
- Apply: one application per job. The old Assessments tab is gone.
- Your steps: Zara AI interview if one shows on the dashboard, domain assessments, voice samples, phone text verification, Persona ID check, contract, Stripe or PayPal setup (one provider per country, not chosen).
- Work: assigned by skills, assessment results, availability and past work. Offers come by email and Discord. Projects start with a calibration phase.
- Pay: weekly, Monday to Sunday week, paid by the following Friday.
- Watch: "Applied" can still have pending steps. "Completed" means nothing more is needed.

### Outlier (Scale AI)

- Mode: Full workflow for Outlier. The Human Frontier Collective is a separate, selective application. Basis: Help pages.
- Entry: app.outlier.ai/opportunities. Choose a listing, continue with Google or email.
- Account: profile, import and review skills (pick at most 10 you can truly do), identity verification through Persona.
- Your steps: skill screenings (brief video assessments), project qualification tasks, ID check, and any SSN or payment details the terms ask for.
- Pay: weekly on Tuesdays through PayPal, Airtm or ACH. Rates show before each project. Onboarding phases can pay less.
- Human Frontier Collective: hfc.scale.com/opportunities. Apply, a challenge task, an interview, then an invitation. Aimed at PhD level or senior experts. The assistant fills the application, the applicant does the challenge and interview.

### Mindrift

- Mode: Full workflow. Basis: Help pages.
- Entry: mindrift.ai opportunities. Apply with an up-to-date CV. An invitation email follows within a minute (check spam).
- Account: follow the invitation link, enter name, date of birth, country and languages, then review Skills and experience. Profile match uses the profile, not the CV on the application.
- Your steps: assessments (multiple choice, technical or interviews, set by project), identity verification.
- Pay: on the 5th and 20th of each month. Payoneer or Tipalti. Compensation shows before each task.
- Watch: there are also open "all-access" tasks that need no expertise and pay less.

### TELUS Digital AI Community

- Mode: Full workflow. Basis: Guides.
- Entry: AI Community category on jobs.telusdigital.com. "Apply" opens the contributor portal (Google or email one-time code).
- Listings: postings are per country and language. Many need 1, 3 or 5 consecutive years of residency, local language plus English, a computer and a smartphone.
- Your steps: self-paced qualification exam (often open-book), compliance and ID checks, about 2.5 hours of Rater Academy on assessor roles.
- Pay: not published on listings. Confirm in the offer.

### Terac

- Mode: Full workflow. Basis: Help pages.
- Entry: terac.com/join. Continue with LinkedIn (recommended), Google, Microsoft, Facebook or GitHub. No password.
- Account: verify phone, connect LinkedIn or add a resume, review the profile and set a preferred hourly rate.
- Listings: Opportunities tab (project-based and one-time). Pay shows before applying. Invitations appear on Home.
- Apply: checklist with Basic Info (a mismatch ends the application), Screening, a forwarding email, then tasks.
- Your steps: the optional onboarding voice interview, screeners that are AI voice interviews, payout identity check before the first withdrawal (a US applicant may be asked for tax details).
- Watch: the payout country is set once and cannot be changed.

### Begun (formerly Ethos)

- Mode: Full workflow. Basis: Guides and first-party pages.
- Entry: app.begun.com (sign in with the email or Google used before the rename). The Ethos name is gone. They are one platform.
- Account: profile, then an AI voice conversation about experience. Begun matches the profile to projects. Some are open to anyone, many ask for a field.
- Your steps: the voice screen, per-project screening questions, a tutorial, and identity checks (government ID, live selfie).
- Pay: each project states its rate. Invoicing through the platform, paid through Wise or Revolut on an agreed cycle. No guaranteed work.
- Watch: the Expert Code forbids submitting AI-written work unless told otherwise. Never use an AI draft for a Begun deliverable.

### Invisible Technologies (Meridial)

- Mode: Full workflow. Basis: Guides.
- Entry: invisible.co/projects or meridial.ai. Each project card opens a job-board posting. "Join to be matched" creates a profile.
- Apply: the posting form asks for name, email, phone, resume, country, US state, LinkedIn, languages, skills category and weekly hours.
- Your steps: brief confirmation step with a camera, skills and English assessments, project assessments, ID and address checks, sign the Statement of Work.
- Pay: confirmed in the Statement of Work before you commit. Paid every two weeks per Meridial.
- Watch: joining does not guarantee work. No visa sponsorship.

### SuperAnnotate (SME Careers)

- Mode: Full workflow. Basis: Guides.
- Entry: sme.careers/apply (email or LinkedIn, 6-digit email code). Fill the two-step data trainer form with a PDF CV.
- Apply: one application per job on the jobs page.
- Your steps: recorded AI video interview of about 15 minutes, any exam, a recruiter call, Deel contract and ID check, Discord verification, paid bootcamp for a project.
- Pay: weekly through Deel. Hours tracked in the Insightful app.

### Sovrano AI

- Mode: Full workflow. Basis: Guides.
- Entry: app.sovrano.ai/opportunities (browsable without an account). Sign up with email or Google, PDF CV and a real mobile number. Incomplete profiles are deprioritised.
- Your steps: AI video interview (about 20 minutes), expert survey, or a written pitch and call.

### Rise Data Labs

- Mode: Full workflow. Basis: Guides.
- Entry: experts.risedatalabs.com. Build a profile, then find a project.
- Your steps: AI interview, skills assessment, ID verification. Rates are set per role. Paid weekly for approved work.

### RemoExperts (REX)

- Mode: Full workflow. Basis: Guides.
- Entry: portal.rex.zone. Create an account with education details.
- Your steps: Entry Exam (15 to 20 minutes, one attempt, no retake), Persona ID check, role exams.
- Watch: no VPN, no AI tools, one account per person. Only work from the verified location.

---

## Selective entry

### Surge AI (DataAnnotation)

- Mode: Selective entry for a new applicant. Basis: Help pages (via guides that quote the FAQ).
- Entry: app.dataannotation.tech/worker_signup, by track (General, Multilingual, Coding, STEM, Professional).
- The gate: one Starter Assessment per account, about an hour (1 to 2 hours for specialist tracks), no retakes. A second account does not reset it. The assistant cannot create an account that will be accepted and does not try.
- The assistant's role for a new applicant: explain the tracks, help choose the strongest track the applicant can prove, link the start page, and wait. The applicant takes the assessment.
- For an existing account: the assistant can keep the profile current and open the dashboard to report which projects and qualifications are available. It never does tasks or tests.
- Pay: PayPal, requested on demand. Published starting rates by track from about $25 to $150+ per hour. No guaranteed hours. Identity check through Persona.

### Toptal ExpertCrowd

- Mode: Selective entry. Basis: Guides.
- The public page is written for clients. No published expert application route or screening. Toptal screens before admitting experts, and the screening is long.
- The assistant's role: prepare details and link the start page. The applicant takes every screening step.

---

## Matched after sign-up

### Handshake AI

- Mode: Matched after sign-up, with an Opportunities section in the dashboard. Basis: Help pages.
- Entry: joinhandshake.com/fellowship-program, or "AI Work" in the Handshake menu if signed in.
- Account steps: Handshake account (school optional), phone code, work authorization answers, expertise and profile (resume as PDF under 50 MB), accept Terms, Privacy Policy and Contractor Agreement (follow the Agreements setting).
- Needs from the applicant: a US person needs an SSN or ITIN and work authorization Handshake can support. Do not save either. Ask when a step requires it.
- After sign-up: matching is by demand with no fixed timeline. Keep submitting interest forms under Opportunities to stay active. Projects may ask for a deck, portfolio or work samples.
- Before work: Persona ID check, TaxBandits tax details, Stripe payout. These are the applicant's. Do them early.
- Pay: set per project (hourly, per task, hybrid or progressive). Check the Project Terms. Optional meetings and Slack time are unpaid.

### Snorkel AI

- Mode: Matched after sign-up. Basis: Guides.
- Entry: the Expert Community page on snorkel.ai, then experts.snorkel-ai.com. One application with background and field.
- Your steps: short field screening, identity and credential background check, payout setup through HireArt.
- Eligibility: US-based contractors, California residents not eligible. Master's or PhD for most STEM fields.
- Pay: per task, weekly, rate shown per task.

### AfterQuery

- Mode: Matched after sign-up. Basis: Help pages.
- Entry: experts.afterquery.com. Onboarding has four required steps: sign two agreements, verify phone (Persona), verify identity (government ID and selfie), set up Stripe. Check the payout country list before starting.
- Next: assessments verify fit for expert pools and help matching.

### Aligned Labs

- Mode: Matched after sign-up. Basis: Help pages.
- Entry: sign-up link on the site. Include LinkedIn or credentials. Approval after identity and expertise verification, usually within 48 hours.
- Work: emails when a project matches. Experts set their own hourly rate. Stripe, paid every two weeks.

### Pasiflora AI

- Mode: Matched after sign-up. Basis: Help pages.
- Entry: pasifloraai.com/apply. Short 5-step application on background and credentials. One role open, the rest are interest lists by field.
- After approval: the Bloom onboarding program (about 30 minutes, unpaid, with a qualification quiz). Task access unlocks after the quiz. The applicant takes the quiz.

### RealTrainAI

- Mode: Matched after sign-up. Basis: Help pages.
- Entry: realtrainai.com/apply, 6 steps, about 10 minutes, LinkedIn URL required. It is a screening and matching service, not an employer.

### IXO

- Mode: Matched after sign-up. Basis: Guides.
- Entry: ixolabs.ai/signup. Profile, location and eligibility, resume, then credential and domain verification.

### Vetto

- Mode: Matched after sign-up, with an open opportunities page at work.vetto.ai/opportunities. Basis: General.

### Perle Labs

- Mode: Matched after sign-up. Basis: Help pages.
- Entry: winnow.perle.ai. Register, profile, domain training and verification modules. Rewards by accuracy and consistency.

### CleverX

- Mode: Matched after sign-up (paid research studies). Basis: Help pages.
- Entry: cleverx.com, email or LinkedIn. Verify email, import LinkedIn, set expertise and rates. Study invitations arrive by email.

### Datacurve (Shipd)

- Mode: Matched after sign-up. Basis: Guides.
- Entry: shipd.ai. Paid work comes by invitation to projects. Bounties are paid per accepted item.

### rustLabs

- Mode: Matched after sign-up. Basis: Guides.
- Entry: experts.rustlabs.ai/apply. Show real work (GitHub, paper, portfolio). Starter calibration task. Accepted work paid within 30 days through Dots.

### Applied Work

- Mode: Matched after sign-up, with roles at appliedwork.ai/careers/roles. Basis: Guides.
- One application covers every program you match. Specialists are calibrated per client.

---

## Apply on listings

### Weekday

- Listings on its Workable board. Postings are for unnamed clients. Check the client before sharing details. Basis: Guides.

### Sigma AI

- careers.sigma.ai. Apply, then emailed tests (mandatory, possibly AI-scored). Freelance contract. No posted rate on listings, so ask for rate, unit and schedule in writing. Basis: Guides.

### Anyone AI

- jobs.anyoneai.com, role per country. Application tab, no account. Interview follows. Basis: Guides.

### Fleet AI

- fleetai.com/careers. Short unpaid assessment or work sample, optional call. Paid hourly through Deel. Basis: Guides.

### XDOF, Encord, Mistral AI, Cohere, Edison Scientific

- Company careers pages (Ashby, Greenhouse or Lever). Mostly staff engineering and research roles, not contributor work. Search for contract or data roles that fit, apply through the posting. Basis: General.

### Volga Partners

- Public board of freelance SME roles (finance, legal, insurance, pharma). Apply to a role, project-specific assessment, unpaid. Pay and schedule not published. Basis: Guides.

### Lifted (Upwork)

- Invite-led. Roles also appear on the SmartRecruiters careers page and on Upwork with a Lifted icon. Proposals go through Lifted. Basis: Help pages.

---

## Open contribution

### Prime Intellect

- Environments Hub is an open library. Contribution and bounties: the Open Access bounty tier is closed according to the program document. Confirm payment terms on the hub before building. The assistant can help with sign-up. Basis: Guides.

---

## Reference only

### Mechanize, Mecka

- No open application path for individuals. Mecka collects real-world data from contributors. Link and keep on the list. Basis: General.

### LinkedIn AI trainer marketplace

- Members express interest through prompts on LinkedIn. Verify the profile with a government ID, talk to the project matching assistant, take the skills quiz. LinkedIn forbids automation, so the assistant prepares and the applicant clicks. Basis: Help pages.

---

## Not researched in this pass

Some platforms in `reference/platform-workflows.md` have no entry above (for example micro1 Roots, Atlas Capture, Wirestock, Prolific and Uber AI Solutions). Use the mode and note in `reference/platform-workflows.md`. Research the platform's public sign-up page on first use, tell the applicant what you found, then log a short entry in `data/platform-corrections.md`.
