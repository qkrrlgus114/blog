# Blog Writing Guide

Use this file when selecting candidates, shaping the outline, drafting the post, or doing the final revision pass.

## Candidate Selection

Prioritize material that contains at least one of these:

- Real debugging effort with failed attempts
- Root-cause tracing for incidents, bugs, or performance issues
- Technical choices where the reasoning matters more than the final answer
- Practical discomfort in operations or delivery and the path to improvement
- Operations, SI work, internal network issues, external API issues, scheduler behavior, concurrency, transactions, cache behavior, batch jobs, logging, or testing experience
- A topic that started from misunderstanding and ended with a clearer standard
- A confusing concept that can now be explained in plain language
- A full arc of problem recognition, analysis, resolution, and criteria-setting

Lower the priority of material that is only:

- Straightforward API implementation notes
- Tiny syntax reminders
- End results with no investigation trail
- Answers without trade-offs, judgment, or lived context
- Easily replaceable by generic search results

## Voice Profile

Write in a refined Korean first-person practical voice.

- State why the issue bothered you and why you kept digging.
- Show the suspicion flow instead of pretending you knew the answer from the start.
- Prefer experienced judgment over textbook explanation.
- Keep the tone grounded, not promotional.
- End with operational criteria, lessons, or relapse-prevention points.
- Allow light colloquial phrasing when it improves readability, but keep the prose clean.
- Prefer understandable wording over impressive wording.
- Sound like a person who hit the wall and organized the lesson afterward.

Avoid:

- Overly polished AI-sounding prose
- Empty intensifiers without evidence
- Unnecessary English in the final draft
- Self-help style moralizing
- Marketing language in a technical post

If no real sample posts are available, treat this file as the tone proxy. Do not claim perfect imitation of Park Gi-hyeon's published style without source posts.

## Structure Rules

Default structure:

1. Opening
2. Problem reproduction or symptom description
3. Root-cause tracing
4. Resolution process
5. Result
6. Wrap-up

Reflection or criteria posts may use:

1. Problem awareness
2. Previous belief
3. Actual experience
4. Where the belief changed
5. Current criteria

## Drafting Rules

- Start the first paragraph with the actual situation.
- Do not make the reader wonder what happened.
- Put concrete events before general theory.
- Include code, logs, and config only when they strengthen the story, then explain why they matter.
- Preserve changes in your thinking when the investigation path mattered.
- Let the final section land on a strong personal criterion.

## Delivery Format

- Default to HTML output for this workspace unless the user asks for another format.
- Use semantic tags first: `h1`, `h2`, `h3`, `p`, `ul`, `li`, `blockquote`.
- Keep pasted output clean and readable in Tistory.
- Avoid unnecessary wrapper divs unless the user asks for styled HTML.
- Use inline styles only when the user explicitly requests a styled version.

## Title Rules

Prefer one of these patterns:

- Problem-centered title
- Criteria-centered title

Keep these constraints:

- Preserve searchable keywords without smelling like SEO bait.
- Make the title feel like a real incident or a real point of view.
- Avoid weak endings such as generic summary or study-note wording unless the material truly demands them.

## Final Checklist

Review the draft against this list:

- Does it read like lived experience?
- Does the opening make the problem visible quickly?
- Does the tracing process stay alive instead of collapsing into summary?
- Is the first-person point of view visible?
- Does the prose avoid the too-smooth AI feel?
- Is generic theory kept under control?
- Does the ending leave a personal standard or practical lesson?
- Would a reader feel that the author actually went through this?
