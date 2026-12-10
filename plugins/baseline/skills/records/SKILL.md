---
name: records
description: Shapes design documentation and maintains project journals, decision logs, and review logs. Use when writing or revising design documents, recording work in an enabled project log, recording or checking important decisions, or backfilling a decision log.
---

# Project Records

Apply the design-document guidance whenever writing or revising a design document. Create and maintain journals and decision logs only when the project enables them in `Project Specific Rules`. If the repository has a root `Extras/` folder, use `Extras/Journal/` and `Extras/Decisions/`; otherwise use its configured locations. Follow `baseline:review` for saving and publishing review reports.

Each kind of record has one job:

- Design documents describe the current intended conceptual model, responsibilities and contracts.
- Implementation documents explain how the code fulfils the design and track implementation progress, gaps and delivery plans.
- Usage documentation, including README.md, explains how to use the system as it is now. Keep documentation current and avoid historical framing.
- Decisions record why an important choice was made and what it binds.
- The journal records work as it happened.
- Reviews record the assessment of changes against the project's standards, decisions, and other relevant criteria.

Links follow the same split. Keep links in current documentation pointing at each target's current home, updating them in place when a target moves. The journal and other historical records, such as closed reviews, follow the Journal rules for links.

## Design Documents

Creating or changing a design document needs the user's confirmation first; see Confirming.

### Scope And Boundaries

A design document's primary purpose is to communicate the overall shape of the design clearly to its reader: the main concepts, how they fit together, and the commitments that hold them together. The rules below serve that purpose. When a correct detail would obscure the shape, move it later or out of the document.

A design states what any conforming implementation must honour: its concepts, relationships, responsibilities, contracts and invariants. Include ownership, failure behavior and algorithms where they define the design. The line between design and implementation is commitment, not level of detail. A precise data format that other components rely on is design; a high-level account of how particular code is organised is implementation.

Test each section, and each detail within it, with three questions in order:

1. **Commitment.** Could the implementation be replaced while this remains true? If it explains how particular code fulfils the design, or would need editing after a refactor that changes no behaviour, move it into implementation documentation.
2. **Necessity.** Does anything depend on it, such as callers, stored data, other components or correctness? If not, leave it open, even when it is implementation-neutral. A design so detailed that only one implementation could conform is an implementation written in prose. Where readers might assume a constraint that the design deliberately leaves open, say that it is open.
3. **Placement.** Does a reader need it to understand the whole? If so, keep it in the main reading path; otherwise place it later, as Progressive Disclosure describes.

Do not describe implementation-specific types and functions, source file layouts, framework wiring, or code walkthroughs. This prohibition also applies to appendices. Put these details in a linked implementation document. Brief references to an API or technology are allowed when they explain a conceptual contract or illustrate a replaceable option; they must not become instructions for implementing it.

Keep user instructions in usage documentation and delivery history in the journal. Include brief rationale where it helps explain the design. Decision records, when enabled, hold the authoritative binding choices and fuller consideration of alternatives.

### Progressive Disclosure

Start with the conceptual overview and the most important information. Develop each concept from its role and relationships to its contracts and specific detail. Keep essential rules, including invariants, ownership, failure behavior and boundary contracts, in the relevant concept section. Put optional supporting material in an appendix and omit detail that adds no useful context.

A necessary detail can still be in the wrong place. Keep the main reading path to the concepts and the contracts a reader needs to follow the whole. Put bulky contracts, such as a complete data format or every edge case of an algorithm, in a subsection of their concept in the detailed design, or in a separate design document linked from that concept when they are large enough to stand alone.

### Shape

Read [assets/design-document-template.md](assets/design-document-template.md) when creating or restructuring a design document. It illustrates a broad structure; adapt the headings and omit sections that have no useful content. Small designs can combine the overview and detail without adopting the whole template.

1. **Conceptual overview.** Open with a short account of the purpose, scope and central model. This can be unheaded introductory prose. Develop the broad model in several short concept sections when useful, with diagrams and a compact set of governing principles. Readers should understand the whole before its details.
2. **Terminology**, when needed. Place it after the conceptual overview, including any overview concept sections, and before detailed design. Give fundamental or ambiguous terms one concise definition each, keeping detailed rules elsewhere. Aim for roughly ten entries; if substantially more are needed, consider splitting the document or linking definitions. Link the project glossary when one exists. Consistent local recaps of shared terms are useful; avoid competing definitions.
3. **Detailed design.** Give each concept its own section, with subsections for its contracts and rules. A separate Detailed Design heading may group these after the conceptual overview. Choose heading levels that make those reading levels clear; they need not all be siblings. Brief recaps between overview, terminology and detail are allowed. Keep each detailed contract authoritative in one place.
4. **Open Questions**, when needed. State what remains unresolved without presenting it as an agreed rule.
5. **Related Documents**, when useful. Link implementation documentation, related designs and project records with a brief explanation of what each owns.
6. **Appendices**, when needed. Keep supporting material outside the main reading path: background, prior art, references and clearly deferred future possibilities. Distinguish future possibilities from current commitments, and avoid speculative implementation mechanics. Relevant prior art is distinct from revision history; the Currency rules govern accounts of previous versions of this design.

