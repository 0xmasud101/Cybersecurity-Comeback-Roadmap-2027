# Learning Process (HTB Academy)

> Note: written from the sections I read in detail. Early sections (introduction, learning types, passive vs active learning, "Way of Thinking") are only listed, not summarized. Check them in the module.

## What it is

A module about *how* to learn, not what to learn. It covers the brain, goals, decisions, focus, fear and habits that help you keep going in a big field like security.

### Section-by-section lessons

| Section | Main lesson |
|---|---|
| The Brain | Learning changes the brain. Different skills grow different brain regions. |
| Theory of Thought | A thought links new information to what you already know. These links are called associations. |
| Conscious / Unconscious | A lot of thinking happens below awareness. Emotions show what you think subconsciously. |
| The Will | Decide what you want first. The path appears as you take steps. |
| The Goal | A goal must be clear and testable. A certificate is not the same as a skill. |
| Decision Making | Collect facts before deciding. Many limits are ones you set yourself. |
| Documentation | Know your reader. Aim for overview, structure, clarity. |
| Organization | Prepare first, then work. Pick a method that fits you. |
| Focus | Focus = what you think about. It follows your goal. |
| Attention | Attention = what you notice right now. It runs out, so measure your own span. |
| Comfort | A little stress helps. Outside your comfort zone you slow down, but mistakes are part of learning. |
| Obstacles | Fear, mindset, comparing yourself, pressure. Add "yet" to "I can't". |
| Questioning | Ask precise questions. Use the ROQ model. |
| Handling Frustration | Frustration is temporary. Train your tolerance on purpose. |
| Tracking progress | Keep a "start" list and a "keep learning" list. Small daily gains add up. |
| Not reviewed | Introduction, learning types, passive vs active learning, Way of Thinking. |

## Why it matters for security

- **Attacker use:** Pentesting and bug hunting mean long stretches of being stuck. Staying calm, asking precise questions and writing things down decides who keeps going.
- **Defender view:** Under stress people decide badly. Checklists, playbooks and clear notes help in incidents. Social engineering also works by adding fear and rush, so knowing how pressure works helps you spot it.

## Key commands / tools

| Command / Tool | What it does | Important flags |
|---|---|---|
| CherryTree | Note-taking app with a tree structure | n/a (GUI) |
| Flameshot | Screenshot tool with quick editing | n/a (check `flameshot --help` for options) |

## Example

**ROQ model** (Relationship-Oriented-Questioning), used on the question "What methods exist to access Windows remotely?"

| Part | In this example |
|---|---|
| Your position | You, wanting remote access |
| Object | Windows |
| Known | Methods you already know (e.g. WinRM, Remote Desktop) |
| Unknown | Methods you do not know yet |
| Gap found | Which Windows service would offer an unknown method |

If you cannot fill the model, the question is too vague. Make it more precise.

## Common mistakes / where people get stuck

- Copying answers to get the certificate. You skip the thinking that builds understanding.
- Giving up at the first hard topic, then calling it "failure."
- Asking vague questions like "How do I hack X?"
- Forcing focus when tired. Frustration grows.
- Treating "no one told me I can" as "I am not allowed." In real tests, **scope and rules of engagement are real limits**. Respect them.
- Believing the 1% rule literally. Real learning is not a straight line.

## Remember

- Clear goal first, path later.
- Be curious about what you do not know. Mistakes are data.
- Measure your own attention span and rest before frustration.
- Say "I can't do this **yet**."
- Write notes your future self can follow. Keep a start list and a progress list.
- 1.01 for 365 days is about 37.8 (check with a calculator). Consistency matters more than big bursts.
