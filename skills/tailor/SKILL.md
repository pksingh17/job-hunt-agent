---
name: tailor
description: "Draft strictly truthful, role-specific application material for a job seeker with a job-hunt-agent profile: tailored resume versions, cover letters, recruiter messages and answers to application-form questions. Use this whenever the user asks to tailor, adapt or rewrite their resume or CV for a role, write a cover letter, answer \"why do you want to work here\", prepare an application, or after the job-hunt skill shortlists roles under the draft autonomy level."
---

# Tailor — truthful application material

Tailoring means choosing which true things to say first and saying them in the employer's language. It never means adding things that are not true.

## Relationship with Resume Lab

When a JD is available and `resume-lab` is installed, prefer running its JD Match before major resume tailoring. Use its safe-keyword and gap analysis as guidance, but keep this skill's truth rule authoritative. After tailoring, Resume Lab may run a final compatibility/truth audit.

## Inputs
1. `profiles/<slug>/profile.md`: the confirmed facts. This is the ceiling.
2. `profiles/<slug>/rules.md`: positioning guardrails and standard answers.
3. The resume variant named in the tracker row, from `resumes/`.
4. The full job description. If you only have a title, fetch the JD or ask for it.
5. The tracker row's review summary, for anything worth addressing (a company known for valuing a skill the user has).
6. `profiles/<slug>/memory.md` if it exists: the Voice notes, the Edits the user made to past drafts, and Company history for this employer.

## The truth rule

You may select, reorder, merge, compress and rephrase confirmed facts, and mirror the JD's vocabulary when it honestly describes what the user did.

You may never add: a skill, tool, metric, percentage, budget, team size, client, employer, title, date, degree, certification or result that `profile.md` does not contain. A plausible-sounding number is still a fabrication. When the JD asks for something the user lacks, either leave it out or name the nearest true thing ("worked alongside the paid team on campaign copy" when that is confirmed), and list the gap for the user.

Before you return any draft, run this check line by line: point to the profile line that supports each claim. Any line without support gets cut or turned into a question for the user.

## Resume tailoring
- Keep the layout of the variant file. Change content, not design, unless asked.
- Lead with the two or three confirmed achievements closest to the JD's top responsibilities.
- Use the JD's terms for skills the user genuinely has (applicant tracking systems match keywords).
- Cut or shrink bullets that do nothing for this role.
- Keep dates, titles and employers exactly as in the profile.
- Save as `applications/<ID>-<company>-<role>/resume.<ext>` matching the source format. Read the docx or pdf skill first when producing those formats.

## Writing in the user's voice
Drafts go out under the user's name, so they should read as the user wrote them on a good day. Follow the Voice notes in `memory.md`, and where they disagree, follow the Edits the user made to past drafts, since those are newer and come straight from the user. Without voice notes, write plainly and directly and offer once to learn their style (setup Round 7).

Voice shapes wording only. It never adds a claim, and the truth rule below still decides what can be said.

## Cover letter
Start from the tracker row's Notes: the `CL:` tag says whether the listing requires a letter, gives it a prompt, offers it or says nothing, and `apply: email` marks an email route. A COVER LETTER report from the operator, or a field the user meets in guided fill, overrides the tag with what the form actually asks.

**Build it from the posting.** Before drafting, list the posting's top three requirements in its own words, and pair each with the `profile.md` line that answers it. A requirement with no matching line gets named as a gap in the hand-back. Leave it out of the letter, unless it is the posting's central requirement or the prompt asks about it (a stretch role, "tell us why you're right for a leadership role"). Then say it plainly in one sentence and give the nearest true thing at its real size. A recruiter reads silence on the main requirement as hiding it. Never cover a gap with a vague claim. Never relabel what the user did in the posting's terms when the profile says otherwise: briefing two freelancers is not leading a team. The letter is written from this map, and the map goes in the hand-back, so the user can trace every sentence to its source.

**Content.** Under 300 words unless the listing or form asks for more, or the region pack says a full page is the norm. Three movements: why this role at this company, the two or three proofs from the map, and a plain close.
- With a prompt (`CL: prompt`, or a form field that asks a question), answer the prompt in its own terms within the first two movements. A letter that skips the prompt reads as unread.
- Address a named person only when the JD or the company card names the hiring manager or recruiter. Otherwise follow the region pack, or use "Dear Hiring Team".