### Currency

Describe the current intended design in the present tense. Mark proposals briefly as proposed, and identify unresolved design questions explicitly. Keep implementation progress, gaps and delivery sequencing in a linked implementation document or journal.

When revising a design, remove superseded descriptions and sentences that answer questions only a reader of an earlier design would ask. Keep revision history in the journal and link decision records where useful. Include an account of earlier revisions in a design appendix only when requested.

For an explicit major redesign, isolate any necessary comparison with the previous design in a labelled section or appendix. Keep the main design self-contained and migration steps in implementation documentation. Incremental revisions do not need this comparison.

### Diagrams

Use diagrams where they clarify relationships, boundaries, flows or interactions more effectively than prose alone. Place a broad conceptual diagram near the overview and more detailed diagrams beside the concepts they explain, when useful. Do not add diagrams that merely decorate the document or repeat an already clear list.

Draw each diagram as a hand-written SVG file, which is both its editable source and its rendered image. Store it in the project's documentation tree, following its asset conventions, and embed it with alt text that says what the diagram shows. Give the SVG a `<title>` and a `<desc>` that describes the diagram in prose, and a solid background so it stays readable on dark themes. Keep it plain and legible: a system font, text no smaller than 12px, a small consistent palette, labels inside or beside their shapes, and arrows that do not cross text. Render it and check it visually for readable labels, clear flow and agreement with the text.

Diagrams in other formats, such as Excalidraw source and image pairs, can stay until they next need changing; then redraw them as SVG and remove the old files.

### Naming And Location

Name design documents `<Subject> Design.md`, such as `Datastore Design.md`. Name the corresponding implementation document `<Subject> Implementation.md`. Place both under `Extras/Documentation/` by default, optionally grouped together in a topic subfolder. An explicit project naming or location convention takes precedence; otherwise use these defaults. Link the documents when both exist without duplicating their detailed rules.

### Confirming

- Before creating or changing a design document, prepare the proposed text or diff for review, then ask a separate question naming each document and summarising the changes, including any changes to meaning, scope or structure. Only a direct yes to that question confirms the edit. Prepare drafts in the conversation or a temporary working file; keep the canonical document unchanged until confirmed.
- Agreement with a design, approval to implement code, or a general instruction to keep documentation current is not confirmation to write or rewrite the design document. A question that bundles design agreement with permission to edit does not count.
- Confirmation covers only the proposed edits. Do not expand a focused update into a rewrite, compaction or reorganisation. Present further changes separately for confirmation; do not ask again for edits already confirmed in the current scope.
- Apply this gate to all edits, including wording, links and diagrams, and to renaming, moving or deleting design documents. Correcting a link's target after the linked file moves or is renamed is the exception: it needs no confirmation, provided the link text and its meaning are unchanged.

### Compliance Checklist

Before reporting a design-document task complete, check each document against this list. Report any exceptions or unchecked items and their reasons.

