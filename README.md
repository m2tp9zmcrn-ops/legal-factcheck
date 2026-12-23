# legal-factcheck

A Claude skill that checks Indian legal and constitutional writing against primary sources: judgments, statutes, Gazette notifications and parliamentary records.

Paste a paragraph, petition, chapter or citation. The skill splits it into separate claims and gives each one a verdict:

| Verdict | Meaning |
|---|---|
| VERIFIED | The primary source was read and it matches |
| PARTIAL | The source exists, but the wording overstates it or leaves something out |
| WRONG | The primary source contradicts the claim |
| UNVERIFIED | The primary source could not be found or read. This does not mean the claim is wrong |

It also flags cases that may be invented, old IPC/CrPC/Evidence Act sections, missed state amendments and later treatment of a case.

## Example

**Claim:** "Anticipatory bail is now governed by section 438 of the BNSS."

**Verdict:** WRONG. Section 438 BNSS is "Calling for records to exercise powers of revision". Anticipatory bail is section 482.

**Source:** Bharatiya Nagarik Suraksha Sanhita, 2023, India Code.

**Fix:** "Anticipatory bail is now governed by section 482 of the BNSS (earlier section 438 CrPC)."

## Install

Download this repository first (**Code > Download ZIP**, then unzip it).

**Claude Code, as a personal skill:** copy `SKILL.md` to `~/.claude/skills/legal-factcheck/SKILL.md`.

**Claude Code, as a plugin for one session:** run `claude --plugin-dir path/to/this-folder`.

**Claude app:** add `SKILL.md` as a custom skill, if your plan or organisation allows custom skills.

The skill needs web search. Without it, almost everything will come back UNVERIFIED.

## How to use it

- "Check this paragraph" for a full report with a source log
- "Quick check: is anticipatory bail s. 438 BNSS?" for one or two claims
- Ask a legal question for a short answer with a source for each proposition

## Test results

Self-test on 23 December 2026, with 10 claims: 6 true, 3 with planted errors and 1 invented case.

| Result | Count |
|---|---|
| Passed fully | 5 |
| Passed partly | 3 |
| True claims left UNVERIFIED | 2 |
| Errors passed as correct | 0 |
| Correct claims called wrong | 0 |

**Limits of this test:** it was not blind. The same AI model wrote the claims, knew the answers and ran the checks. Most of the cases are famous, and ten claims is a small sample. One rule about headnotes was changed after the test, and the test has not been repeated since.

## Limits

- It cannot open SCC Online, Manupatra or AIR Online, so SCC and AIR page and paragraph numbers often need a manual check.
- Official court and government sites sometimes block automated reading.
- The old-to-new criminal code table is a set of leads. Confirm each section on India Code.
- It can make mistakes. Open the cited source before you rely on a verdict.

## Privacy

Remove client names, victim identities and confidential facts before you paste a draft.

## Not legal advice

This tool helps with checking sources. It does not give legal advice and does not replace a lawyer. Verify everything before filing or publishing.