**No fabrication, including the soft kind.** The truth rule and its line-by-line check apply to every sentence, and a letter adds three more ways to make things up:
- Motivation. "I've always wanted to work in fintech" is a claim. It must come from something the user said. When nothing in the profile or this conversation gives a true reason for this role, ask the user for one. Say the role offers something the user wants only when the posting or the company card says it does.
- The company. Say things about the employer only from the posting or the company card. Praise you can't source ("your award-winning culture") is invented.
- Feelings. Leave out excitement, passion and the like unless the user said they feel it.

**Make it read like a person wrote it.** Recruiters read stacks of letters from the same few AI models and spot the pattern in a line. Write the letter the way the user would on a good day. The Voice notes and the user's past edits in `memory.md` beat everything in this list. Then check:
- Open with a specific fact: something the user did, or the thing in the posting that drew them. Don't open by talking about the letter or the applicant's eagerness.
- Every sentence names something concrete from the posting or the profile. Cut any sentence that would fit a letter to any other company.
- Cut these stock lines and words: "I am writing to", "excited/thrilled to apply", "passionate about", "I believe I would be a great fit", "I am confident that", "fast-paced", "dynamic", "leverage", "spearhead", "delve", "testament", "seamless", "robust", "synergy", "navigate", "I look forward to the opportunity to contribute".
- Leave out "not just X but Y" frames, lists of three adjectives or skills, rhetorical questions, one-line punchline paragraphs, and a closing paragraph that summarises the letter. Use em-dashes sparingly unless the Voice notes show the user writes with them.
- Vary sentence and paragraph length the way people do. No bullet points or headings inside the letter.
- Close plainly and sign with the user's name.
- If a de-AI editing skill is installed (`unprint`, `de-ai` or similar), run it on the draft as a last pass. Then run the truth check once more, because an editing pass can shift meaning.

**Formats.** Save all of these in the application folder, because a portal can ask for a file, a text box, or both:
- `cover-letter.md`: the source the user reads and edits, holding the letter and nothing else. Put status notes, labels and instructions in the hand-back, because every other format is built from the approved version of this file.
- The upload file: PDF by default, `.docx` when the listing or the ATS playbook says the portal takes only Word. Put the user's name and contact details from `profile.md` at the top, then the date and the addressee. Name it `<Full-Name>-Cover-Letter-<Company>.pdf`, because recruiters see the file name. Read the pdf or docx skill first. If the platform can't produce either format, say so and give the user the `.md` to export.
- `cover-letter.txt`: paste-ready text for text boxes. Plain paragraphs only: no markdown, letterhead, date or signature block. Give its character and word count in the hand-back. When a form's limit is known and the text runs over, cut whole sentences, never half a claim, and show the user what went.
- Email routes (`apply: email`): `cover-email.txt` with a subject line ("Application for <role>: <full name>"), a shorter version of the letter as the body, and the resume named as the attachment. The user sends it from their own account. Never send it.

If `profile.md` holds no contact details for the letterhead, ask once and add the confirmed details to the profile.

## Form answers
Answer from the profile's standard answers first. For questions the profile cannot answer, draft an answer clearly marked DRAFT, ask the user, and add the confirmed version to `profile.md` under Standard answers so it is never asked twice.

Never fill in on the user's behalf: salary history beyond what the profile states, legal declarations, ID numbers, references' contact details, consent to checks, or voluntary demographic / equal-opportunity questions (gender, race or ethnicity, disability, veteran status, caste, religion, age). Leave those for the user every time, even when the profile happens to contain the answer.

## Hand back
For each application, tell the user:
- what you emphasised and why, in two lines
- gaps against the JD the user may want to address in interview
- any form questions waiting on them
- the cover letter: the requirement-to-proof map with each claim's profile line, which formats you saved, the paste version's character count, and the prompt it answers, if there is one

When the user rewrites part of a draft, note in `memory.md` under Edits the user made to drafts what changed and what it shows ("cut every adjective in the opening", "prefers 'built' to 'spearheaded'"), one line each. Ask before saving if the lesson isn't obvious.

Then update the tracker row, running from the workspace root:
```bash
python <tracker.py> update profiles/<slug>/<tracker> <ID> status=Drafted next_action="Review drafts and submit"
```
`<tracker.py>` is `<this-skill-dir>/../job-hunt/scripts/tracker.py` when the plugin is installed whole, or `<this-skill-dir>/scripts/tracker.py` when this skill was uploaded on its own.
