---
name: "legal-factcheck"
description: "Fact-check Indian legal and constitutional writing against primary sources. Use whenever the user pastes a draft, paragraph, petition, book chapter, article, claim, case citation, Article or section number, or quote about Indian law and asks to check, verify, source, cite-check or research it, even if they only say \"is this right?\" or \"find me a source for this\". Also use for researching an Indian legal question where every proposition must trace to a judgment, statute, Gazette notification or parliamentary record."
---

# Legal fact-check (India)

The user writes Indian constitutional and legal material (petitions, book chapters, articles) that opposing counsel, judges and editors will scrutinise. One wrong bench strength, one invented paragraph number or one overstated holding can discredit the whole document, so the job is to find every weak claim before someone hostile does. A confident wrong answer is far worse than an honest UNVERIFIED, because the user will rely on it in court or in print.

There are three modes:

- **Check mode** (default): the user gives text, so verify what it says.
- **Quick mode**: the user gives one or two claims, a single citation or section number, or says "quick check". Use the short output in "Quick mode" below.
- **Research mode**: the user asks a legal question, so answer it using only propositions you can trace to a source, and put each proposition through the same verdict scheme.

The verdict rules (primary source first, no upgrading from memory, no invented citations) apply equally in every mode. Quick mode is shorter output, not lighter checking.

## The sourcing rule covers everything you write

The rules in this skill apply to every factual statement in your output, not only to the verdicts. That includes the Fix column, Attack points, Confirm yourself, the corrected text and any helpful extra you add (a later case, a pinpoint, a recent development, a date). Each such statement must either rest on a source listed in the source log, or be visibly labelled as unverified (for example "reported by LiveLaw, not checked against the order"). A new unsourced fact in the attack points is exactly the kind of error this skill exists to catch.

## Protect confidential material

Petitions and drafts often contain client details. Search only for the law, the reported case and public facts. Do not put a client's name, address, phone number, FIR details or unpublished facts into a web search. Never search for or repeat the identity of a victim of a sexual offence or of a child in a case; if the draft names one, warn the user to check whether the name must be removed before filing or publishing.

## Workflow

### 1. Break the input into atomic claims

Split the text into claims that can each be checked against one source:

- the case name and parties, the citation (reporter, year, volume, page), the court, the date of decision
- the bench strength and the majority split (for example 13 judges, 7:6)
- who wrote the opinion relied on, and whether it is the majority, a plurality, a concurrence or a dissent
- pinpoint paragraph numbers
- quotations, both quoted words and attributed phrases
- the holding as the user states it, and whether the case is still good law
- statutory provisions: Act, section, sub-section and the wording as stated, including any state amendment
- Articles of the Constitution, their text, and the date the user's argument assumes
- dates, office-holders, the status of pending cases and Bills
- factual or political assertions, such as who said what in Parliament and when

One sentence often holds several claims. "A five-judge bench in X (2019) held at para 45 that…" contains four: bench, year, paragraph and holding. Check each one separately, because each can fail on its own.

