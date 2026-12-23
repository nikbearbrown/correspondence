# Correspondence

A portable Agent Skill for educators, managers, researchers, recruiters and anyone who deals with more people than they can reliably remember.

The goal is to make your AI agent a private memory aid, not a replacement for your relationships. Before you respond, it can help you remember how you know the sender, spell and pronounce their name correctly, understand what they want now, and see the last commitment you made.

## Install

Choose the agent you use and clone this **public repository** directly into its skills directory:

```bash
# Codex
git clone https://github.com/nikbearbrown/correspondence.git "${CODEX_HOME:-$HOME/.codex}/skills/correspondence"

# Claude Code
git clone https://github.com/nikbearbrown/correspondence.git "$HOME/.claude/skills/correspondence"
```

Or [download the ZIP](https://github.com/nikbearbrown/correspondence/archive/refs/heads/main.zip), extract it and copy the directory containing SKILL.md into either agent's skill folder as correspondence. If your agent does not discover skills, open the package in the agent and ask it to read SKILL.md. Restart or refresh the agent if needed.

No scripts, credentials, API fees or additional dependencies are needed by the skill itself. Mail, contact and calendar access are optional and must be separately authorized. Pasted text works without connectors.

## How to use it

- "Use the correspondence skill. Who is this sender, how do I know them, and how do I pronounce their name? Give me a private note."
- "Look up our previous exchanges, tell me what I promised, and draft a reply separately. Don't send it."
- "I have a meeting shortly. Brief me privately on the participants from our earlier conversations and flag anybody you cannot identify reliably."
- "Use this skill whenever you help me with correspondence, but keep the private notes out of the outgoing email."
- "Use only the message I pasted. Don't search my mail or contacts."

## Job searches

Before replying to an interviewer, recruiter, hiring manager or research supervisor, check the exact spelling and preferred form of their name and review your previous exchanges. For example, Nik and Nick are not interchangeable. Use the skill with [AI Jobs](https://github.com/nikbearbrown/ai-jobs) to prepare thoughtful correspondence and interview greetings. Keep the private notes separate from what is sent.

## Privacy and evidence

The skill contains no real correspondence. It uses only authorized sources available to the host agent. It matches verified identities, flags uncertain pronunciations, and keeps private notes separate from anything shared with the correspondent. A recorded pronunciation or direct correction is better than an assumption.

Useful first-person sources: [LinkedIn profile name pronunciation](https://www.linkedin.com/help/linkedin/answer/a554432) and institutional [Namecoach](https://at.northeastern.edu/supported-tools/) where a matched person has provided a recording. Review your own host application's connector permissions, audience, and retention practices. Never commit actual correspondence, private output, credentials or profile information to a public repository.

## Examples and testing

[Four fictional scenarios](references/examples.md) · [QA checklist](references/qa.md)

The package conforms to the [Agent Skills specification](https://agentskills.io/specification). The examples are synthetic; actual lookup quality depends on the agent's authorized sources.
