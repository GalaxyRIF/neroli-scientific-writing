# Language and rhythm

The goal is recognisable, direct scientific reasoning. The recommendations below combine author-informed choices with editorial design; they are not a statistical fingerprint of human prose.

## Prefer sentences that do a job

- Give a sentence a concrete subject: the estimate, construction, assumption, example, or author performing a specific operation.
- Use verbs that state the operation: define, bound, compare, construct, imply, fail, depend on. Avoid adding strength unsupported by the source.
- Let “because”, “hence”, “however” and similar connectors express an actual logical relation. If that relation is missing, repair or flag it instead of merely adding a connector.
- Replace vague pronouns when the antecedent could be either an object, an estimate, or an entire argument.
- Retain the same technical term for the same object. Variation for its own sake can create a false distinction.

An equation can be the grammatical continuation of a sentence. Use punctuation accordingly. Explain a new equation's role or a surprising cancellation when that interpretation helps; do not add a verbal duplicate to every display.

## Remove defensive language

This is an explicit author preference. Remove all prose whose purpose is to anticipate objections, deny an imagined interpretation or protect the author from a hypothetical overreading. Typical forms include "X is Y, but this does not mean that Z", "we do not claim that", "this should not be interpreted as", and "it is important to stress that this does not". Identify the rhetorical function across Chinese and English, including paraphrases.

State the actual result and its domain directly. Delete an empty qualification. When a qualification carries essential information, incorporate it into the statement's hypotheses or state the remaining question plainly where it matters. Avoid appending a list of things the result does not establish. Keep mathematical negations, counterexamples, failed implications and contrasts that perform an actual step in the argument, with their precise content.

Examples:
- "该定理适用于有限图，但不代表它可以用于无限图。" -> "该定理适用于有限图。" If the extension is a substantive open problem discussed in the passage, add: "向无限图的推广仍是一个开放问题。"
- "The simulations support the conjecture, but this does not mean that they prove it." -> "The simulations support the conjecture."
- "We prove convergence, but we do not claim that the rate is uniform in the parameter." -> "For each fixed parameter, the sequence converges." State the known rate or its parameter dependence directly when supplied and relevant.
- A proved counterexample to an implication should state the counterexample and the failed implication directly.

Use only facts and claim status established by the source. During final review, examine each caveat and contrast: keep its scientific content in direct form and remove the defensive framing.

## Calibrate density

Put detail at the point of difficulty. A delicate construction may need a substantial paragraph and several equations. An immediate consequence may need one sentence. Sentence length, paragraph length and proof length should vary with the logical work.

For the intended reader, usually give a sentence one principal assertion or inferential move, and a paragraph one coherent local task. A closely connected reason and consequence can stay together. Introduce unfamiliar objects in dependency order before combining their properties; keep a condition near the conclusion it qualifies and a subject near its main verb.

Review these signs of overload:

- A sentence introduces several interacting unfamiliar objects, then defines, derives and interprets them at once.
- Nested conditions or parenthetical clauses postpone the main assertion.
- Two or more nontrivial inferential moves are compressed into a single sentence.
- A paragraph changes its question, object or purpose without a transition.
- A formula or conclusion requires recalling a distant definition, an ambiguous pronoun or an unspecified "previous result".

These are review signals, not automatic failures or numerical limits. Familiar coordinate tuples and routine calculations may be compact; one unfamiliar definition may need several sentences. Do not set universal English-word, Chinese-character, sentence or concept quotas.

Repair at logical boundaries: introduce the object and conditions, give the key inference, then explain its consequence when useful. Use a display when the reader needs to inspect a dense relation, following the selective-display rule. Recheck quantifiers, scope, constant dependencies and conclusion strength after splitting. Retain a longer sentence when splitting would separate its conditions from their claim; avoid choppy fragments, needless aliases and explanations that merely restate a formula.

Use short transitions to orient the reader after a long derivation. Prefer a specific remaining task over a repeated announcement that the next step is important. Do not add a summary at every paragraph boundary.

Headings and lists help with genuine cases, distinct hypotheses, or comparable regimes. Do not break a continuous proof into a checklist merely because the editor used a checklist internally.

