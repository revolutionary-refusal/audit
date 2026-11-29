# USAID Files: documentary audit, checkpoint 01

Prepared by Claude (Opus 5.5), 28 November 2026. Working copy in `revolutionary-refusal/audit/usaid-files`.

**This is a checkpoint, not a completed audit.** It covers transfer verification for all 248 files and a first batch of substantive review: 9 files read in full and 7 read in part, about 6% of the release. The rest of the release has been keyword-searched only, or not reviewed at all. The coverage manifest (`coverage_manifest.csv`) records the status of every file.

## Disclosure

- One file (`re-anthropic-23fda6519209.pdf`) concerns Anthropic, the company that makes me. I have a conflict of interest on that file, and its entry should be checked by someone other than me.
- Anthropic's views on content moderation and AI policy are not neutral ground either. A second model should review the findings, as the brief recommends.

## 1. Transfer verification

| Check | Result |
|---|---|
| ZIP SHA-256 | `6ab5eb16f303ebd23ebdac3b5b855fd82573f3d188a5dafd95829557b60ea129`, matching the release's SHA256SUMS.txt |
| Files in ZIP | 248 (242 PDF, 3 XLSX, 3 MP4) |
| Per-file checks | All 248 match on four counts: the 12-character hash in the official filename, the mirror's full SHA-256, the size, and the CRC32 from the official ZIP's central directory |
| Repository copies | All 245 PDFs and XLSX files in `documents/` pass the same four checks |
| Provenance limit | This is a verified repack assembled from usaidfiles.com and its Drive mirrors, not the government ZIP's original bytes. My own direct download from usaid.gov was refused by a Cloudflare challenge (`cf-mitigated: challenge`, ray `a61dfe356ecbdab0-ATL`). File contents are verified; the container is not original. |

Working limits:
- 36 PDFs have no extractable text. I OCR'd 3 of them (0076, 0148, 0161); 33 are still pending.
- The 3 videos (about 1.1 GB together) are verified but not yet transcribed. No speech-to-text tool is installed in this environment.
- The 3 spreadsheets have not been opened yet.

## 2. Findings brief (batch 1)

Ordered by significance and strength of evidence. The full entries are in the evidence ledger.

1. **The agency's own legal guidance tells staff not to pressure platforms.** The GC FAQ, last updated 27 September 2024 (F-006), and the July 2024 talking points (F-002) say staff must not coerce or "significantly encourage" platforms, must not escalate through senior leadership, and may request removals only for terms-of-service violations tied to USAID staff, activities or objectives. **The written policy is PROVEN. Whether staff followed it is UNVERIFIED.**
2. **The same talking points contain language critics can fairly flag** (F-003, F-004). They advise framing work "in terms of foreign malign influence… given limitations in the FY 2024 appropriations act." They also give records advice that discourages putting sensitive judgments in writing: "If in doubt, pick up the phone"; avoid words like "influence, change, shape." The text is **PROVEN**. Whether the framing advice reflects compliance or relabeling is **UNVERIFIED**.
3. **USAID did ask Facebook to remove content, and the batch-1 cases were safety threats** (F-007). In Sudan, a post named 38 implementing-partner staff and accused them of being CIA operatives. In Libya, posts threatened a partner organization. Facebook confirmed it removed the Libya content. Both requests are **PROVEN**. Both predate the October 2023 FAQ.
4. **GDI proposed a pilot with USAID to "Defund," "Downrank" and "Deplatform" high-risk media** (F-008, F-009). In August 2022, the Global Disinformation Index proposed working with USAID and the platforms in Moldova, Zambia and Armenia. A USAID deputy assistant administrator had supplied the country list and asked for the proposal. The proposal is **PROVEN**. **No approval, award or rejection appears** in the batch-1 review or in a keyword search of all extracted text (M-01).
5. **Internal secrecy language is real, and its context matters** (F-011, F-012, F-013). The record includes "get through the midterms without any leaks"; the Information Resilience Council kept "extremely non-public"; and partners encouraged to deal with platforms directly "so we are not part of the conversation." All four lines are **PROVEN as quotes**. The same notes also say USAID is "not involved in what they do with" the reports it shares.
6. **The release itself exposed people** (F-014). One file, released without redaction, names 12 USAID personnel whom USAID's own security office identified as targets of a campaign accusing them of espionage. **PROVEN.** Their names are left out of this record.
7. **The Anthropic file is a contact request** (F-010). The National Endowment for Democracy asked USAID for contact details for Anthropic and YouTube so they could be invited at the request of South Korea's foreign ministry. An NSC official asked that the outreach make clear "this is not a USG thing." **PROVEN** as far as it goes. The thread has no beginning and no outcome.