- Concepts, responsibilities and contracts are distinct from implementation details, usage instructions, progress, delivery plans and historical records. No descriptions of implementation-specific types, functions, source file layouts, framework wiring or code walkthroughs remain in the main text or appendices. Any API or technology references explain the conceptual contract or an option, without prescribing implementation mechanics.
- Essential contracts, invariants, ownership, failure behavior and design-defining algorithms remain in their concept sections.
- A reader can grasp the overall shape of the design from the main reading path without wading through detail.
- Each detail is a commitment that callers, stored data, other components or correctness depend on. The design does not prescribe a single implementation, and deliberate freedoms are stated where readers might assume a constraint. The main reading path holds what a reader needs to understand the whole; bulky contracts sit in detailed subsections or linked design documents.
- A short opening states purpose, scope and the central model. Any overview concept sections and principles develop the broad model before terminology and detailed design. The hierarchy supports these reading levels without forcing flat headings.
- Terminology contains concise definitions of fundamental or ambiguous terms, links any project glossary and keeps detailed rules in the concept sections. Recaps agree with their authoritative definitions and contracts.
- Optional sections earn their place. Appendices contain supporting material, and the main design is self-contained.
- The document describes the current intended design in the present tense; proposal status and unresolved questions are explicit.
- Superseded descriptions and revision-history framing have been removed. Any appendix about earlier revisions was requested; any previous-design comparison is necessary to an explicit major redesign and isolated from the main design. Background, prior art and brief rationale are relevant, and deferred possibilities are clearly distinguished from current commitments.
- Diagrams are used where they improve understanding. Each is an embedded SVG with a title, description and alt text, has been rendered and checked visually, and agrees with the text.
- The filename is `<Subject> Design.md` under `Extras/Documentation/`, optionally in a topic subfolder, or an explicit project convention accounts for the difference. A corresponding implementation document uses `<Subject> Implementation.md` in the same home.
- Links to implementation documentation, glossaries and enabled project records resolve and point to the appropriate source without duplicating its detailed rules.
- The proposed text or diff was presented and a separate confirmation obtained for the named documents before editing them. The final diff stays within that scope, including any diagram, naming or location changes; no unreviewed rewrite or cleanup was added.

## Journal

- Add a dated Markdown entry when a session produces context worth preserving: implementation work, research, experiments, approaches tried, findings, open questions, and ideas still to try.
- Keep `index.md` updated as the guide to the journal, because filenames only give rough chronology. It describes where each entry ended up: when a follow-up changes an entry's outcome, update its index line.
- Give each entry a Title Case heading without a date, since the filename carries it. Its index line uses the date followed by that same title.
- Treat entries as history. Do not rewrite past entries to match later changes; record the change in a new entry or a clearly separated follow-up section.
- Write links in a new entry as relative links. A relative link shows its target as it is now, not as it was when the entry was written, so an old entry's links drift as their targets are revised. Accept that for ordinary revisions: the entry's date tells a reader when to look at the target's history.
- Convert a link in a past entry to a permalink when drift would mislead or the link would break:
  - the target is moved, renamed or removed; or
  - a revision removes or reverses what the entry cites, such as a decision that changes direction or a section that is deleted.

  Make the conversion in the same change that causes it. Point the permalink at the target as it stood in the commit where the entry first carried the link, and leave the link text as written. Never repoint a past entry's link at a current document that replaced its target.

  For links that are now broken, `agt links --fix-history` makes the conversion: it rewrites broken links in the journal and reviews folders as permalinks at that commit, and `agt links` reports any that remain. Convert by hand a link that still resolves but would mislead.
- Correcting links this way is link maintenance, not rewriting history, and needs no confirmation. The same applies to other historical records, such as closed reviews.
- Link entries to the decisions they establish or apply.
- When the repository has a current research summary or implementation plan, keep it aligned with the code and journal rather than simply listing journal entries.

## Decisions

### What to record

- Propose a decision record only for a distinct binding rule that would govern work the project is reasonably likely to need. Judge this from what the project does and how it is likely to evolve. Record one such rule per file, with its scope and the reasons that should prevent its accidental reversal.
- For example, an application can reasonably be expected to gain actions over time. Choosing a command pattern establishes how to implement those new actions.
- Keep standalone design and implementation choices and their rationale in the owning documentation. For example, the internal design of a single JSON parser belongs with that parser. A shared parser contract can merit a decision record in a project likely to add support for more formats.
- Check existing decisions and the owning documentation before proposing a record. Put an application of an existing rule in the owning documentation. If the policy itself changes, propose revising its existing record. Keep naming and emergent or unconfirmed directions in the journal.
- Check decisions before proposing a design or changing code. If the work would conflict with a decision, raise it with the user instead of diverging.
- State each decision so its policy can be applied on its own. Keep cross-references sparse. When one decision genuinely depends on another, place the prerequisite earlier in the log and link back to it. Resolve ordering before assigning numbers where possible. Discuss renumbering published records before changing their identifiers or links.

### Confirming

- Before writing or changing any decision record, ask a separate question that names the record (its new number and title, or the existing decision being amended) and summarises what it will say. When an existing decision changes direction, propose revising it in place by default and offer a new superseding decision as the alternative before asking for confirmation of the chosen edit. Only a direct yes to that confirmation question authorizes the edit.
- Agreement with a design or policy choice is not confirmation to record it, and a question that bundles the two does not count. Changes to existing decisions, including added cross-reference or "Refined by" lines, need the same confirmation. Correcting a link's target after the linked file moves or is renamed is the exception: it needs no confirmation, provided the link text and its meaning are unchanged.

### Shape

