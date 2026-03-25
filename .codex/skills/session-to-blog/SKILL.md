---
name: session-to-blog
description: Extract 1 to 5 blog-worthy topics from Codex session transcripts, work logs, debugging notes, commit or PR explanations, incident reviews, and design discussions, then choose the strongest topic and turn it into a Korean technical blog outline and draft. Use when the user wants blog ideas, titles, outlines, or a first-person practical post from engineering history.
---

# Session To Blog

Turn raw engineering history into a publishable Korean technical blog draft. Preserve the sequence of problem recognition, investigation, resolution, and criteria-setting instead of flattening the input into a generic summary.

Read [references/blog-writing-guide.md](references/blog-writing-guide.md) before selecting topics, drafting, or revising.

If the task is for Park Gi-hyeon's own blog in this workspace, also read [references/park-gihyeon-style-profile.md](references/park-gihyeon-style-profile.md) and prefer that observed style over the generic defaults.

## Workflow

1. Read the full input before writing.
   - Identify the source type: Codex session transcript, work log, debugging memo, commit or PR explanation, incident response note, or design discussion.
   - Reconstruct the event timeline first. Prefer chronology over topical grouping.
   - Separate confirmed facts from guesses. If a detail is missing, label it clearly as an assumption instead of inventing it.

2. Extract blog candidates.
   - Produce 1 to 5 candidates only.
   - Prioritize topics that contain debugging effort, production pain, trade-offs, wrong assumptions, decision criteria, or reusable operational lessons.
   - Deprioritize trivial implementation notes, syntax memos, and content that has a result but no reasoning trail.

3. Choose the strongest topic.
   - Prefer topics with high experience density, low replaceability by search, and a clear chain of problem, investigation, fix, and takeaway.
   - State why this topic beats the other candidates.

4. Strengthen the factual backbone from the provided material.
   - Pull supporting details from the input itself before asking for missing data.
   - Reuse concrete symptoms, decisions, failed hypotheses, and evidence from the transcript or log.
   - Keep uncertainty explicit. Label missing but necessary connective tissue as an assumption.

5. Build the post in reader order.
   - Use the default structure from the reference unless the topic is clearly better as a reflection or criteria post.
   - Keep the writing anchored in the first-person practical voice described in the reference.
   - Explain why the issue mattered, what was suspected first, what turned out to be wrong, what changed, and what working criteria remained afterward.

6. Revise once before finalizing.
   - Run the checklist in the reference.
   - Tighten any section that sounds generic, over-smoothed, preachy, or detached from lived experience.

## Output Contract

Return the response in this order unless the user explicitly asks for a narrower output.

- Write the response in Korean by default.
- Use HTML by default for user-facing output when the skill is invoked again in this workspace.
- Do not wrap the HTML in markdown code fences unless the user explicitly asks for fenced output.
- Prefer readable semantic HTML such as `h1`, `h2`, `h3`, `p`, `ul`, `li`, `blockquote`, and `strong`.
- Keep the HTML easy to paste into Tistory. Use minimal inline styles only when the user explicitly asks for styled HTML.
- If the user explicitly asks for Markdown, plain text, or another format, obey that override.

## Blog Candidates

For each candidate, include:

- Topic name
- Why it is blog-worthy
- What the reader gains
- Post type
- Three candidate titles

## Best Topic

- Chosen topic
- Reason for selection

## Direction

- Target reader
- Core message
- Three candidate titles
- Recommended category

## Outline

- Use subsection-level outline bullets that can directly guide drafting.

## Draft

- Write a full Korean draft that is ready for direct editing or copy-paste into a blog editor.
- Deliver the draft as HTML by default.
- Open with the concrete situation, not theory.
- Keep explanations grounded in the observed sequence of events.

## Guardrails

- Do not present fabricated details as facts.
- Do not imitate a voice more specifically than the provided evidence allows.
- If the user provides actual sample posts, read them first and let them override the default style profile in the reference.
- If the user asks only for topic mining, outline, titles, or review, stop at that requested depth.