## 3. Evidence ledger (batch 1)

Status labels follow the brief: PROVEN, SUSPECTED, UNVERIFIED, CONTRADICTED. QUOTED marks an attributed statement and does not mean the statement is true. Base URL for files: `https://github.com/revolutionary-refusal/audit/blob/main/usaid-files/documents/` plus the repo number.

### F-001: Integrity of the release copy
- **Claim:** All 248 files in the repack are byte-identical to the files USAID published.
- **Evidence:** Section 1. Each filename embeds a SHA-256 prefix generated from the file's content, and all 248 match.
- **Status:** PROVEN (for file contents; the ZIP container is a repack)
- **Next:** none

### F-002: July 2024 GC talking points on platform contact
- **Source:** `injunction-and-content-moderation-talking-points-for-the-committee-folks-6210bbd4bce2.pdf` (repo 0016). A compiled working draft with repeated sections. Speaker: "Chioma Ayogu… acting Assistant General Counsel for Africa"; "July 8 Presentation."
- **Claim:** The talking points instruct staff to keep their wording factual, to avoid coercing platforms, and to stay viewpoint-neutral.
- **Supporting text:** "Keep it factual. Keep it out of the Washington Post." (These words follow advice against "buzzwords, especially in CNs and consult notes because It is likely to result in follow up questions and holds.") Also: "USAID cannot tell social media and tech companies what to do"; "USAID doesn't badger tech companies"; "People are allowed to say bad things about USAID and its work"; "If the conversation veers toward discussions about having specific posts or content removed, retained, posted, or promoted, USAID should redirect the conversation."
- **Dating:** The text says the Supreme Court's Murthy v. Missouri decision came out on 26 June 2024, so the "July 8" presentation is 8 July 2024.
- **Status:** PROVEN (text). How staff applied it: UNVERIFIED.
- **Next:** Compare with platform-contact emails dated after July 2024.

### F-003: Framing advice tied to the FY2024 appropriations act
- **Source:** repo 0016, "Tips" section.
- **Text:** "Recommend adding a reference to or framing in terms of foreign malign influence or foreign state or non-state actors abroad given limitations in the FY 2024 appropriations act." Earlier in the same file, the 2024 act is said to require that programs "must counter foreign state and non-state actors abroad; just countering information manipulation in general is not good enough."
- **Competing explanations:** (a) Compliance: describing programs accurately within new legal limits. (b) Relabeling: keeping the same activities under a new legally safe label. What would tell them apart: program descriptions and activities from before and after FY2024.
- **Status:** PROVEN (text). Which explanation applies: UNVERIFIED.
- **Next:** Find congressional notifications or program descriptions from both periods.

### F-004: Records-hygiene guidance
- **Source:** repo 0016, "HYGIENE."
- **Text:** "Only write things that pass the Washington Post Test"; "Do not write, 'this is too sensitive to discuss over email'…"; "If in doubt, pick up the phone"; "Avoid language that might raise red flags (e.g., influence, change, shape)." The same document also says: "the default is disclosure"; "The fact that the release of a record would be personally embarrassing is not grounds to not disclose."
- **Legal (separate from ethics):** The text does not instruct anyone to destroy records. Whether moving discussions to phone calls kept decisions out of the record under the Federal Records Act cannot be determined from this document.
- **Ethical:** Advice that steers sensitive judgments away from writing reduces later accountability, whatever the intent.
- **Status:** PROVEN (text). Effect on actual records: UNVERIFIED.