All decision records are intended to be read in full into a session. Their combined size matters: keep each compact and free of unnecessary bureaucracy and repetition. Include sections only when they add useful information, describe actual alternatives, and state each rule once.

Justifying a record establishes a home for its binding rules, scope and essential rationale. It does not justify including the surrounding design or implementation. Apply this boundary to every section of the record.

State the general rules the policy or approach defines. For each specific detail, ask whether it could change while those rules remained true; if so, put it in supporting documentation. Name a technology, type, API or format only when selecting or constraining it is itself part of the binding choice. Models, algorithms, component interactions, examples and implementation mechanics belong in linked design or implementation documentation, with only the information essential to state the binding rules retained in the record.

Do not include details that will go out of date or are likely to change; for example, planned implementation work or temporary technical decisions.

Follow the repository's existing naming scheme; default to `NNNN-short-title.md`. Use the following order, omitting optional sections that add nothing:

1. **Title, status and date.** Add relationship lines such as Refines or Supersedes only when they clarify a real dependency or replacement, linking the other record. Omit administrative metadata and change logs. A revision line gives its date only; Git records what changed.
2. **`## Decision`.** Lead with the binding choice, its scope and the rules later work must follow, in a few concise paragraphs or bullets. Incorporate essential obligations and applicability limits beside the rules they qualify. Do not add a separate summary.
3. **`## Context`**, when needed. Include only the project constraints and rationale needed to understand why the rules apply. Keep subsystem background in its design documentation and omit explanations already clear from the decision.
4. **`## Alternatives considered`**, only when actual alternatives and the reasons for choosing between them help prevent accidental reversal. Keep it brief and distinguish rejected options from those retained for later.

Write in the present tense, as current fact and intent. Keep the binding rules and context needed to follow them in the record itself. Link directly to design documents for fuller models, mechanisms and examples; do not reproduce those documents or turn the decision into a design specification. Do not link to implementation plans, delivery order or implementation status.

### Changing decisions

- Decisions state current intent and the reasons for it. When a decision's direction changes, revise it in place with a dated Revised line. Keep the reasons that still guard against returning to a rejected option, and remove reasons that no longer apply. Git and the journal preserve the history.
- Add an amendment beside the original only when it adds information that prevents an accidental reversal and reads more clearly there. A changed premise does not automatically require a new record. Use a new superseding decision only when the user confirms that alternative for a concrete reason, such as a requirement to retain an immutable, independently citable approval.
- Prefer one authoritative account of the current decision. Chains of superseding records add reading overhead and can leave ambiguity about which earlier reasons and constraints still apply.
- Obtain the confirmation required above before changing a decision. Ask for clarification when the intended documentation change is ambiguous.
- When a decision is folded into another, reduce it to its title, status lines and a pointer to the decision that now holds it.
- When compacting a decision, move anything still useful into the appropriate documentation rather than discarding it.
- Keep a clear link between decisions and the journal entries or documentation that provide context and evidence for them.

### Compliance Checklist

Before reporting a decision-record task complete, check each record and report any exceptions or unchecked items:

- It establishes a distinct binding rule that would govern work the project is reasonably likely to need.
- The record contains enough scope, rules and context to apply it correctly without reconstructing essential constraints from linked documents.
- Every section and metadata line adds useful information. Essential obligations and applicability limits sit with the rules they qualify; implied conclusions and repeated summaries, rules and rationale have been removed.
- Every section stays within the general rules, their scope and essential rationale. Specifics that could change without changing those rules live in supporting documentation; a named technology, type, API or format is essential to the binding choice itself. Nothing links to an implementation plan, delivery order or implementation status, or states details likely to go out of date. Links resolve, and removing detail has not removed binding constraints or useful evidence.
- Alternatives describe actual choices and useful trade-offs; deferred possibilities are distinct from accepted rules.
- The required confirmation was obtained for creating or changing the record. For a changed direction, revision in place was proposed as the default and a new superseding decision offered as the alternative. An in-place revision has a dated Revised line and preserves still-useful reasons; a superseding decision follows the user's confirmed choice.

## Backfilling a Decision Log

- When a project first adopts decision records after work is already underway, offer to backfill the log as a separate choice. Start with future decisions if the user declines. Look for past candidates only when the user requests or accepts backfill.
- When backfilling a decision log, apply the same test for a distinct binding rule and a reasonable expectation of future work it will govern. Look for already established rules in the design documents, journal, `README*`, code structure and dependencies.
- Present them as a short list, each with a one-line summary and its evidence.
- Record only the candidates the user confirms.
- List unconfirmed or still-emerging candidates as deferred in a journal entry when the project keeps a journal; otherwise report them.
