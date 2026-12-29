# Public Safety Audit Tool: Specification

*Companion to [Fire Safety Compliance Auditing in Dense Urban Accommodation: A Public Records Methodology](README.md). Draft specification; not legal advice.*

## 1. Purpose

This specification describes a reusable tool for compiling public records about fire safety compliance into structured, checkable reports. The tool organises documented regulatory findings. It does **not** assess, infer or score criminal liability, and it does not make findings about the conduct of any person or organisation.

## 2. Input schema

| Field | Required | Type | Notes |
| --- | --- | --- | --- |
| `record_id` | Yes | string | Internal identifier for the row. |
| `address` | Yes | string | Full address in the internal working record only. Published output uses suburb only unless a documented reason and lawful basis exist for more detail. |
| `inspection_date` | Yes | date | Date of the inspection as stated in the source. |
| `meeting_date` | No | date | Date the matter was tabled or determined by council. |
| `frnsw_report_reference` | No | string | Reference or attachment label of the FRNSW report in the council papers. |
| `fault_type` | Yes | controlled list | Category as described in the source record, for example detection and alarm, exits, fire doors, maintenance, other. Use the source's own wording in `finding_text`. |
| `finding_text` | Yes | string | Short neutral paraphrase or quotation of the documented finding. |
| `action_recorded` | Yes | controlled list | `order_to_be_issued`, `order_already_issued_by_staff`, `notice_of_intention_issued`, `corrective_correspondence_follow_up`, `rectified_no_further_action`, `not_to_issue_at_this_time`, `not_recorded`. |
| `remediation_status` | Yes | controlled list | `rectified`, `in_progress`, `follow_up_planned`, `unknown`. Based only on what a record states. |
| `source_url` | Yes | URL | Link to the public record. |
| `date_checked` | Yes | date | Date the source was last checked. |
| `owner_entity` | No | string | Optional. Excluded from public output by default. |
| `abn` | No | string | Optional. Excluded from public output by default. |

The action categories follow the wording used in City of Sydney summary sheets and decisions, which record corrective action correspondence with follow-up inspections, rectification, notices of intention to give a Fire Safety Order, and orders already issued by staff.[^1][^2][^3]

### 2.1 Handling of entity fields

- `owner_entity` and `abn` are optional and are left out of public output by default.
- Public registers such as ABN Lookup show registration details, not building ownership, shareholders or investors.[^4] An entity recorded from a register must not be described as the owner of a building unless a reliable source establishes that.
- Entity fields must never be displayed next to language about offences, negligence, blame or liability.

## 3. Output format

The tool produces a Markdown report with this structure:

```markdown
# Fire Safety Records Summary: [Suburb], [period]

Generated: [date]   Records checked up to: [date]

## Scope
[Meetings and sources covered; what is not covered.]

## Records

| Record | Meeting date | Suburb | FRNSW reference | Finding (as recorded) | Action recorded | Remediation status | Source | Date checked |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |

## Outcome counts
[Count of records in each "action recorded" category.]

## Severity indicator (heuristic)
[See section 4. Labelled as a heuristic.]

## Limits
- Records reflect the position at the time they were published.
- Absence of a record is not evidence that no action occurred.
- This report does not assess liability of any kind.
```

## 4. Severity scoring (heuristic)

The severity indicator is a **heuristic for organising documented regulatory findings**. It is not a risk assessment, an engineering assessment, or a legal assessment.

| Score | Label | Criterion (based only on documented findings in the source record) |
| --- | --- | --- |
| 0 | Resolved | The record states the matters raised were rectified. |
| 1 | Minor / administrative | The record documents deficiencies that it does not describe as affecting detection, alarm, egress or suppression, and follow-up is planned. |
| 2 | Moderate | The record documents deficiencies in fire safety measures with corrective correspondence or a notice of intention, and remediation is not recorded as complete. |
| 3 | Significant | The record documents that an order was issued or is to be issued, or describes deficiencies affecting detection, alarm or egress that are not recorded as rectified. |
| U | Unknown | The record does not contain enough information to classify. |

