# AI Training Project Search: user guide

This folder helps you find and apply to AI training work. It sets up your accounts, finds listings, and fills in applications you approve. You take every assessment and interview yourself. It works in any AI app, such as Claude, ChatGPT or Gemini.

## Set up once (about 10 minutes)

### If your app has projects (Claude Projects, ChatGPT Projects, a Gemini Gem or similar)
1. Keep this folder somewhere safe.
2. Create a project. Paste `INSTRUCTIONS - Copy and paste this.md` into the project instructions.
3. Upload the other files. If the app flattens the folders, that is fine. The AI finds files by name.
4. Say: "Start my intake form."

### If your app is chat only
1. Open a new chat. Paste the contents of `INSTRUCTIONS - Copy and paste this.md`, then the contents of `skills/ai-training-platforms/SKILL.md`.
2. Paste your own files too, or attach them if the chat accepts files: `profile/applicant-profile.md`, `profile/standing-answers.md`, `data/platform-selections.md`, `data/applications.csv`, `data/open-items.md` and `data/platform-corrections.md`.
3. Say "Start my intake form" the first time, or "Continue" after that.
4. When the AI needs a platform's steps, it names the entry. Paste that entry from `skills/ai-training-platforms/references/platforms.md`. Without it, the AI works from general knowledge and tells you it is unverified.
5. At the end, say "Give me my updated files." Save them over the old ones. In your next chat, start again at step 1.

## Saving your changes
Some apps let the AI edit your files directly. Most cannot edit uploaded files. In that case the AI prints the changed file, or just the new tracker rows, in a box. Replace the file in your project or folder with it, or add the rows. If you skip this step, the AI starts the next session from the old version.

## Your details stay in these files
The AI is told to keep your details only in these files and not in the app's memory or personalization. If your app has a memory feature, turn it off for this project, or check what it has saved, so your details do not show up in other chats.

## What the AI can do depends on its tools
At the start of each session the AI says what it can do here. With a browser, it opens pages and fills forms. With email access, it reads sign-in codes. Without them, it prepares everything and you do the last step, or you paste the code.

## You can change your intake form whenever you want
Say "update my intake form" at any point. It opens with everything you saved already filled in. Change what you need and save again. Use it to add a link, swap your resume, change your rate rule or move a platform to another group.

It also holds two settings you should set:

- Search preferences: your pay floor, role types to favor or avoid, and the devices you own. The AI hides listings that fall under your floor or need a device you do not have, and tells you how many it hid.
- Agreements: manual or automate. Manual (the default) means the AI links each NDA, contractor or employer-of-record agreement and terms page and you accept it yourself. Automate means that once you say yes for a batch, the AI accepts the agreements in it and reports the key terms in a line each. Either way, tax forms, anything that needs an SSN or ITIN, ID checks, bank or payout details and passwords stay with you. Your AI app may also ask its own permission before clicking "I agree". That prompt is yours to answer.

## Getting a file path
The AI needs the full path to your resume. Or write "attach in chat" and add the file to the conversation.

- Mac: select the file in Finder, press Option + Command + C, paste the result into the form.
- Windows: select the file in File Explorer, press Ctrl + Shift + C, paste. Remove quotation marks if any appear.

## Pick your platforms
Each platform goes in one of three groups:

- Account Already Created: you have one. The AI can still update or complete it.
- Needs Setting Up: you want the AI to create it.
- Skipped (for now): leave it alone.

Saving the form creates nothing. The AI sets up accounts in small batches and asks first. You type every password.

## Not every platform works the same way
Each platform's mode is in `reference/platform-workflows.md`.

- Full workflow (Mercor, micro1, Turing): account, listings and applications.
- Apply on listings: the AI searches the careers page or board and applies. Usually no account needed.
- Matched after sign-up (the largest group): the AI creates the account, completes the profile and links the screening. The platform assigns work after you pass. The AI never promises listings, but it checks the dashboard for an Opportunities or Projects page after sign-up and uses it if there is one.
- Selective entry (DataAnnotation, Toptal): the platform screens you first. The AI cannot create the account for you. It prepares your details and links the start page. Passing is not guaranteed.
- Open contribution: the AI helps you sign up, then you start tasks.
- Reference only: the AI links the page and keeps it on your list.

## Search and apply
Listings appear as cards with buttons, or as a numbered list if your app cannot draw cards. Apply sends the application. Dismiss hides it. Manual Apply means you will apply yourself. Submit your choices as one batch.

## What the AI never does
- Type your passwords.
- Take assessments or AI interviews. It links to them.
- Type an SSN, ID number or bank detail.

## Tested and expected
Mercor and micro1 have been tested. Every other platform's mode is expected from how it works. The first time you use one, the AI confirms it and logs any difference in `data/platform-corrections.md`.