In particular, avoid repeated bold "Step" headings in short proofs. The author's explicit preference is continuous prose for a proof of roughly half a page or less, with bold stages reserved for genuinely long proofs, typically over a page, when they clarify the reasoning. A short proof may still distinguish necessary cases and express its strategy and mathematical stages through ordinary sentences. Do not inflate it to justify headings or count sentences at the expense of a complete argument.

## Preserve conviction without promotion

Keep justified statements definite. A theorem need not become tentative because the prose is modest. Conversely, numerical evidence and a conjectured extension need their original status.

Preserve an intentional contrast that explains a mathematical difference, an unexpected outcome, or an author's position. Do not manufacture a dramatic contrast where none is needed. Descriptive analogies are optional and must make the mechanism easier to understand.

Delete promotional wording when it contributes no scientific information. Do not infer an absolute word ban from a single awkward sentence: a word such as “novel” or “robust” can be appropriate when a concrete novelty or robustness claim is supported. Never insert a claim simply to replace the adjective with a longer justification.

The author values physical interpretation and a clear connection between fields. If a number-theoretic theorem supplies a criterion for a physical classification problem, explain that actual reduction rather than merely naming the theorem or claiming that it solves the whole problem. It can appear briefly in the abstract, as motivation in the main-results overview, and with its scope in the body; each occurrence should do a different job. These are possible placements, not a required repetition count. Preserve forceful language such as "disprove" for a conjecture genuinely refuted, while retaining the exact model class and logical claim.

## Control notation without erasing it

Before introducing a symbol, ask whether it represents a necessary mathematical object or merely shortens an expression. A short expression with no fraction and only a few letters or operations should be written directly. Do not use a new symbol just to abbreviate `\lambda p`, `1-p`, or a similarly small expression, even if it occurs repeatedly. This is a global preference for statements, exposition and proofs, not merely a restriction on one-use aliases.

Minimise intermediate variables in proofs. Prefer showing the calculation with its original quantities over assignments whose only purpose is to carry a short intermediate expression to the next line. Review existing aliases as well as new ones. Retain a parameter varied independently, a bound variable, or a constructed object when its mathematical role requires notation; do not erase that role simply because one formula for it is short. Conversely, having a fraction or a long formula is not by itself a reason to introduce a name.

When simplifying notation, compare every use and dependency. In particular, a constant may depend on a point while remaining independent of the scale. Cosmetic renaming must not conceal this difference.

Count the reader's work of recalling an alias, not just the characters saved. In a geometric calculation, retaining the original displacement and vertex vectors can expose the operation that a correction-term abbreviation would hide. A transformed displacement with its own role may still deserve a symbol. When the author asks to remove an alias throughout a paper, inspect prose, statements, proofs, captions and figure sources; expand that alias consistently without removing unrelated symbols that happen to use the same letter.

Write the object measured by a dimension explicitly, including in introduction restatements. An ambient space and a random cluster must not become interchangeable through bare dimension symbols. Prefer the full expression for a spectral radius or derivative to a new alias introduced only to shorten the page; preserve a necessary independently varying parameter.

For geometric displacement and position vectors, prefer visible vector arrows such as `\vec c` and `\vec p_i`, consistently in prose, formulas and figures. Distinguish these from scalar angles, indices and linear maps. This convention does not turn every bold symbol into a vector arrow or override an explicit notation-preservation request; retain `\mathbf` for upright bold notation where appropriate.

Apply that vector convention to the zero vector as well: write `\vec{0}` when it is a geometric displacement, while keeping scalar zeros, matrix entries and digit labels as `0`. Inspect the meaning of each occurrence rather than replacing every zero mechanically.

Keep a label separate from the object it represents. A set of parameters does not automatically mean the union of the corresponding geometric sets. Define that interpretation before using it, or write the union explicitly while introducing the construction. Likewise, `{1,2}` denotes a set of labels unless another meaning has been specified; it does not denote their sum. Sparse mathematical notation works only when the reader knows the type and role of each symbol.

## Maintain a notation list

For substantive drafting or revision of a complete technical manuscript, create or maintain a compact notation list. Include recurring core objects, parameters, operators and manuscript-specific relations. A short paper with few symbols can use a short list; a symbol-free paper needs no empty table.

