# Stakeholder Comms Skill for Claude Code

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill that applies Wes Kao's communication frameworks to sharpen stakeholder writing. It gives direct, blunt feedback on emails, memos, status updates, and proposals -- then rewrites them using 14 proven frameworks for concision, executive presence, and strategic communication.

## The 14 Frameworks

1. **Sales Before Logistics** -- sell the "why" before the "how"
2. **Most Obvious Objection (MOO)** -- anticipate and address pushback proactively
3. **Signposting** -- guide readers through your logic with power words
4. **Concision** -- density of insight per word, not just brevity
5. **Right Level of Confidence** -- match certainty to evidence
6. **Strategy Not Self-Expression** -- feedback that drives behavior change
7. **CDAF Delegation** -- Comprehension, Excitement, De-risk, Align, Feedback
8. **Framing Conversations Upfront** -- context before content
9. **Formatting Guidelines** -- less bold, fewer bullets, more clarity
10. **Question Behind the Question** -- surface the real concern
11. **Single-Minded Martyr** -- check if you're advocating for the company or for a win
12. **Practice Like It's Game Day** -- treat every message as a rep
13. **Managing Up / Share Your POV** -- recommend, don't just ask
14. **Observe, Assert, Validate (OAV)** -- proactive help instead of "How can I help?"

## Example

**Before:**
> "I've been doing some research on our user onboarding flow and talking to customers about their experience. There are some interesting patterns emerging. 80% of the 15 people I talked to mentioned they had trouble finding the import feature. One person said they almost churned because of it. I think there might be an opportunity to improve things."

**After:**
> "I recommend we redesign the first-run experience in Q3. User research revealed a critical onboarding issue: 80% of 15 customers interviewed struggled to find the import feature -- one nearly churned because of it. This addresses our highest churn risk and takes approximately 3 weeks of design + eng time. How does that sound?"

**What changed:** Unburied the lead, matched confidence to evidence (strong data deserves a firm recommendation), added a clear ask, and cut the thinking-out-loud preamble.

## Installation

```bash
cp -r stakeholder-comms/ ~/.claude/skills/stakeholder-comms/
```

## Usage

Once installed, you can:

- **Invoke directly:** Type `/stakeholder-comms` in Claude Code, then paste your draft
- **Ask naturally:** Ask Claude to review your email, memo, or message -- the skill activates automatically when it detects stakeholder communication

The skill will:
1. Give a blunt assessment of what's wrong
2. Name which frameworks are being violated
3. Provide a complete rewrite with before/after explanations
4. Generate a personalized before-send checklist

## Attribution

The communication frameworks in this skill are based on the work of [Wes Kao](https://www.weskao.com/), co-founder of Maven and executive communication expert. Her frameworks on concision, executive presence, and strategic communication have been distilled from her writing, including her newsletter [Wes Kao's Newsletter](https://newsletter.weskao.com/) and her course material on stakeholder management.

## License

MIT
