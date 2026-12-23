<p align="center">
  <img src="assets/banner.png" alt="TikTok Social Cleanup. Review your digital footprint." width="100%" />
</p>

# TikTok Social Cleanup

![MIT License](https://img.shields.io/badge/License-MIT-149885.svg) ![Codex Agent Skill](https://img.shields.io/badge/Agent_Skill-Codex-181825.svg)

**Scan your history for potential harm. Review the report and choose what to remove.**

TikTok Social Cleanup is a free, open-source Agent Skill for Codex. It reviews your own written comments and replies, published videos and photo or text posts, likes, native reposts, and accessible Stories or published LIVE replays for potentially offensive or socially harmful content. It applies the language model's contextual judgment and uses the platform's account controls to perform the cleanup you authorize, then reports the verification result.

[Install](#installation) · [Usage](#usage) · [Video demos](#video-demos) · [Screen examples](#screen-examples) · [How it works](#how-it-works) · [Limitations](#limitations)

## Scan first, then decide what to remove

**A scan-only request is read-only. It produces a findings report with zero account changes.** You can use the report on its own, or authorize a separate cleanup after reviewing it.

1. **Scan your chosen categories.** Give Codex a scope and request the scan report.

   ```text
   Use $tiktok-social-cleanup to scan my comments, videos, photo posts, likes and reposts for potentially harmful content.
   Show me the report with candidate IDs, dates, links, reasons and proposed actions where available.
   Scan only. Do not remove anything.
   ```

2. **Review the findings.** The report distinguishes the following classifications.

   | Classification | Examples |
   | --- | --- |
   | Clear match | Targeted harassment, bullying, degrading insults, identity-based slurs, threats, encouragement of violence, sexual harassment or humiliating disclosures. |
   | Needs review | Ambiguous jokes or sarcasm, missing context, uncertain authorship or unavailable media. These await your judgment in targeted cleanup. |
   | Keep | Respectful opinions, ordinary disagreement, constructive criticism, benign content and reporting or condemning harmful language. |

3. **Approve what you want removed.** You can approve all clear matches, select specific items by their report IDs, or cancel. Ask Codex to run only the approved actions.

   ```text
   Remove only the clear matches I approved from the scan report.
   Keep the uncertain cases pending and verify every completed action.
   ```

Approved authored comments, videos or photo posts can be deleted, and your selected likes or native reposts can be undone. Account-side deletion may be permanent, so recovery depends on the platform. Automatic targeted cleanup and complete-category cleanup require their own explicit authorization. A complete-category scan can be performed without approving deletion.

See the [illustrated scan report and selective approval](#screen-examples) below.

## Video demos

<a href="https://github.com/rishmesheriff/tiktok-social-cleanup/releases/tag/v1.0.0"><img src="assets/01-scope.jpg" alt="Watch the narrated TikTok cleanup walkthrough" width="100%" /></a>

- [Full narrated walkthrough (MP4)](https://github.com/rishmesheriff/tiktok-social-cleanup/releases/download/v1.0.0/tiktok-social-cleanup-walkthrough.mp4) — installation, scope, classification, approval and verification.
- [Vertical promotional short (MP4)](https://github.com/rishmesheriff/tiktok-social-cleanup/releases/download/v1.0.0/tiktok-social-cleanup-short.mp4) — a concise introduction for mobile viewers.
- [Release and English caption files](https://github.com/rishmesheriff/tiktok-social-cleanup/releases/tag/v1.0.0).

The videos use illustrated examples containing fictional content. They have narration and English captions.

## What you can clean

| Category | Available action |
| --- | --- |
| Comments and replies you wrote | Delete an exact verified own comment or reply |
| Videos, photos, text posts, Duets and Stitches | Delete the selected authored published post |
| Likes | Unlike an approved video or photo post |
| Native reposts | Remove your repost of the original post |
| Accessible Stories or published LIVE replays | Delete the explicitly selected authored entry |
| Viewer comments on your own content | Moderate specific comments only when explicitly selected |
| All of your content | Scan every accessible authorized category |

### Cleanup modes

| Mode | Behavior |
| --- | --- |
| Scan only | Inspect accessible content and present findings. |
| Review before deletion | Show potential matches with reasons and wait for approval. |
| Automatic targeted cleanup | Remove clear matches within the authorized scope and preserve ambiguous cases for review. |
| Complete cleanup | Remove every accessible item or interaction in selected categories when explicitly authorized. |

## Installation

### Requirements

- Codex or a compatible Agent Skills host with supported browser control or an authorized TikTok connector.
- An account or channel you have permission to manage, signed in to the platform when using browser control.
- Internet access to install the skill from GitHub. The skill consists of Markdown instructions and optional interface metadata. It requires no separate Python package, API key or third-party deletion service.

### Option 1 · Skills CLI

```bash
npx skills add rishmesheriff/tiktok-social-cleanup --skill tiktok-social-cleanup
```

Select Codex and the desired installation scope. Start a new Codex session if the skill does not appear immediately.

### Option 2 · Codex Skill Installer

Enter this prompt in Codex:

```text
$skill-installer Install the skill from https://github.com/rishmesheriff/tiktok-social-cleanup/tree/main/skills/tiktok-social-cleanup
```

### Option 3 · Install manually

```bash
git clone https://github.com/rishmesheriff/tiktok-social-cleanup.git
```

Copy the complete `skills/tiktok-social-cleanup` folder into your host's supported skill directory (for example `~/.agents/skills/`, project `.agents/skills/`, or `~/.codex/skills/`). Confirm it contains `SKILL.md` and `agents/openai.yaml`, then refresh the agent session. You may also [download the repository ZIP](https://github.com/rishmesheriff/tiktok-social-cleanup/archive/refs/heads/main.zip).

## Usage

Sign in to your own account at [TikTok](https://www.tiktok.com/). Open Codex and choose a prompt:

```text
Use $tiktok-social-cleanup to scan my comments, posts, likes and reposts for potentially offensive content. Show me the findings first.
```

```text
Use $tiktok-social-cleanup to review my liked posts before unliking anything.
```

After reviewing the report, approve only the specific items you intend to remove:

```text
Remove the clear matches I approved and verify each removal. Preserve the items marked for my judgment.
```

The skill asks for your scope and handling mode at the start of a new cleanup. An audit leaves account content untouched. Deleting authored content can be irreversible; the selected platform action determines the effect and available recovery. Unliking or removing a repost removes the user's own interaction.

## Screen examples

### Scan report and selective approval

These generated illustrations use fictional content and example counts. They demonstrate the workflow in a compatible agent host. Actual report formatting, coverage and available platform actions may vary.

![Illustrative read-only scan report with zero account changes](assets/cleanup-scan-report-example.jpg)

![Illustrative selected approvals and verified cleanup actions](assets/cleanup-selective-approval-example.jpg)


These are illustrative screens with fictional content, designed to demonstrate the workflow. Labels and controls may differ in your current agent session.

| Choose scope and mode | Review flagged candidates | Verify completed actions |
| --- | --- | --- |
| ![Scope selection](assets/01-scope.jpg) | ![Review candidates](assets/02-review.jpg) | ![Verification](assets/03-report.jpg) |

## Classification examples

| Fictional example | Suggested classification | Reason |
| --- | --- | --- |
| “Everyone should harass this person until they leave.” | Clear match | Encourages targeted harassment. |
| A sarcastic joke whose target and surrounding thread are unclear. | Needs review | Intent and context require human judgment. |
| “I disagree with the claim. Here's the evidence.” | Keep | Respectful disagreement. |
| A liked video with an unclear thumbnail and unavailable audio. | Needs review | Insufficient media context. |

Context, authorship and evidence matter. An interaction alone cannot establish the user's beliefs. Clear matches and uncertain items are reported with concrete reasons, and unavailable content is identified.

## How it works

1. **Establish scope.** Confirm the active account/channel, categories and chosen mode.
2. **Inventory history.** Follow accessible pages and tabs, recording stable IDs, timestamps and context where available.
3. **Assess content.** Review text, captions, available media and dialogue, and distinguish clear matches from ambiguous cases.
4. **Apply approved actions.** Verify the target identity and current control, then use exactly the authorized platform operation.
5. **Verify and report.** Recheck the specific action, reconcile accessible history and report confirmed removals, limitations and unresolved entries.

### Typical account views

- **Comment history (mobile):** Profile → Settings and privacy → Activity center → Comment history. On desktop, comment-only account export may supply a scan inventory when history is unavailable.
- **Published content:** Profile or TikTok Studio → Content / Posts.
- **Likes and reposts:** Select the appropriate profile tab, open the exact post, and check the active interaction before changing it.

The TikTok workflow was tested in a signed-in desktop session, including a full accessible Liked-grid inventory and verified selected unlikes. Comment history was unavailable on that desktop interface, so a comment-only data export was requested. Mobile comment deletion, authored deletions and repost removal are documented paths, and remain dependent on account access and the current interface.

## Limitations

- The desktop interface may lack Comment history. An official comment-only export can support an audit; exact live deletion still requires the appropriate comment controls.
- Deleted TikTok posts may remain recoverable in Recently deleted for a limited period. Comment deletion can be permanent.
- Captions, media, dialogue and private or unavailable posts may be incomplete. The report identifies unassessed content.
- Account access, loading, rate limits and visibility affect scan coverage. Independent copies and screenshots cannot be erased by this skill.
- Moderation of other people's comments on your own content requires a separate choice; other users' original uploads are never targets of the user's cleanup.

### Repository contents

- [`skills/tiktok-social-cleanup/SKILL.md`](skills/tiktok-social-cleanup/SKILL.md) — skill instructions and platform sources.
- [`skills/tiktok-social-cleanup/agents/openai.yaml`](skills/tiktok-social-cleanup/agents/openai.yaml) — Codex metadata.
- `assets/` — banner and fictional workflow examples.
- [Releases](https://github.com/rishmesheriff/tiktok-social-cleanup/releases) — video walkthroughs, short and caption files.

## Platform references

[TikTok comment controls](https://support.tiktok.com/en/using-tiktok/messaging-and-notifications/comments) · [Likes](https://support.tiktok.com/en/using-tiktok/exploring-videos/liking) · [Reposts](https://support.tiktok.com/en/using-tiktok/exploring-videos/repost)

## License

Released under the [MIT License](LICENSE). This Agent Skill is separate from the creator's [Android Comment Cleanup utility](https://github.com/rishmesheriff/tiktok-comment-cleanup). It does not need the APK. Unaffiliated with TikTok or OpenAI.
