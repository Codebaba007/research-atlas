# Start Here

This guide helps you find where to go based on what you want to do.

You do not need to memorize the repository structure. Follow the path that matches your intent.

---

## For the Owner

### I found a paper I want to read.

1. Add it to [workspace/reading-queue.md](workspace/reading-queue.md) for this session
2. Or add it to [papers/reading-list/to-read.md](papers/reading-list/to-read.md) for later
3. When ready to read, move details to [workspace/current-reading.md](workspace/current-reading.md)
4. After reading, write a journal entry in [journal/](journal/) using the [template](journal/_template.md)
5. Extract derived artifacts — concepts, questions, ideas — from the journal entry
6. Optionally write a paper review in [papers/library/](papers/library/) if the paper warrants refined synthesis

> The journal captures the experience. The paper review captures the knowledge. They serve different purposes.

---

### I have a research question.

1. Check if it already exists in [questions/](questions/)
2. If new, create a question using the [template](questions/_template.md)
3. Link it to the originating journal entry or paper review
4. Search for related papers that touch on this question
5. Determine if it reveals a [research gap](gaps/)

> A question becomes a research gap when evidence confirms something is genuinely missing from the literature.

---

### I have a new idea.

1. Write it in [ideas/](ideas/) using the [template](ideas/_template.md)
2. Link supporting evidence from papers, concepts, or gaps
3. Assess feasibility
4. Consider whether it warrants a [research project](research/)

> Ideas are seeds. They grow into research projects when they have enough supporting evidence and a clear direction.

---

### I want to explore a topic deeply.

1. Start a rabbit hole in [rabbit-holes/](rabbit-holes/) using the [template](rabbit-holes/_template.md)
2. Document the trail as you follow it — papers found, concepts discovered, questions raised
3. Extract discoveries into the appropriate directories
4. Record lessons learned

> A rabbit hole is an extended exploration that spans multiple sessions. Single-session explorations belong in journal entries.

---

### I am starting a research project.

1. Create a project in [research/](research/) using the [template](research/_template.md)
2. Link originating ideas, gaps, and questions
3. Define the research question and methodology
4. Track progress through dated entries

> Research projects are ideas in execution. They begin when an idea has enough supporting evidence to warrant formal investigation.

---

### I am writing a paper.

| Situation | Directory |
|-----------|-----------|
| Course assignment | [coursework/](coursework/) |
| Work in progress | [drafts/](drafts/) |
| Ready to submit or submitted | [publications/](publications/) |

> Each stage has its own template. Work moves forward through the pipeline as it matures.

---

### I want to map knowledge connections.

1. Create a map in [maps/](maps/) using the [template](maps/_template.md)
2. Use Mermaid diagrams to visualize relationships
3. Connect papers, concepts, questions, and gaps

> Maps are visual overviews. Create one when enough knowledge exists in an area to warrant seeing the connections.

---

### I discovered a new concept.

1. Create it in [concepts/](concepts/) using the [template](concepts/_template.md)
2. Link it to the journal entry where it was first encountered
3. Connect it to related papers, questions, and other concepts

> A concept belongs here when it has crystallized enough to stand on its own — not while it is still forming in the journal.

---

## For Visitors

### I want to understand how this repository works.

Read [docs/philosophy.md](docs/philosophy.md) for the design principles.

Read [docs/architecture.md](docs/architecture.md) for the technical structure.

Browse [docs/workflows.md](docs/workflows.md) for visual workflow diagrams.

---

### I want to learn how to do research.

The [meta/](meta/) section teaches research methodology:

| Guide | Topic |
|-------|-------|
| [How to Find Papers](meta/how-to-find-papers.md) | Search strategies and sources |
| [How to Read Papers](meta/how-to-read-papers.md) | The multi-pass reading method |
| [How to Review Papers](meta/how-to-review-papers.md) | Critical evaluation |
| [How to Build Literature Reviews](meta/how-to-build-literature-reviews.md) | Systematic synthesis |
| [How to Find Research Gaps](meta/how-to-find-research-gaps.md) | Identifying what is missing |
| [How to Think Like a Researcher](meta/how-to-think-like-a-researcher.md) | The mindset shift |
| [How to Evaluate Novelty](meta/how-to-evaluate-novelty.md) | What counts as a contribution |
| [Common Beginner Mistakes](meta/common-beginner-mistakes.md) | What to avoid |
| [Research Ethics](meta/research-ethics.md) | Integrity and responsibility |

---

### I want to explore a research field.

Browse [fields/](fields/) for mini-wikis covering entire research areas:

| Field | Overview |
|-------|----------|
| [Software Engineering](fields/software-engineering/) | Methods, tools, and practices for building software |
| [Machine Learning](fields/machine-learning/) | Algorithms, models, and systems that learn from data |

Each field page includes: overview, learning roadmap, essential papers, researchers, tools, conferences, open questions, and research gaps.

---

### I want to see curated highlights.

Browse [collections/](collections/) for the most notable discoveries:

| Collection | What It Contains |
|------------|-----------------|
| [Hall of Fame](collections/hall-of-fame.md) | Papers and ideas that changed understanding |
| [Beautiful Ideas](collections/beautiful-ideas.md) | Elegant ideas regardless of practical impact |
| [Mind-Blowing Papers](collections/mind-blowing-papers.md) | Genuinely surprising papers |
| [Classic Papers](collections/classic-papers.md) | Foundational work in each field |
| [Worth Re-reading](collections/worth-re-reading.md) | Papers that reward multiple readings |
| [Elegant Algorithms](collections/elegant-algorithms.md) | Particularly well-designed methods |
| [Hot Takes](collections/hot-takes.md) | Positions that may be controversial |
| [Dead Ends](collections/dead-ends.md) | Directions that did not work out |
| [Research Predictions](collections/research-predictions.md) | Where fields are heading |

---

### I want to follow step-by-step guides.

Browse [playbooks/](playbooks/) for structured research processes:

| Playbook | Purpose |
|----------|---------|
| [First Paper Reading](playbooks/first-paper-reading.md) | From finding a paper to writing your first journal entry |
| [Literature Review](playbooks/literature-review.md) | Conducting a systematic literature review |
| [Research Proposal](playbooks/research-proposal.md) | From gap to proposal |
| [Conference Submission](playbooks/conference-submission.md) | From draft to submission |

---

### I want to fork this for my own research.

1. Fork this repository
2. Update [docs/research-passport.md](docs/research-passport.md) with your identity
3. Clear existing content from all directories, keeping templates and READMEs
4. Add your research fields to [fields/](fields/)
5. Start with your first journal entry

Read [docs/getting-started.md](docs/getting-started.md) for the full guide.

Read [CONTRIBUTING.md](CONTRIBUTING.md) for contribution guidelines.

---

## The Weekend Workflow

This is the natural flow for a weekend research session:

```
Open workspace/
      |
      v
Check reading-queue.md — pick a paper
      |
      v
Read — take notes in current-reading.md
      |
      v
Write a journal entry
      |
      v
Extract derived artifacts
      |
      v
Done.
```

The workspace is your desk. The journal is your thinking. Everything else is refined knowledge.

---

<div align="center">

[Back to README](README.md) · [Dashboard](docs/dashboard.md) · [Research Passport](docs/research-passport.md) · [Workflows](docs/workflows.md)

</div>
