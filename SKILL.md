---
name: cfp-abstract
description: Create conference Call for Papers (CFP) abstracts and proposals following Red Hat plain language guidelines. Use when the user wants to write a CFP submission, conference talk proposal, or session abstract. Triggers on "/cfp-abstract", "write a CFP", "conference proposal", "submit a talk", or "call for papers".
---

# CFP Abstract Creator

Create concise, compelling conference talk proposals following Red Hat plain language writing standards.

## Workflow

### Step 1: Gather context

Collect the core idea from the user. Accept input as:
- A Google Doc URL (fetch with Google Workspace MCP tools)
- A local file path
- Free-text description

Ask the user:
- What conference is this for? (name, URL, deadlines)
- What session format? (talk, workshop, lightning talk — and duration)
- Which track? If multiple tracks fit, suggest the one with less competition and ask the user to confirm.
- What is the core technical scenario or demo?
- What should be explicitly excluded from the scope?

### Step 2: Research the landscape

**Use a subagent** to research the topic area and identify:
- Current industry trends relevant to the talk (2024-present)
- Concrete scenarios and use cases that strengthen the proposal
- Key stats or data points that support the "why this matters" angle
- Relevant tools, frameworks, and projects

Present a brief summary of findings. Ask if any scenarios should be highlighted or excluded.

### Step 3: Choose the angle

Help the user select:
- **Primary focus**: The main scenario attendees will see
- **Secondary focus**: Supporting scenario that broadens appeal
- **Track framing**: How to angle the abstract for the chosen track's audience
  - DevOps track: emphasize operational concerns (cost, automation, reliability, CI/CD)
  - AI/ML track: emphasize technical depth (models, architectures, evaluation)
  - Platform track: emphasize infrastructure and deployment patterns
- **Product positioning**: Upstream/community vs. downstream/product branding

### Step 4: Draft the abstract

**Use a subagent** to write the proposal. The subagent should:
- Read `references/cfp-guidelines.md` for structure and principles
- Read `references/redhat-writing-guide.md` for voice, tone, and plain language rules
- Write following these constraints:

**Structure**: 3 paragraphs, 200-300 words total
1. Problem/opportunity — why attendees should care
2. What the talk covers — specific approach and demo
3. Takeaways — what attendees leave with

**Title**: Under 75 characters, sentence case, keywords frontloaded

**Writing rules**:
- Active voice throughout
- One sentence, one idea
- Spell out acronyms on first use
- No jargon or buzzwords
- Conversational tone — like speaking to a colleague
- Be specific but not rigid about implementation details
- Every sentence must earn its place

**Output**: Write to a markdown file using the template in `references/cfp-guidelines.md`.

### Step 5: Iterate

Present the draft. Common refinements:
- Adjust track framing
- Shift balance between primary and secondary focus
- Add or remove specific technology mentions
- Sharpen the title
- Weave in additional concepts (e.g., "Agent Ops", "MLOps")

Append research findings or supplementary scenarios as a separate section below the abstract when the user wants to keep them as reference material.

### Step 6: Review

Before finalizing, verify:
- [ ] Title is under 75 characters with keywords frontloaded
- [ ] Abstract is 200-300 words in 3 clear paragraphs
- [ ] Opens with why this matters to attendees, not with the technology
- [ ] Uses active voice and sentence case throughout
- [ ] Acronyms spelled out on first use
- [ ] No jargon, buzzwords, or passive constructions
- [ ] Specific enough to show credibility, general enough to allow flexibility
- [ ] Track framing matches the chosen track's audience
- [ ] Red Hat product names follow official naming (if applicable)
- [ ] Tone is conversational and plain-spoken per Red Hat guidelines

## References

- `references/cfp-guidelines.md` — CFP structure, title guidelines, writing principles, output template, common pitfalls
- `references/redhat-writing-guide.md` — Red Hat voice and tone, the 5 Cs of writing, top mistakes to avoid, product naming
