# AI Training Project Search

A plain-text workflow that lets any AI app set up accounts, search listings and submit applications for AI training and data annotation work. It works in Claude, ChatGPT, Gemini or any chat, with or without a projects feature.

You fill in one intake form. The AI does the repetitive parts: creating accounts, finding listings that fit your pay floor and devices, and filling in applications you approve. You take every assessment and interview yourself, and you type every password.

## What it does

- **Intake:** one form for your details, links, resume, defaults, search preferences and which platforms you want. You can reopen it any time by saying "update my intake form".
- **Accounts:** sets up accounts in small batches you confirm, and updates existing ones.
- **Search:** finds listings on the platforms that have them, hides the ones under your pay floor or that need a device you do not have, and shows each as Apply, Dismiss or Manual Apply.
- **Apply:** fills in the applications you approve and reuses your saved answers for repeat screening questions.
- **Tracking:** keeps a tracker of everything applied to, dismissed or waiting on you.

It covers 75 platforms. Each has a mode that says what the AI can and cannot do there (full workflow, apply on listings, matched after sign-up, selective entry, open contribution, reference only). See `reference/platform-workflows.md`.

## Quick start

**If your app has projects** (Claude Projects, ChatGPT Projects, a Gemini Gem or similar):

1. Create a project.
2. Paste `INSTRUCTIONS - Copy and paste this.md` into the project instructions.
3. Upload the other files. Flattened folders are fine, the AI finds files by name.
4. Say "Start my intake form."

**If your app is chat only:** follow the chat-only steps in `START HERE - User Guide.md`. You paste the instructions, the playbook and your own files at the start of each session, and save the updated files at the end.

Prefer to read first? The `pdf/` folder has reading copies of the guide, instructions, playbook and platform notes. They are for people, not for the AI. The AI uses the Markdown files.

## What is in this repo

| Path | What it is |
|---|---|
| `INSTRUCTIONS - Copy and paste this.md` | Paste into your project instructions or the start of a chat |
| `START HERE - User Guide.md` | Setup for project apps and chat-only apps |
| `skills/ai-training-platforms/SKILL.md` | The playbook: intake, accounts, search, apply, answers, agreements |
| `skills/ai-training-platforms/references/platforms.md` | Researched steps, limits and gates for each platform |
| `reference/platform-workflows.md` | Each platform's mode |
| `profile/applicant-profile.md` | Your details and preferences. Blank until you fill it in |
| `profile/standing-answers.md` | Your saved screening answers. Blank until you fill it in |
| `data/platform-selections.md` | Which platforms are Created, Needs Setting Up or Skipped. Starts all Skipped |
| `data/applications.csv` | The tracker |
| `data/open-items.md` | What is paused or waiting |
| `data/platform-corrections.md` | Dated corrections when a platform differs from its entry |
| `pdf/` | Reading copies of the guide and references |

## Keep your own copy private

The profile, standing answers, selections, tracker and open items files hold your personal details once you fill them in. Do not push them to a public repo. Download this folder or use it as a template into a private repo, and keep your filled-in files there. Nothing in this repo contains anyone's personal data.

## What it will not do

- Type your passwords.
- Take assessments or AI interviews for you. It links them and marks them "waiting on you".
- Enter an SSN, ID number, tax form detail or bank detail.
- Guarantee a listing, an interview or work. Many platforms assign work by match after you pass screening, and approval does not guarantee tasks.

Agreements (NDAs, contractor and employer-of-record agreements, terms) are manual by default. You can switch to automate for a batch. Either way, tax forms, ID checks and payout details stay with you. You are responsible for reading what you accept, including any exclusivity terms.

## Limits and disclaimers

- **Not affiliated:** this project is not affiliated with, endorsed by or sponsored by any platform or company it mentions. Names belong to their owners.
- **Information can be out of date:** platform details come from each platform's public help pages and from third-party guides, checked in December 2026. Pages change. When a step differs, trust the page and log the difference in `data/platform-corrections.md`.
- **Lightly tested:** only Mercor and micro1 were run end to end, using one AI app with a browser. Other platforms and other AI apps may behave differently, so the AI confirms each step on first use.
- **Not advice:** nothing here is legal, tax or financial advice. Pay rates, eligibility rules and contract terms are set by each platform.
- **Use at your own risk:** follow each platform's terms. Some forbid automation, VPNs or AI-written work, and the notes mention the ones found. You are responsible for how you use your accounts.
- **Your AI app's tools matter:** with a browser and email access the AI can do more. Without them it prepares everything and hands the last step to you.

## Contributing

Found a step that changed, or a platform that behaves differently? Open an issue or a pull request with the platform, what differed and the correct step. Keep entries short and plain, with no personal data.

## License

MIT. See `LICENSE`.