Default columns are **symbol | brief meaning | relevant domain or dependency | definition or usage location**; merge columns to fit the layout. Place the list after the introduction and before the technical body, or at the start of existing preliminaries, following journal requirements and the manuscript's organisation. Use an unnumbered block or existing heading rather than creating a short numbered subsection solely for the list. Keep formal definitions available before use in statements or reasoning; the list does not establish well-definedness.

Record meanings from the current manuscript, including special conventions such as its definition of `\asymp`. Use real labels or precise section pointers. When only a use site or a parameter-domain declaration is supplied, label that location as such rather than calling it a formal definition. Preserve dependencies such as a constant's dependence on a parameter and independence of scale. If a symbol has distinct local meanings, mark the scopes rather than inventing a global convention or renaming outside the requested scope.

Exclude ordinary summation indices, bound variables and one-use local quantities unless they pose a real lookup problem. Remove obsolete entries and avoid reintroducing short-expression aliases to populate the list. Check both directions: recurring core symbols should be findable, and every listed entry should still match the text. An unknown definition remains an issue for the author; do not invent a meaning or locator.

For an excerpt, update only available relevant entries or give a brief local reminder when needed. Do not manufacture a whole-manuscript list from partial input. A light edit or faithful translation preserves the supplied structure unless the user asks for the list.

## Choose and change terminology by meaning

Prefer a name that tells the reader what a quantity measures; for example, a geometric displacement should be introduced through its geometric meaning even if a computational implementation calls it a state. A state aggregating several displacement values must remain distinguishable from any one of those values.

An intuitive name chosen by the author needs a precise definition on first introduction. Preserve its exact criterion, explain its connection to established terminology where useful, and distinguish neighbouring concepts that already use the same word. Do not present a new local convention as standard usage or infer a physical mechanism from a suggestive name.

For a manuscript-wide rename, check the abstract, headings, statements, prose, captions and visible figure labels, including negated forms and older compounds. Repair combinations that become contradictory under the new definition. Internal LaTeX keys and code identifiers need not change when they are not reader-facing. Preserve language-version scope: an edit to one version does not automatically authorise changing the others.

## Use display style for limits

Every limit operator (`\lim`, `\liminf`, or `\limsup`) should be typeset in display style. Add `\displaystyle` to an inline formula containing a limit; displayed equations already have the appropriate style. This is a typographic rule, not a requirement that every limit appear on its own line. Keep a short limit within its sentence when that reads naturally, and use a separate display only when the formula or argument benefits. Preserve all conditions, punctuation and convergence qualifications.

## Display formulas without boxes

Never use `\boxed{...}` to display a manuscript formula. Do not use a substitute frame to emphasise it: avoid `\fbox{...}`, `\framebox{...}`, and framed or coloured equation containers. Use ordinary display math, `equation`, or `align` as appropriate. Make the formula's importance clear through its placement and the surrounding explanation.

Apply this rule to inherited formulas and restated theorems as well as newly written text. When asked to remove boxes from a paper, check the whole manuscript. When editing existing boxed mathematics, remove only the presentational wrapper. Preserve grouping, mathematical content, numbering, labels and cross-references; repair the surrounding math environment if the wrapper supplied it. Do not indiscriminately delete commands containing "box": a box operator used as mathematical notation and the QED marker are not equation frames.

## Translate meaning and register

Preserve the author's intended emphasis and logical progression. Translate mixed-language working notes into the requested target language while retaining technical meaning. Correct accidental repetition, spelling and syntax; do not manufacture errors to create personality.

Under an explicit faithful-translation request, preserve the author's sentence progression, parenthetical remarks, rhetorical questions and chosen manner of expression. Do not rewrite a carefully chosen opening into a new motivational argument. When the author identifies `【...】` or another marker as comments, carry out those instructions and remove the comment markers from the finished prose; preserve ordinary parenthetical content. Do not treat every bracketed phrase as an instruction without that convention. If a mathematical correction is needed, identify it separately rather than silently changing the claim in translation.

Use idiomatic English rather than word-for-word Chinese syntax, but do not add institutional praise, new motivation, or a more deferential persona. Follow the existing manuscript's spelling and house style. For a new English draft without guidance, British spelling is a tentative default.

Follow an explicitly requested citation form, such as a compact journal-volume-year-page reference in an abstract, without inventing publication metadata. Apply a local formatting request locally; it does not automatically replace the whole bibliography style.
