# Versioning and maintenance
Use semantic versions: major for incompatible behavior/structure; minor for backward-compatible capability; patch for corrections.

For changes, log rationale, files, clinical/safety impact, reviewer and date. Review clinical content with a qualified educator using current local guidance. Update manual fixtures and paths, run the integrity checker, manually review affected flows, compare preserved source hash, inspect ZIP listing, and record release. Before any public release, confirm the right to redistribute every included source file and inspect the preserved master and package for private, identifying, confidential, or otherwise unintended content. Source preservation does not itself grant redistribution rights.

## 1.7.3 — 2026-12-01
When a learner wants progress tracking in Google Drive but Drive is not connected, the simulator now tells them how to connect it on their platform (Gemini, Claude, ChatGPT or other assistants), that a new chat may be needed, never asks for passwords or sign-in codes, and starts the case meanwhile, offering a portable profile until Drive is connected. Guidance is in `docs/PLATFORM_ADAPTERS.md` (Connecting Google Drive), referenced from SKILL.md and onboarding. No clinical or safety content changed.

## 1.7.2 — 2026-11-30
Added a Gemini Skills package (`clinical-encounter-simulator-gemini.zip`) for Gemini's Customize → Skills upload, which is replacing Gems. It keeps the real `references/`, `docs/` and `templates/` paths that SKILL.md cites, puts SKILL.md at the archive root, leaves out the Gem setup file, and reduces the frontmatter to name and description. The Gem kit remains for accounts without Skills. No skill content changed.

## 1.7.1 — 2026-11-30
Gemini Gem kit: the ZIP no longer wraps its files in an inner folder. SKILL.md, references/ and the other Knowledge files now sit at the top of the archive, beside GEM-INSTRUCTIONS.txt, so they can be uploaded straight after unzipping. Setup steps updated to match. No skill content changed.

## 1.7.0 — 2026-11-29
Separated the simulator's shared clinical learning engine from learner-specific examination profiles. Added configurable per-exam blueprint/objective tracking, source provenance and verification rules, multi-exam support, and explicit separation of exam coverage, general clinical competency and exam readiness. Added shared competency and remediation record templates and updated onboarding, persistence, user guide, portability and store schema to version 2. Added templates for the competency tracker, learning register, examination profile and blueprint tracker. Existing schema 1 stores are reused and upgraded additively; the Drive layout now lists the schema 2 files. No clinical encounter or safety workflow was intentionally changed.

Packaging: Added a Gemini Gem kit (`dist/clinical-encounter-simulator-gemini-gem.zip`): Gemini-supported files (ten from 1.7.0) that keep the package structure within Gemini's 10-file limit, with setup instructions. `scripts/build_gemini_kit.py` builds it and the GitHub Action rebuilds it with the single file. Skill content is unchanged. The Gem instructions include the full SKILL.md, unchanged, because Gems apply Instructions on every turn but only look up Knowledge files as needed. SKILL.md stays in the kit; the setup steps say to skip it if Gemini rejects it, since the Instructions contain it in full. Releases now publish one download per AI platform (Claude, ChatGPT, Gemini, any AI) with a step-by-step install guide.

## 1.6.0 — 2026-11-25
Changed the license from MIT to CC BY-NC 4.0 for this and later versions; earlier versions keep the MIT License. Rewrote the skill description in SKILL.md frontmatter to emphasise medical education, board exam preparation, and real-life clinical encounters, and to say when to use the skill. README now opens with what the simulator does and sample prompts. No clinical or safety content changed.

## 1.5.1 — 2026-11-25
Moved the version in SKILL.md frontmatter under `metadata:`. Claude's skill upload rejects a top-level `version` key, so the 1.5.0 package could not be installed there. No clinical or safety content changed.

## 1.5.0 — 2026-11-25
Added a single-file edition (`dist/clinical-encounter-simulator-single.md`) for platforms that accept only one skill file. It bundles SKILL.md with the runtime references, docs (including this changelog), and templates, unchanged. Added `scripts/build_single_file.py` to regenerate it and a GitHub Action that reruns the integrity checker and rebuilds the single file on pushes to main. Fixed the Python integrity checker, which reported README links to folders (`references/`, `docs/`, `templates/`, `tests/`, `source-masters/`) as broken. No clinical or safety content changed.

## 1.4.2 — 2026-11-24
Added the MIT license and practical sharing, installation, prompt-based setup, and contribution guidance. Clarified that prompt-based installation depends on the agent's platform and available tools.

## 1.4.1 — 2026-11-24
Aligned the Python and Node integrity checker file inventories and documented both commands, preventing the Python check from overlooking the newer platform and Drive-store files. Made the persistent-record opt-in condition explicit in the main skill workflow so it cannot be read as permission to track users who declined.

## 1.4.0 — 2026-11-24
Added seamless Drive bootstrap: after explicit opt-in, search for a marked simulator store, reuse a unique valid store, or create the dedicated folder and initialize the manifest, profile index, learner profile, progress review, and session index. Added collision/ambiguity handling and setup verification requirements.

## 1.3.0 — 2026-11-24
Added Google Drive as a shared-storage adapter across ChatGPT, Claude, and Gemini when each platform is separately authorized and read/write actions are verified. Standardized shared records on Google Docs and Sheets; documented confirmation prompts, ChatGPT Project-source sync limits, concurrent-edit handling, and cross-platform round-trip tests.

## 1.2.0 — 2026-11-24
Made learner tracking explicitly opt-in; added platform adapter guidance and capability checks; defined a private workspace layout and duplicate-resistant session index/IDs; softened first-use guide burden; aligned user guide with automatic-save behavior; added privacy/control wording; clarified narrative-only scoring when numeric anchors are unavailable; added a safe fallback for unverifiable time-sensitive clinical guidance; documented a public-release content/rights review gate.

## 1.1.0 — 2026-11-24
Added one-time learner setup and automated per-user profile/session/progress persistence when the host platform provides private persistent storage and write tools. Added explicit boundaries for shared workspaces, duplicate-safe session updates, verification, privacy, and portable fallback when file writes are unavailable. The package does not provide cross-platform synchronization or hosted storage.

## 1.0.0 — 2026-11-23
Initial modular package from Library master; untouched source included. Adapted the core into portable files while retaining master as full reference.
Review before institutional deployment and at least annually, or after material guideline/platform changes. Label local adaptations with owner and date.