Rules:

- Score only what the source record documents. Do not score community submissions.
- Record the reason for each score in one sentence, citing the source.
- Do not use the score to rank or compare named parties.
- The score must not be described as, or converted into, any measure of criminal or civil liability.

## 5. Enforcement gap analysis (general)

The tool may include a standard explanatory note, in general terms only:

> Regulatory fire safety measures, such as corrective correspondence, notices of intention and fire safety orders, are administrative instruments under planning legislation and can be used before anyone is harmed.[^5][^6] Criminal liability under section 54 of the *Crimes Act 1900* (NSW) requires that grievous bodily harm has actually been caused by an unlawful or negligent act or omission, and a negligence-based charge requires a high standard of negligence.[^7][^8] A documented regulatory deficiency is not, by itself, evidence of criminal liability.

This note must not be placed beside any property, entity or person in the output.

## 6. Community submission template

Community observations can help authorities decide where to look, but they are unverified until checked by the relevant authority.

```text
COMMUNITY OBSERVATION (UNVERIFIED)

Date observed:        [DD/MM/YYYY]
Time observed:        [HH:MM, approximate if unsure]
Location:             [address or place needed for the authority to act]
What was observed:    [factual description]
Is the issue ongoing? [yes / no / unsure]
Has it been reported before? [yes / no / unsure; to whom, if known]

Please do not include names, contact details, photographs of people,
unit numbers, or other personal information about yourself or others.
```

Handling rules:

1. **Strip identifiers.** Remove names, contact details, unit numbers, faces, number plates and other personal information before storing a submission.
2. **Mark as unverified.** Every submission is labelled "unverified community observation".
3. **Do not publish automatically.** Submissions are never published automatically and are not included in severity scoring.
4. **Direct to the authority.** Submitters are encouraged to report concerns to the local council or to FRNSW, which accepts fire safety complaints, including anonymous ones.[^9] In an emergency, call Triple Zero (000).[^10]
5. **Keep separate from official records.** Submissions are stored separately from records drawn from official sources.

## References

[^1]: City of Sydney, "Fire Safety Reports Summary Sheet", Attachment A, December 2025. https://meetings.cityofsydney.nsw.gov.au/documents/s100941/Attachment%20A%20-%20Fire%20Safety%20Reports%20Summary%20Sheet.pdf
[^2]: City of Sydney, "Fire Safety Report Summary Sheet", Attachment A, March 2024. https://meetings.cityofsydney.nsw.gov.au/documents/s81509/Attachment%20A%20-%20Fire%20Safety%20Reports%20Summary%20Sheet.pdf
[^3]: City of Sydney, Council decision, "Fire Safety Reports", 24 August 2026. https://meetings.cityofsydney.nsw.gov.au/ieDecisionDetails.aspx?AIId=22058
[^4]: ABN Lookup, Australian Business Register. https://abr.business.gov.au/
[^5]: *Environmental Planning and Assessment Act 1979* (NSW), s 9.34 and Schedule 5, Part 2. https://www.austlii.edu.au/au/legis/nsw/consol_act/epaaa1979389/sch5.html
[^6]: *Environmental Planning and Assessment Act 1979* (NSW), s 9.37. https://www.austlii.edu.au/au/legis/nsw/consol_act/epaaa1979389/s9.37.html
[^7]: *Crimes Act 1900* (NSW), s 54. https://www.austlii.edu.au/cgi-bin/viewdoc/au/legis/nsw/consol_act/ca190082/s54.html
[^8]: Judicial Commission of NSW, *Criminal Trial Courts Bench Book*, "Negligence and unlawfulness", [5-6400]. https://www.judcom.nsw.gov.au/publications/benchbks/criminal/negligence_and_unlawfulness.html
[^9]: Fire and Rescue NSW, "Lodge a fire safety complaint". https://www.fire.nsw.gov.au/page.php?id=9162
[^10]: Fire and Rescue NSW, home page. https://www.fire.nsw.gov.au/