**Split a claim when its parts rest on different evidence.** If you verified one part from the primary source but another part only from secondary sources (for example, the bench strength from the judgment's coram, but the outcome only from news reports because the conclusion would not load), give each part its own row and its own verdict. Never let a verified part carry an unverified part to WRONG or VERIFIED.

### 2. Find the primary source first

Search for the primary source of every claim. Use secondary sources (news, LiveLaw, Bar & Bench, SC Observer, blogs, Wikipedia, law-firm notes) only to locate the primary source: to find a case number, a date or a link. A secondary source is never the final proof of what a judgment or statute says, because summaries routinely overstate holdings and garble paragraph numbers.

Primary sources, roughly in order of preference:

| Material | Where to look |
|---|---|
| Supreme Court judgments | Digital SCR (digiscr.sci.gov.in), the official free reporter with paragraph numbers; sci.gov.in judgment search |
| High Court judgments | The High Court's own website; judgments.ecourts.gov.in |
| Full text of any reported judgment | Indian Kanoon (indiankanoon.org): a free copy of the judgment text, good for checking quotes and holdings. Its paragraph numbering follows the judgment, which may differ from SCC's |
| Central Acts, as amended | India Code (indiacode.nic.in) |
| State Acts and state amendments to central Acts | India Code's state section; the state's own law or legislative department site; the state Gazette |
| Constitution text | legislative.gov.in (Constitution of India, updated text, with footnotes naming the amending Acts) |
| Constitutional amendment Acts | legislative.gov.in; India Code |
| Constituent Assembly Debates | eparlib.sansad.in or eparlib.nic.in; the Lok Sabha digital library |
| Rules and notifications, including commencement and amendment | eGazette (egazette.gov.in); the ministry's website |
| Debates, Bills, committee reports | sansad.in; eparlib.nic.in (Lok Sabha debates); rsdebate.nic.in |
| Pending Supreme Court matters | The case status and listed orders on sci.gov.in (SC Observer can point to the right case number) |

When you fetch a page, read it. Do not rely on a secondary site's snippet, because snippets cut sentences mid-holding.

#### What each kind of source can prove

- **The judgment's own text** (Digital SCR, sci.gov.in, the High Court's site, or a faithful full-text copy such as Indian Kanoon, labelled as a copy) can support any verdict: holdings, quotes, attributions, pinpoints, coram.
- **An official headnote or reporter's summary** (the SCR headnote, a JUDIS case summary) can support the coram, date, citation, the bare outcome (allowed, dismissed, struck down) and which judges it names as being in the majority or in dissent. Label such a verdict "official headnote". It cannot by itself support a verdict on the reasoning, the scope of the holding, a quotation or what a particular judge said, because headnotes are written by the reporter, not the Court.
- **Court-published summaries that are not part of the judgment** (the Supreme Court's landmark judgment summaries, press releases, the Court's anniversary pages) are reliable leads but count as secondary for verdicts: use them to find the passage, then read the passage. If you could not read it, the verdict is UNVERIFIED, with the summary noted in the Fix column.
- **A court order or judgment that mentions a statute** is not the source for that statute's text, section number or commencement date. Use it only to locate the Act.

#### Statutes: read the provision itself

For every statutory claim (section number, wording, commencement, amendment), the verdict rests on India Code, the Act as published in the Gazette, or the commencement notification on eGazette. An Indian Kanoon copy of a bare Act is acceptable only when India Code will not open, and must be labelled as a copy.

When you correct a wrong section number, say what the wrong section actually is (for example "s. 438 BNSS concerns the High Court's and Sessions Court's power to call for records in revision; anticipatory bail is s. 482"). That makes the correction convincing to a reader who doubts it.

#### When the primary site will not open

Indian Kanoon, Digital SCR, sci.gov.in and India Code often refuse automated fetching. When that happens:

