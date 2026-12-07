# LinkedIn Profile Glow-Up: Claude skill pack

Nine Claude skills, one for each fix that turns a LinkedIn profile from "job title and a default banner" into something that brings in opportunities. There's also an audit skill that scores your whole profile and walks you through the fixes in order.

**[⬇️ Download the pack](https://github.com/shannonmcgivney/linkedin-profile-glowup/releases/latest/download/LinkedIn-Glow-Up-Pack-UNZIP-FIRST.zip)** (or grab just the 10 skill zips from the [latest release](https://github.com/shannonmcgivney/linkedin-profile-glowup/releases/latest)).

Use this link, not GitHub's green Code button, which zips the whole repo instead of just the skill.

## What's inside

| Skill | What it does |
|---|---|
| `linkedin-profile-audit` | **Start here.** Scores your profile out of 18 and walks you through the fixes |
| `linkedin-01-profile-photo` | Clear face, good lighting, on-brand background |
| `linkedin-02-banner` | One statement of what you do and how it helps (no blank, no lone logo) |
| `linkedin-03-headline-rewrite` | From job title to what you do + what changes because of it |
| `linkedin-04-headline-mobile-45` | Put the key idea in the first ~45 characters that show on mobile |
| `linkedin-05-about-hook` | Replace "I am a passionate professional..." with a hook or story |
| `linkedin-06-about-story-cta` | Conversational About: problem → how you solved it → clear next step |
| `linkedin-07-jargon-cleanup` | Swap empty buzzwords for specifics and proof |
| `linkedin-08-featured-section` | A clickable offer (clients) or best case study (opportunities) |
| `linkedin-09-post-proof` | Every post gets a story, proof or a number |

## Install

### Option A: Claude.ai or the Claude desktop app (most students)

> **Don't upload the pack zip itself.** Claude takes one skill per file, so uploading the whole pack shows "Zip cannot contain nested zip files." Unzip the pack first, then upload the 10 small zips inside.

1. **Unzip** the pack you downloaded (double-click it on a Mac; on Windows, right-click → *Extract All*).
2. Open the `claude-ai-uploads/` folder inside. It has 10 zips, one per skill.
3. In Claude, go to **Customize → Skills**, click **+ Add → Upload skill**.
4. Select all 10 zips at once (or drag them in together), then click **Upload**. If only one goes in at a time, repeat for each zip.
5. Check **Customize → Skills → Yours**: you should see all 10, each switched on.
6. Start a new chat and type: **"Audit my LinkedIn profile."** Then paste your headline and About section.

### Option B: Claude Code

Copy the skill folders into your personal skills folder:

```bash
cp -R skills/* ~/.claude/skills/
```

Or install the whole folder as a plugin (it already has `.claude-plugin/plugin.json`).

## How to use it

- **Full makeover:** "Run the LinkedIn glow-up audit on my profile. My goal is [clients / a new job / growing an audience]."
- **One fix at a time:** "Rewrite my LinkedIn headline", "Write my banner statement", "Is this LinkedIn post good?"
- Have these ready: your headline, About section, a screenshot or description of your photo and banner, 1 to 2 recent posts, and your best result or number.

The skills never make up results or numbers for you. When they need proof, they'll ask.

## Credit

Based on the steps in Lara Acosta's (@laraacostar) Instagram reel "10/10 ways to fix your LinkedIn profile." The skill text, frameworks and examples are original teaching material by McGivney Media.
