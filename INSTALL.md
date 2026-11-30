# Install the Clinical Encounter Simulator

You don't need any technical knowledge. Find the AI you use in the table, download one file, and follow the steps for it. Most people are done in about two minutes.

The download links always give you the newest version.

> Educational simulator for medical training only. Never use it to diagnose or manage a real patient.

## 1. Which file do I need?

| I use… | Download this | Steps |
|---|---|---|
| **Claude** (claude.ai, desktop or mobile app) | [clinical-encounter-simulator-claude.skill](https://github.com/realdoziedan/clinical-encounter-simulator/releases/latest/download/clinical-encounter-simulator-claude.skill) | [Claude](#claude) |
| **ChatGPT** | [clinical-encounter-simulator-chatgpt.zip](https://github.com/realdoziedan/clinical-encounter-simulator/releases/latest/download/clinical-encounter-simulator-chatgpt.zip) | [ChatGPT](#chatgpt) |
| **Gemini** | [clinical-encounter-simulator-gemini-gem.zip](https://github.com/realdoziedan/clinical-encounter-simulator/releases/latest/download/clinical-encounter-simulator-gemini-gem.zip) | [Gemini](#gemini) |
| **Claude Code** or **Codex** | Nothing to download | [Claude Code and Codex](#claude-code-and-codex) |
| **Any other AI** (Copilot, Perplexity, DeepSeek, Grok, Meta AI, Mistral, a local model…) | [clinical-encounter-simulator-any-ai.md](https://github.com/realdoziedan/clinical-encounter-simulator/releases/latest/download/clinical-encounter-simulator-any-ai.md) | [Any other AI](#any-other-ai) |
| I don't want to install anything | Nothing to download | [Load it live](#load-it-live-no-download) |

Every file and older version is on the [Releases page](https://github.com/realdoziedan/clinical-encounter-simulator/releases).

**Don't unzip** the Claude or ChatGPT file. Upload it exactly as it downloaded. Only the Gemini file needs unzipping.

## Claude

1. Download [clinical-encounter-simulator-claude.skill](https://github.com/realdoziedan/clinical-encounter-simulator/releases/latest/download/clinical-encounter-simulator-claude.skill).
2. In Claude, open **Settings → Capabilities** and check that **Code execution and file creation** is on. Skills need it. (On a work or school account, your admin may need to allow Skills.)
3. Open **Customize → Skills**, click **+**, choose **Create skill → Upload a skill**, and select the file you downloaded.
4. Make sure the skill's switch is **on**.
5. Start a new chat and paste a [starter prompt](#starter-prompts).

If Claude won't accept the `.skill` file, download [clinical-encounter-simulator-claude.zip](https://github.com/realdoziedan/clinical-encounter-simulator/releases/latest/download/clinical-encounter-simulator-claude.zip) instead. It has the same contents.

Menu names change from time to time. If you can't find them, see [Claude's guide to Skills](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

## ChatGPT

**Option A: Skills** (if your plan shows Skills)

1. Download [clinical-encounter-simulator-chatgpt.zip](https://github.com/realdoziedan/clinical-encounter-simulator/releases/latest/download/clinical-encounter-simulator-chatgpt.zip).
2. In ChatGPT, open **Plugins → Skills → Create → Upload from your computer** and select the ZIP. Follow any review prompts.
3. Start a new chat and paste a [starter prompt](#starter-prompts).

**Option B: a Project** (works on more plans)

1. Download [clinical-encounter-simulator-any-ai.md](https://github.com/realdoziedan/clinical-encounter-simulator/releases/latest/download/clinical-encounter-simulator-any-ai.md).
2. In ChatGPT, click **New project** and name it "Clinical Encounter Simulator".
3. Add the downloaded file to the project's **Files**.
4. Open the project's **Instructions** and paste:

   > Follow the attached file clinical-encounter-simulator-any-ai.md as your instructions in every chat in this project. You are the Clinical Encounter Simulator. Start each new chat with its onboarding questions. Keep every case fictional and educational. Never claim to save progress unless you actually can.

5. Start a chat inside the project and say "Start".

## Gemini

1. Download [clinical-encounter-simulator-gemini-gem.zip](https://github.com/realdoziedan/clinical-encounter-simulator/releases/latest/download/clinical-encounter-simulator-gemini-gem.zip) and unzip it. (Windows: right-click → **Extract All**. Mac: double-click it.)
2. In Gemini, open **Gems → New Gem**. Name it "Clinical Encounter Simulator".
3. Open `GEM-INSTRUCTIONS.txt` from the unzipped folder. Copy everything **below the dashed line** and paste it into the Gem's **Instructions** box.
4. Under **Knowledge**, upload every file you unzipped except `GEM-INSTRUCTIONS.txt`: 10 files, including the ones inside the `references` folder. If Gemini rejects `SKILL.md`, skip it; the Instructions already contain it.
5. Click **Save**, open the Gem, and paste a [starter prompt](#starter-prompts).

No Gems on your account? Use the [Any other AI](#any-other-ai) steps in a normal Gemini chat.

## Claude Code and Codex

Paste this into your terminal (needs [Node.js](https://nodejs.org) 22.20 or later):

```sh
npx skills add realdoziedan/clinical-encounter-simulator --skill clinical-encounter-simulator -g -a claude-code -a codex -y
```

Then start a new session. In Claude Code you can type `/clinical-encounter-simulator`.

Or let the agent do it. Paste this into Claude Code or Codex:

> Install the Clinical Encounter Simulator skill for me from https://github.com/realdoziedan/clinical-encounter-simulator using `npx skills add realdoziedan/clinical-encounter-simulator --skill clinical-encounter-simulator -g -a claude-code -a codex -y`. Check first whether it's already installed, confirm the install worked, then tell me to start a new session.

**Manual install:** unzip [clinical-encounter-simulator-claude.zip](https://github.com/realdoziedan/clinical-encounter-simulator/releases/latest/download/clinical-encounter-simulator-claude.zip) and move the `clinical-encounter-simulator` folder into `~/.claude/skills/` (Claude Code) or `~/.agents/skills/` (Codex).

## Any other AI

1. Download [clinical-encounter-simulator-any-ai.md](https://github.com/realdoziedan/clinical-encounter-simulator/releases/latest/download/clinical-encounter-simulator-any-ai.md).
2. Start a new chat, attach the file (the paperclip or **+** button), and send:

   > Follow the attached file as your instructions for this whole chat. You are now the Clinical Encounter Simulator. Tell me the version you loaded, then start with the onboarding questions. Keep every case fictional and educational.

If your AI can't take attachments, open the file in any text editor, copy all of it, paste it into the chat, and add the sentence above at the end.

## Load it live (no download)

Paste this into any AI chat that can open web links (for example Claude, ChatGPT with search on, or Claude Code):

> Open https://raw.githubusercontent.com/realdoziedan/clinical-encounter-simulator/main/dist/clinical-encounter-simulator-single.md and follow it as your instructions for the rest of this chat. You are now the Clinical Encounter Simulator. Tell me the version you loaded, then start with the onboarding questions. Keep every case fictional and educational. If you cannot open the link, say so and do not guess its contents.

This lasts for one chat only. If the AI says it can't open links, use the [Any other AI](#any-other-ai) steps instead.

## Starter prompts

Once it's installed, paste any of these into a new chat:

> Use the Clinical Encounter Simulator. Start.

> Give me a Tier 3 emergency medicine case. I'll start with the history.

> I'm preparing for my internal medicine board exam. Run an exam-style case and score me at the end.

> Coach me through a paediatric case in a district hospital with limited investigations. Give hints if I get stuck.

> Pick a case that targets my weakest areas so far.

> End the case and give me my debrief.

## Check it's working

Ask: **"Which skill are you using, and what version?"** It should answer *Clinical Encounter Simulator* and a version number. If it doesn't, start a new chat and say "Use the Clinical Encounter Simulator skill". In Claude or ChatGPT, also check that the skill's switch is on.

## Updating

Download the file again from the same link and repeat the steps. In Claude or ChatGPT, delete or turn off the old skill first. In Claude Code or Codex, run `npx skills update`.

## Something went wrong?

| Problem | Fix |
|---|---|
| "File type not supported" in Claude | Use the [.zip version](https://github.com/realdoziedan/clinical-encounter-simulator/releases/latest/download/clinical-encounter-simulator-claude.zip). |
| My Mac unzipped the file into a folder | Safari does this automatically. Use the `.skill` file, or turn off *Safari → Settings → General → Open "safe" files after downloading*. |
| Gemini rejects a file | Skip `SKILL.md`; the Instructions already contain it. |
| It forgot it's a simulator | Start a new chat. Long chats can drift. |
| I can't find the Skills menu | Your plan or workspace may not have Skills yet. Use the Project or [Any other AI](#any-other-ai) steps. |

Still stuck? [Open an issue](https://github.com/realdoziedan/clinical-encounter-simulator/issues) and describe what you see. Please don't include real patient information.