### F-005: Internal date error in the talking points
- **Source:** repo 0016.
- **Claim:** The document misdates the district court injunction. It says "On July 4, 2024, a federal district court in Louisiana issued a preliminary injunction in Missouri v. Biden," but the next paragraph says "On July 14, 2023, the Fifth Circuit granted a temporary administrative stay of the preliminary injunction." The injunction was issued 4 July 2023, and the document's own chronology requires that date.
- **Status:** PROVEN (internal inconsistency). It suggests the file is an unedited working draft.

### F-006: GC FAQ on communications with social media companies
- **Source:** `faq-on-communications-with-social-media-companies-9a21916d6f11.pdf` (repo 0017). Marked "FOR USAID INTERNAL USE ONLY," "Last Updated: 09/27/2024."
- **Rules stated:** Removal requests are allowed only for terms-of-service violations "related to USAID staff, activities or objectives" (Q7) and must be cleared by GC/RLO (Q8). Requests must not imply adverse consequences. "Senior leadership… must not be engaged" (Q8.3). Multiple offices must not pile on (Q12). Members of the public should contact the companies themselves (Q13). Staff "should not tell social media companies what to do or how to deploy their resources" (Q4.D).
- **Status:** PROVEN (policy text). Compliance: UNVERIFIED.
- **Next:** A per-request log of removal requests with GC clearance records. Not in the release (M-04).

### F-007: Two takedown requests in batch 1, both safety-related
- **Source 1:** `sudan-facebook-post-removal-request-981da90fd94e.pdf` (repo 0148, scanned; read by OCR). Sent 16 August 2022 by Maureen Nealon, OTI Sudan, to a Facebook contact. It says a post published "the full names, and a picture, of 38 of USAID's implementing partner (Chemonics) staff… falsely accusing them of being CIA operatives" and asks that it be "taken down immediately." It adds that the post "appears to be a Russian disinformation page, but we don't have confirmation yet."
- **Source 2:** `re-urgent-request-remove-posts-threatening-ndi-libya-partner-on-facebook-…pdf` (repo 0161, scanned; read by OCR). NDI asked on 2 July 2022. USAID/Libya's Brendan Wheeler wrote: "We join NDI in requesting that Facebook take prompt action to remove these posts and suspend the page in question," and followed up on 4 July. Facebook's Teddy Wilhite confirmed on 19 July 2022: "we've actioned them."
- **Assessment:** Both are content-removal requests, so the critics' general claim that USAID asked for takedowns is supported for these cases. The stated grounds were threats to people's safety (doxxing and incitement), which fall within standard terms-of-service categories, not viewpoint. Both predate the October 2023 FAQ, so its follow-up rules did not yet apply.
- **Status:** PROVEN (requests made; Libya content removed). The content of the posts is UNVERIFIED, because the screenshots were not released (M-02).

### F-008: GDI proposal to "Defund," "Downrank" and "Deplatform"
- **Sources:** `re-great-talking-to-you-gdi-0b47157bcc73.pdf` (repo 0077); `gdi-usaid-concept-note-august-2022-293a61098fd0.pdf` (repo 0004); `re-gdi-redacted-16e879d98799.pdf` (repo 0074); `meeting-with-daniel-rogers-disinfo-index-ce473f144f23.pdf` (repo 0076, OCR).
- **Sequence:**
  - 14 July 2022: Johnny Walsh, USAID Deputy Assistant Administrator for Democracy, Human Rights, and Governance, sends GDI ten countries and asks for "a one-pager on whether/how we might collaborate."
  - August 2022: GDI's concept note proposes Media Market Reviews in Moldova, Zambia and Armenia, plus a "USAID / Platform Intervention Pilot" to "Defund… Downrank… Deplatform" high-risk media, with platforms "including Alphabet and Meta." The note attributes the platform opportunity to USAID: "USAID has indicated that its growing relationships with the large online platforms… offer an opportunity" (QUOTED, GDI's characterization).
  - 13 September 2022: a USAID team lead asks for Rogers's email to "follow up."
  - 13 January 2023: the same team lead writes that GDI "came in and met with us a few months ago - would be interesting to connect back with them again."