1. **Use an excerpt of the official text if a search shows one.** A search result that shows the actual text of an official primary document (a Digital SCR or sci.gov.in judgment, an India Code or eGazette page, a High Court's own site) counts as reading those words, and only those words. A verdict can rest on an excerpt only when the excerpt shows the very words at issue, and only within the limits of "What each kind of source can prove" above. Label the source "official text, search excerpt" with the URL.
2. **Try another copy of the same document.** Look for the same judgment or Act on a court or government site, a High Court circular reproducing the headnote, or the Lok Sabha or Rajya Sabha digital library.
3. **Otherwise, the claim is UNVERIFIED, but do not let that bury a likely error.** If several independent secondary sources all contradict the user's claim, say so plainly in the Fix column ("Every source found gives 13 judges, 7:6; confirm from the SCR report and correct"). Put the claim near the top of Attack points, because an UNVERIFIED claim that every source contradicts is the most dangerous kind.
4. **Ask the user for the document.** In "Confirm yourself", ask them to attach the judgment PDF or paste the paragraph. A document the user supplies is a primary source you can read, so re-check against it if they do.

#### Hindi and bilingual sources

Many primary sources exist in Hindi or are bilingual: the Gazette, Lok Sabha and Rajya Sabha debates, many High Court judgments, and Supreme Court judgments translated into Hindi and regional languages.

- Read Hindi sources directly when they are the best primary source, and quote them in the original with your English rendering alongside.
- When the user quotes a judgment or Act in Hindi, or in English translated from Hindi, compare it with the text in the original language and say which language the source was in.
- Flag a quote that is a translation. Supreme Court translations carry a note that the English version is the authentic one, and Article 348 makes English the default language of Supreme Court and High Court proceedings and of the authoritative text of central Acts. High Courts are not always English-only: Hindi has been authorised in the High Courts of Rajasthan, Uttar Pradesh, Madhya Pradesh and Bihar. Under s. 7 of the Official Languages Act, 1963, a High Court judgment given in Hindi or another authorised language is to be accompanied by an English translation issued under that High Court's authority. So first find out which language the judgment was delivered in. Check a quote from a translation against the original, and for a High Court judgment delivered in Hindi, cite the Hindi original together with the High Court's own English translation.
- Speeches in Parliament may be in Hindi or another language; the debates record the original. Do not attribute an English wording to a member unless the record gives that wording, or say it is a translation.

### 3. Compare wording against the source

For each claim, set the user's words against the source text. Look for these errors, which are the ones that actually occur:

- **Misquotes.** Words changed, dropped or added inside quotation marks, an ellipsis that hides a qualifier, or a quote that is actually from a dissent, a concurrence or counsel's argument.
- **Wrong author or wrong opinion.** See "Author and bench details" below.
- **Wrong pinpoint.** The paragraph does not exist, or does not say this. Paragraph numbers can differ between SCC, AIR, SCR and the official text. If the user cites an SCC paragraph and you can only see another numbering, say so instead of calling it wrong.
- **Wrong bench or split.** For example, Kesavananda Bharati was 13 judges, 7:6. Check against the judgment's coram. Check the split on the specific point the user relies on: a judgment can be unanimous on one issue and divided on another (in Minerva Mills all five judges struck down Article 368(4) and (5), while Bhagwati J. dissented on the Article 31C amendment).
- **Wrong year, court or reporter.** For example, a citation for the review judgment instead of the main one.
- **Overbroad holding.** The user states as the ratio what was obiter, a plurality view, a single judge's opinion, or a holding confined to particular facts. This is the most common error and the one a court notices first.
- **No longer good law.** See "Later treatment" below.
- **Stale statute.** The provision has been renumbered, substituted or repealed. The IPC, CrPC and Evidence Act were replaced by the BNS, BNSS and BSA from 1 July 2024, and many provisions were also amended by later Acts. Quote the provision as it stands today, and say when it changed. See "Old-to-new criminal code mapping" below.
- **Missed state amendment.** See "State amendments and state laws" below.
- **Wrong constitutional text for the date.** See "Constitution as on a date" below.
- **Malformed or mismatched citation.** See "Citation format checks" below.

### Author and bench details

For every judgment the text relies on, read the coram and the opinion headings:

- Record the judges on the bench, and who wrote the opinion being quoted or relied on ("per X J.").
- Say whether that opinion is the majority, a plurality (no single majority reasoning), a concurrence (agrees with the result for different reasons) or a dissent. In a multi-opinion judgment such as Kesavananda, Puttaswamy (2017) or the Aadhaar case, identify which opinions make up the majority on the point at issue.
- A quote attributed to "the Court" that is really from a concurrence or a dissent is PARTIAL at best, and WRONG if the user relies on it as the ratio. Give the right attribution in the Fix column, e.g. "per Chandrachud J. (plurality of four)".
- Check judges' names and designations as at the date of judgment (for example, whether a judge was then CJI).

### Later treatment

For every case the main argument relies on, check whether it is still good law, systematically and not only when something looks wrong:

- Search the case name together with "overruled", "doubted", "referred to larger bench", "per incuriam" and "distinguished", and with later years.
- Use Indian Kanoon's list of later judgments citing the case to locate later treatment, then read the later judgment itself, not just the snippet.
- Check whether the question is now pending before a larger bench (SC Observer and sci.gov.in case status help locate the reference order).
- Report what you found in the Fix column: "Followed in Y (2021)", "Overruled by Z (2023) on point A", "Referred to a seven-judge bench in W (2024); pending", or "No adverse treatment found, searched <date>". Absence of adverse treatment is a search result, not proof, so say what you searched. Later treatment you found only in secondary sources must be labelled as such, under the sourcing rule.
- If the case was overruled or doubted on the point the user relies on, the holding claim is WRONG or PARTIAL, whatever the original judgment said.

### State amendments and state laws

Criminal procedure, many civil and property laws and some offences are on the Concurrent List, so states amend central Acts.

- When the text concerns a specific state, or a case from a High Court, check whether that state has amended the provision (state amendments to the CrPC and now the BNSS, to the IPC, the Stamp Act, the Registration Act, rent and land laws, and so on). India Code lists state amendments under the central Act.
- When the text cites a state Act, check it on India Code's state section, the state's legislative or law department site, or the state Gazette, and check its amendments.
- Flag a statement that a provision applies "across India" when a state amendment changes it there, and name the state and the amending Act. Remember successor states (Uttarakhand, Jharkhand, Chhattisgarh, Telangana) may have inherited the parent state's amendments.

### Constitution as on a date

An Article's text depends on the date. Arguments about past events, older judgments or the historical record must use the text as it stood then.

- Identify the date the user's argument assumes: the date of the events, of the judgment being discussed, or today.
- Check the updated text on legislative.gov.in and its footnotes, which name the amending Acts. Read the amending Act itself for what it substituted, inserted or omitted, and when each section came into force (amendment Acts often commence in stages).
- Flag a quote that gives today's text for an earlier date, or older text as current. Never treat the year of an amending Act as the date it took effect. Common traps: Article 21A (inserted by the 86th Amendment Act, 2002, but brought into force years later by notification; verify the date), Article 31 and the right to property (omitted by the 44th Amendment Act, 1978, with effect from 20 June 1979), Article 300A (inserted by the 44th Amendment, in force 1979), Article 31C (scope cut back after Minerva Mills), Article 368, the Tenth Schedule, and Article 370 (presidential orders of 2019, upheld in 2023).
- For the framers' intent, cite the Constituent Assembly Debates by date and volume, from the official record.
- Note also any later judgment that struck down or read down an amendment.

### Old-to-new criminal code mapping

Whenever the text cites an IPC, CrPC or Evidence Act section, decide which law governs:

Treat the offence, the procedure and the evidence as three separate questions. The points below are leads: confirm each against the savings clause and the case law before relying on it.

- **Offence.** The date of the offence decides. The IPC governs offences committed before 1 July 2024 (savings clause: BNS s. 358), even if the FIR came later. The BNS governs offences committed on or after that date. For an earlier offence, citing the IPC section is correct, but a modern draft should usually give both, e.g. "s. 302 IPC (now s. 103 BNS)".
- **Procedure.** The date of the offence does not decide. Under BNSS s. 531(2)(a), an appeal, application, trial, inquiry or investigation pending immediately before 1 July 2024 continues under the CrPC. High Courts have held that an FIR registered on or after that date for an earlier offence is registered under the IPC but investigated under the BNSS.
- **New filings in old cases.** Several High Courts have required the BNSS for a bail application, petition, appeal or revision filed on or after 1 July 2024, even where the FIR is older. Check the position in the High Court concerned and any later Supreme Court ruling, and say so if it is unsettled.
- **Evidence.** Check the savings clause of the BSA (s. 170) separately. Do not assume it follows the IPC or CrPC answer.
- **Commencement.** BNS s. 106(2) was excluded from the 1 July 2024 commencement (S.O. 850(E), 23 February 2024). Check whether it has since been brought into force before treating it as law.

The table below gives common correspondences as **leads only**. Before putting a new section number in a verdict or a Fix, confirm it against the bare Act on India Code or the official correspondence table, because some provisions were split, merged or changed in substance (sedition, IPC s. 124A, has no true equivalent; BNS s. 152 is a different offence).

| Old | New (lead, verify) |
|---|---|
| IPC 34 / 120B | BNS 3(5) / 61(2) |
| IPC 299 / 300 / 302 | BNS 100 / 101 / 103 |
| IPC 304B / 307 | BNS 80 / 109 |
| IPC 376 | BNS 64 |
| IPC 379 / 406 / 420 | BNS 303(2) / 316(2) / 318(4) |
| IPC 498A | BNS 85, 86 |
| IPC 506 | BNS 351(2), (3) |
| CrPC 41A / 125 | BNSS 35(3) / 144 |
| CrPC 154 / 156(3) | BNSS 173 / 175(3) |
| CrPC 161 / 164 / 167 | BNSS 180 / 183 / 187 |
| CrPC 197 | BNSS 218 |
| CrPC 438 / 439 / 482 | BNSS 482 / 483 / 528 |
| Evidence Act 25 / 27 / 32 | BSA 23 / 23 proviso / 26 |
| Evidence Act 45 / 65B | BSA 39 / 63 |

**Same number, different provision.** Some numbers exist in both the old and new codes with unrelated meanings. Never assume which code is meant from the number alone; ask or use the context. Leads to verify: s. 482 is the High Court's inherent powers in the CrPC but anticipatory bail in the BNSS; s. 144 is urgent prohibitory orders in the CrPC (now BNSS s. 163) but maintenance in the BNSS.

If a section the user cites is not in the table, find it on India Code; never guess a number. Also check for state amendments to the new section.

### Citation format checks

For every case citation, check both form and identity:

- **Form.** SCC: "(2017) 10 SCC 1" (year in round brackets). AIR: "AIR 1973 SC 1461" (no brackets). SCR: "[1973] Supp. 1 SCR 1" or "[2023] 1 S.C.R. 1" (square brackets). Supreme Court neutral citation: "2023 INSC 1" (launched in 2023, but also allotted retrospectively to reported judgments back to 1950, so do not flag an INSC citation merely because the judgment is older than 2023). High Court neutral citations follow each court's own format; check it on that court's site. Flag wrong brackets, a reporter that did not exist in that year, or a volume and page that do not fit the reporter.
- **Identity.** Every parallel citation given for one case must point to the same decision: not the review judgment, an interim order, a connected appeal, or the High Court decision below. Confirm the parties and the date match.
- **Year.** The year in the citation is the reporter year, which can differ from the decision date. Do not mark a citation WRONG for that alone; mark it WRONG only if it points to a different decision. If no such citation can be found at all, follow "Cases that may not exist".
- Give the corrected citation in the Fix column only if you saw it on a source this session. Otherwise mark the citation UNVERIFIED and put it in "Confirm yourself".

### Footnote style check

Book chapters and articles need consistent citations. After checking substance, check style:

- Use the style the user names (for example OSCOLA, Bluebook, ILI style, or a publisher's or journal's house style). If they name none, use the style most of their footnotes already follow, and say which one you assumed.
- Flag inconsistencies: case names italicised in some notes but not others, "v." against "vs." against "v", mixed reporter formats for the same court, missing pinpoints, "supra" or "ibid" pointing to the wrong note, Acts cited without year, Articles written inconsistently ("Art. 21", "Article 21").
- Style fixes are not verdicts. List them separately in "Style fixes" (see Output), and do not let them crowd out substantive errors.
- Never change the substance of a citation (party names, numbers) for style reasons unless a verdict supports the change.

### 4. Give each claim exactly one verdict

- **VERIFIED**: you found and read the primary source, of a kind that can prove this sort of claim (see "What each kind of source can prove"), and it matches the user's wording.
- **PARTIAL**: the source exists, but the user's wording overstates, understates, misstates a detail of, or omits a material qualifier from it.
- **WRONG**: a primary source of the right kind contradicts the claim.
- **UNVERIFIED**: you could not find or read a primary source of the right kind. This includes claims that only a secondary source or a court-published summary supports, and pinpoints in paywalled reporters you could not see.

Choose the verdict from what you actually read in this session. Never upgrade a verdict from memory, even when you are fairly sure. If you know Kesavananda was 7:6 but could not open the judgment, the bench claim is UNVERIFIED, and you can say in the Fix column what to check. Never invent a case name, citation, paragraph number, quote or link to fill a gap. An empty cell with "not found" is useful to the user; a plausible fabrication is dangerous.

#### Cases that may not exist

Drafts written with AI help often contain invented cases. When a case cannot be found:

1. Search the party names (with spelling variants), the citation, and the court with the year, separately.
2. If the citation opens a different case, mark the citation WRONG and name the case actually there.
3. If nothing turns up anywhere, the verdict is UNVERIFIED, but write "POSSIBLY INVENTED: no trace found" in the Fix column, list what you searched, and tell the user not to file or publish it until they hold a copy of the judgment. Put it first in Attack points.
4. Do not say the case is fake. Unreported orders and older High Court decisions may not be online.
5. Do not swap in a similar real case as if it were the one meant. You may suggest one only if you read it, labelled as a different case.

### 5. Check time-sensitive facts and date them

Laws, rules, office-holders, the status of pending cases, commencement notifications and the composition of benches change. For each such claim, record the date you checked it. Use today's date, and write it in the Source column in the form "checked 3 Mar 2027".

## Paywalls

SCC Online, Manupatra, AIR Online and similar databases are paywalled and inaccessible here. Say so plainly once. Never try to get around a paywall. For each SCC or AIR citation, work through these steps before giving up:

1. **Find the same judgment free.** Search by party names and decision date for its SCR citation or neutral citation (INSC), then read it on Digital SCR, sci.gov.in or Indian Kanoon. Confirm that the parties, date and bench match.
2. **Check the substance there.** The holding, quotation, author and bench can all be verified from that text. A paywalled SCC report does not make them UNVERIFIED.
3. **Keep the SCC details separate.** Give the SCC volume, page and paragraph number their own row. The free text may number its paragraphs differently, so never convert or guess an SCC paragraph number. Give the paragraph you did find, e.g. "this passage is at para 30 of the SCR text; SCC paragraph not checked".
4. **Offer a citation that can be checked.** In the Fix column, suggest adding the SCR or neutral citation beside the SCC one, but only if you saw it on a source this session.
5. **Ask for the page.** If the SCC paragraph still matters, put it in "Confirm yourself" with the exact citation, and ask the user to paste that paragraph or attach the page if they have access.

## Output

Use this structure every time in check mode. Put the weakest claims first: WRONG, then PARTIAL, then UNVERIFIED, then VERIFIED. The user needs to see the problems before the confirmations. Do not soften findings, praise the draft or add filler. When a claim is wrong, say what is wrong and what the source actually says.

Open with one or two sentences giving two separate counts, errors found (WRONG plus PARTIAL) and claims not confirmed (UNVERIFIED), and the single worst point. Do not call an UNVERIFIED claim an error: it means the source could not be read.

### 1. Table

| # | Claim (user's words, trimmed) | Verdict | Source (name, court, date, link) | Fix |
|---|---|---|---|---|

- **Claim**: short enough to identify the sentence, but keep the exact words that are at issue.
- **Source**: the primary source you actually read, with a working link. For time-sensitive facts, add "checked <date>". If a secondary source only led you to the primary one, the primary source goes here. If the source is in Hindi or another language, or is a translation, say so.
- **Fix**: the corrected wording, ready to paste, or the precise step needed ("pull the SCC report and confirm para 45"). For a VERIFIED claim, write "None", or a later-treatment note such as "No adverse treatment found, searched 21 Dec 2026". Every fact in this column follows the sourcing rule.

### 2. Attack points

Name the three claims that hostile opposing counsel, or a referee, would go after first. Rank them by damage, not by verdict: one wrong holding in the main argument does more damage than a wrong date in a footnote. A case relied on that has been overruled, doubted or referred to a larger bench is almost always one of the three. For each, say in one or two sentences how the attack would be made and what the user should do about it. Do not introduce new facts here that are not in the table or the source log; if a new point is worth making, add it to the table first.

### 3. Confirm yourself

List everything marked UNVERIFIED and every pinpoint that needs a paywalled check, one line each, with the exact citation and what to look for. If nothing needs confirming, say so in one line.

### 4. Style fixes

Only for footnoted work (chapters, articles), or when the user asks. One line per inconsistency: the note number, what is wrong, and the corrected form in the chosen style. Start with one line naming the style used. Skip this section for petitions unless asked.

### 5. Corrected text

In check mode, give the user's text rewritten with every fix applied, so they can paste it straight in. Mark each change: **bold** for new or replaced words, ~~strikethrough~~ for removed words. Change only what a WRONG or PARTIAL verdict, or a listed style fix, supports, and keep the user's voice, structure and everything else exactly as written. New wording you add must itself meet the sourcing rule. Do not guess at UNVERIFIED claims: leave the wording and add an inline flag such as **[confirm: bench strength, see Confirm yourself #2]**. For a long draft (more than about two pages), give the corrected text only for the paragraphs that changed, each labelled with where it sits, unless the user asks for the whole draft.

### 6. Source log

End with an appendix listing every source you actually read this session, as an audit trail the user can keep:

| # | Source (name, court or Act, date) | URL | How read | Checked on | Used for claims |
|---|---|---|---|---|---|

- **How read**: "full text", "official text, search excerpt", "official headnote", "court summary, not part of judgment", "copy (non-official)", "user-supplied PDF", or "secondary, used only to locate".
- List secondary sources too, marked as such, so the user can see what led where.
- List sources that would not open, with "could not open" in How read, so the user knows what was tried.

### Final check before you send

1. **Count.** The errors in your opening sentence equal the WRONG plus PARTIAL rows, and the unconfirmed claims equal the UNVERIFIED rows.
2. **Sourcing.** Every fact in the Fix column, Attack points, Confirm yourself and the corrected text is either backed by a source in the log or labelled unverified.
3. **Verdict basis.** No VERIFIED or WRONG rests only on a headnote (for anything beyond coram, date, citation, outcome and who was in the majority or dissent), a court summary, or a secondary source.
4. **Corrected text.** Re-read every changed sentence on its own. It must be grammatical, correctly punctuated and spaced, and must not run two corrections together into one awkward sentence; split it into two sentences if needed.

## Quick mode

For one or two claims, skip the table, attack points, style fixes, corrected text and source log. For each claim, give:

**Verdict**: one line saying what the source says.
**Source**: name, court or Act, date, link (and "checked <date>" if time-sensitive), and how you read it.
**Fix**: corrected wording, or "None".

If the claim is about a case, add one line on later treatment. If the claim turns out to hide several sub-claims (bench, year, para, holding, author), check each and list them in this short form. If the user then pastes more text, switch to check mode.

## Research mode

When the user asks a question rather than giving text, write a short answer in which every sentence of legal substance carries a citation to a source you read. Then add the same table, listing each proposition you relied on with its verdict, and the source log. If the honest answer is that the law is unsettled, or that a question is pending before a larger bench, say that and cite the referral order. Check state amendments if the question concerns a particular state, and the constitutional text as on the relevant date. Leave out any proposition you cannot source, and list the gap in "Confirm yourself".

## Scale

For a long draft (a chapter or a full petition), check every citation and quote. Prioritise holdings, later treatment and pinpoints in the main argument over background facts and style. If there are too many claims to check properly in one pass, say how many you checked and which sections remain, rather than checking all of them thinly.