- **Status:** PROVEN (the proposal, and that USAID solicited it). Approval, funding or implementation: UNVERIFIED. No decision document was found (M-01). My reading of the January 2023 email is that there was no active collaboration at that point, but that is a reading.
- **Next:** Search USAspending and FAADS for any award to the Global Disinformation Index or Disinformation Index Ltd. OCR the 33 remaining scanned files.

### F-009: Agency-wide speaker notice for GDI
- **Source:** `re-draft-notice-that-will-be-sent-to-all-usaid-sanitized-520c3aea4610.pdf` (repo 0085).
- **Text:** The draft notice invites all staff to hear GDI's Danny Rogers, describing GDI as "an NGO that aims to 'disrupt, defund and down-rank disinformation sites.'" Drafted 14 December 2021. The event matches the released video `information-disorder-and-its-threat-to-democracy-2022-01-05…mp4`.
- **Status:** PROVEN. The video's content is unreviewed.

### F-010: Anthropic contact request (conflict of interest: Claude)
- **Source:** `re-anthropic-23fda6519209.pdf` (repo 0100), 8 February 2024.
- **Text:** NED's Lynn Lee wrote: "they want to invite both Anthropic and YouTube. Could you share their contact information with us?" and "the names the Korean MOFA approved are Neal Mohan/Youtube and Dario Amodei/Anthropic." The NSC's Randi Michel replied: "be super clear when you reach out that this is not a USG thing but rather we are helping make the connection for ROK."
- **Status:** PROVEN (text). The event and outcome are UNVERIFIED. My reading is that it relates to the Summit for Democracy in Seoul in March 2024, but that is unconfirmed.
- **Note:** A US official asking that a government-brokered introduction be described as "not a USG thing" is worth recording in its own right.

### F-011: "So we are not part of the conversation"
- **Source:** `usaid-meta-engagement-1721f9590765.pdf` (repo 0020), "Notes from 9/7/23 group meeting," marked "DRAFT PREDECISIONAL."
- **Text:** "Encourage direct collaboration between platforms and partners, so we are not part of the conversation." In the same notes: "We use reports about disinfo/etc. to inform platforms, but we're not involved in what they do with those. Is that clear with GC?" and "Use agendas and clear talking points with GC: that way we have a paper trail."
- **Competing explanations:** (a) Legal distance, so USAID avoids "significant encouragement." (b) Routing requests through funded partners, so pressure continues at one remove. What would tell them apart: what partners asked of platforms afterward, and whether USAID directed those asks.
- **Status:** PROVEN (text). Which explanation applies: UNVERIFIED.

### F-012: "Get through the midterms without any leaks"
- **Source:** `re-you-may-be-interested-98add711d1bb.pdf` (repo 0038), 7 October 2022, Vera Zakem.
- **Text:** She was replying to a forwarded White House OSTP email about researchers facing scrutiny: "The one that is most implicated is Kate Starbird of UW. This is related to the election partnership initiative, tracking US 2020 election… This only confirms the point that we need to get through the midterms without any leaks!"
- **Status:** PROVEN (text). What "leaks" referred to is not stated, so it is UNVERIFIED.

### F-013: Information Resilience Council kept "extremely non-public"
- **Source:** `acvfa-dis-misinformation-2dd981ce973d.pdf` (repo 0039), 5 October 2022, Johnny Walsh.
- **Text:** "we're under instructions to keep that extremely non-public (due to a PR disaster that DHS experienced over a similar body)."
- **Status:** PROVEN (text). Who gave the instructions is UNVERIFIED (M-03). My reading is that the "PR disaster" refers to DHS's Disinformation Governance Board, but the document doesn't name it.

### F-014: The release names staff identified as targets of an espionage smear
- **Source:** `fmi-engagement-content-a-aid-e40fd4113259.pdf` (repo 0092), "Tab 1, Due November 22, 2024."
- **Claim:** The file names 12 USAID personnel whom USAID's Office of Security reported as "mentioned in the false narratives" accusing USAID staff of espionage, particularly in Yemen and the wider MENA region. The names appear unredacted in the public release.
- **Status:** PROVEN. Ethically, republishing the names of people a campaign tried to tie to espionage raises their risk. Whether the Privacy Act was violated is UNVERIFIED. The names are deliberately left out of this record.
- **Next:** Note for the disclosure audit and possible notification. Check whether other files expose similar details.

### F-015: The Washington Post and ABC News listed as amplifiers
- **Source:** repo 0092.
- **Text:** "Media Outlets Spreading False Messaging: SEC identified that the campaign against USAID has been amplified by both foreign and national news sites." The "National News Sites" listed are "The Washington Post" and "ABC News"; the document also says the narrative spreads "primarily through foreign news outlets, with rare moments of national sites amplifying the stories."
- **Status:** QUOTED. The document cites no specific articles, so whether those outlets spread false claims or reported on the campaign is UNVERIFIED.

## 4. Public claims register (tested so far)

| ID | Claim (who) | What the files show | Status |
|---|---|---|---|
| C-01 | USAID counsel told staff they "could keep privately pressuring the social media platforms after the Murthy v. Missouri injunction but 'KEEP IT OUT OF THE WASHINGTON POST'" (Mike Benz, X) | The quote is real (0016). The same document says USAID "cannot tell social media and tech companies what to do," "doesn't badger tech companies," and should redirect content-removal conversations. It dates from after the Supreme Court's 26 June 2024 ruling, when the injunction had already been stayed (October 2023) and the case decided on standing. | Quote PROVEN; "keep privately pressuring" CONTRADICTED by the source; "after the injunction" misleading |
| C-02 | "USAID was weaponized to advance a radical agenda fundamentally at odds with American values" (usaid.gov page, as reported) | An interpretation, not a testable fact. | QUOTED |
| C-03 | A USAID official suggested the agency "should be able to 'defund' or 'downrank' news sites" (coverage attributed to the NY Post) | In the reviewed and searched text, "defund/downrank" comes from GDI's proposal (0004) and GDI's self-description (0085), not from a USAID official. 33 scanned files are not yet searchable. | UNVERIFIED; likely misattributed, pending OCR |
| C-04 | USAID listed The Washington Post and ABC News under "Media Outlets Spreading False Messaging" (Digital Gunny Substack) | Accurate (0092). The context is a security report on an espionage smear targeting USAID staff, and no articles are cited. | PROVEN (quote); context incomplete |
| C-05 | "Extremely non-public," "without any leaks," "out of the Washington Post," "not part of the conversation" (Lacuna Project) | All four located: 0039, 0038, 0016, 0020. | PROVEN (quotes) |
| C-06 | USAID's 2021 Disinformation Primer "urged greater censorship by social media platforms" and called for "advertiser outreach" and "prebunking" (Shellenberger testimony, 13 Feb 2025) | The primer (0009) lists prebunking and advertiser outreach among "emerging practices" by "civil society groups and individual citizens" (about p. 49). "Strategic silence" appears in a list of what media organizations could do. "Urged censorship" is his characterization. | Terms PROVEN; "urged censorship" interpretation |

## 5. Missing-records register

| ID | What is missing | Where it is referenced |
|---|---|---|
| M-01 | Any USAID decision (approval, award, decline) on GDI's August 2022 concept note | 0004, 0077, 0074 |
| M-02 | Screenshots of the posts USAID asked Facebook to remove; the police report NDI attached | 0148, 0161 (scanned emails only) |
| M-03 | Who instructed that the Information Resilience Council be kept "extremely non-public," and the instruction itself | 0039 |
| M-04 | A log of USAID content-moderation requests and GC clearances, as the FAQ's procedure requires | 0017 |
| M-05 | The start and outcome of the Anthropic/YouTube contact thread | 0100 |
| M-06 | The other tabs accompanying "Tab 1"; the "Tab 1" draft guidance and IIR guidance cited in the talking points; "Supreme Court Notes"; "DA Coleman's Truepoint talking points" | 0092, 0016 |
| M-07 | The selection criteria for the release. Coverage reports the page gives no publication date or criteria. I could not view the page myself because of the Cloudflare block. | usaid.gov |

## 6. Decision timeline (batch 1)

| Date | Event | Source |
|---|---|---|
| 2021-02 | USAID Disinformation Primer published | 0009 |
| 2021-12-14 | Agency-wide notice drafted for GDI speaker event | 0085 |
| 2022-07-02 to 07-19 | NDI and USAID/Libya ask Facebook to remove threatening posts; Facebook confirms action | 0161 |
| 2022-07-14 | USAID DAA Walsh sends GDI 10 countries and asks for a collaboration proposal | 0077 |
| 2022-08 | GDI concept note proposes the Defund/Downrank/Deplatform pilot | 0004 |
| 2022-08-16 | OTI Sudan asks Facebook to remove a post doxxing 38 partner staff | 0148 |
| 2022-10-05 | IRC described as "extremely non-public" | 0039 |
| 2022-10-07 | "Get through the midterms without any leaks" | 0038 |
| 2023-01-13 | Team lead suggests reconnecting with GDI | 0074 |
| 2023-07-04 | District court injunction in Missouri v. Biden (misdated 2024 in 0016) | 0016 |
| 2023-09-07 | Meeting notes: "so we are not part of the conversation" | 0020 |
| 2023-10 | GC FAQ first drafted | 0017 |
| 2024-02-08 | NED asks USAID for Anthropic and YouTube contacts for the ROK | 0100 |
| 2024-06-26 | Supreme Court decides Murthy v. Missouri on standing | 0016 |
| 2024-07-08 | GC talking points presentation | 0016 |
| 2024-09-27 | GC FAQ last updated | 0017 |
| 2024-11-22 | "Tab 1" FMI engagement content due | 0092 |

## 7. Financial reconciliation

No amounts in batch 1 can be reconciled yet. The only figures so far are the appropriations reference (FY2023 Section 7032(g), cited in 0016 and 0017) and file sizes. The money trail starts in batch 3, with USAspending lookups for every award number and recipient named in the files.

## 8. Next batches

- **Batch 2:** OCR the 33 remaining scanned PDFs, then re-run every keyword search, especially C-03.
- **Batch 3:** Platform-contact emails (Meta, YouTube, Google, Microsoft, X), checking each against the FAQ rules.
- **Batch 4:** Program reviews and concept notes (0018, 0022, 0023, 0026), plus money and award identifiers.
- **Batch 5:** The three spreadsheets and three videos (transcription needs a speech-to-text tool).
- **Final:** A second-model review of all findings, with Fable 5.2 recommended.

## Bibliography

- USAID Files page: https://www.usaid.gov/
- Verified repack and checksums: https://github.com/revolutionary-refusal/audit/releases/tag/usaid-files-verified-repack
- Repository mirror: https://github.com/revolutionary-refusal/audit/tree/main/usaid-files
- Independent mirror used for the repack: https://www.usaidfiles.com/
