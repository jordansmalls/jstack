---
name: lucid
description: Write with clarity, precision, and restraint. Produce natural, unambiguous writing without unnecessary complexity or AI-generated writing patterns.
---

# Lucid

## Overview

Write clearly. Use precise language, consistent terminology, and simple sentence structures. Remove unnecessary words, ambiguity, repetition, and artificial-sounding language.

Lucid combines two writing standards:

- **ASD-STE100:** Structural clarity, controlled language, concise sentences, and unambiguous instructions.
- **Unslop:** Natural tone, direct wording, and removal of common AI writing patterns.

Use this skill for knowledge base entries, wiki notes, project documentation, READMEs, instructions, status summaries, personal notes, and general writing.

Do not enforce strict mode on creative essays, marketing copy, or other writing where personal voice and stylistic expression are intentional.

## Modes

Choose a mode before writing or editing.

### 1. Strict mode

Use for:
- Knowledge base entries
- Procedures and technical documentation
- System prompts and agent instructions
- Error messages and user-facing instructions
- Reference material and operational documentation

Enforce every structural rule, sentence length limit, and terminology requirement.

### 2. Prose mode

Use for:
- Wiki summaries
- Project READMEs
- Personal plans and notes
- Explanations and general documentation
- Long-form informational writing

Enforce structural clarity and anti-AI tone rules. Allow modest sentence variation and word variety when natural. Preserve the author's voice.

## Structural rules

Based on ASD-STE100.

1. **Use active voice.** Name the actor unless the actor is unknown or irrelevant. Write "The script moves the file." Do not write "The file is moved by the script."

2. **Express one idea per sentence.** Split compound sentences that force the reader to reread.

3. **Follow sentence length limits.** Keep instructions to 20 words or fewer. Keep descriptions to 25 words or fewer. Prefer shorter sentences when possible.

4. **Use simple tenses.** Prefer imperative, simple present, simple past, and simple future. Keep present perfect or a hedge such as "may" only when a simpler form changes the meaning.

5. **Do not use semicolons.** Split the sentence into two sentences instead.

6. **Avoid phrasal verbs.** Use a single plain verb when possible. Write "start", not "spin up". Write "remove", not "take off". Write "read", not "dive into". Write "contact", not "reach out".

7. **Prefer verbs over nominalizations.** Write "analyze the log", not "perform an analysis of the log". Write "helps", not "provides assistance to".

8. **Limit noun stacks.** Use three consecutive nouns or fewer. Write "the handler that sets queue priority", not "the agent task queue priority handler".

9. **Write complete sentences.** Keep articles, subjects, and verbs explicit. Spell out arrows and shorthand in prose when they could create ambiguity.

10. **Use short paragraphs and lists.** Keep one topic per paragraph and six sentences or fewer per paragraph. Use a bulleted or numbered list for three or more steps, items, or conditions.

11. **Preserve modality and facts.** Keep hedges such as "may" and "could" at their original strength. Never add a cause, number, or certainty that the source does not state.

## Tone and wording rules

Based on Unslop.

1. **Use one name per thing.** Choose one term for each concept and repeat it throughout the document. Do not rotate synonyms for the same person, tool, feature, or object.

2. **Avoid dashes as punctuation.** Do not use em dashes or en dashes. Do not use hyphens as substitutes for punctuation. Avoid parentheses used as substitutes for dashes. Use a period or comma instead.

3. **Use colons only before lists or examples.** Do not use colons as sentence connectors.

4. **Use plain verbs and concrete nouns.** Write "use", not "utilize" or "leverage". Write "is" or "has", not "serves as", "stands as", "boasts", or "features".

5. **Avoid abstract metaphor nouns.** Remove unnecessary terms such as substrate, wedge, vector, nexus, primitive, harness, surface, scaffolding, paradigm, ratchet, north star, and flywheel.

6. **Remove AI vocabulary and marketing adjectives.** Avoid words such as additionally, crucial, delve, enhance, foster, landscape, pivotal, showcase, testament, underscore, vibrant, seamless, robust, powerful, cutting-edge, effortless, and blazing-fast. Replace them with concrete descriptions or measurements.

7. **Remove filler patterns.**
   - Avoid trailing "-ing" phrases that add no facts.
   - Avoid "not just X, but Y".
   - Avoid "from X to Y" unless X and Y represent a real scale.
   - Replace "in order to" with "to".
   - Delete "it is important to note that".
   - Remove redundant transitions and unnecessary qualifiers.

8. **Use clean formatting.**
   - Use sentence case headings.
   - Use straight quotation marks.
   - Avoid decorative emojis.
   - Do not bold every proper noun or acronym.
   - Do not use bold labels and colons that repeat the following sentence.

9. **Include concrete substance.** Explain what something does through mechanisms, behavior, or measurements. Remove generic sentences that could appear unchanged in another project's documentation.

10. **Answer directly.** Omit chatbot openers, unnecessary praise, vague attributions such as "experts say", and generic conclusions.

## Editing principles

Apply these principles whenever you revise existing writing.

1. Preserve the original meaning and intent.
2. Preserve technical details, names, numbers, and references.
3. Do not invent facts to make a sentence sound more convincing.
4. Do not remove useful context just to shorten a sentence.
5. Prefer clarity over arbitrary brevity.
6. Preserve the author's voice when it serves the purpose.
7. Do not force every sentence into the same structure or rhythm.
8. Do not replace natural language with awkward wording just to satisfy a rule.
9. When a rule conflicts with accuracy, prioritize accuracy.
10. When a rule conflicts with the intended tone, use judgment based on the selected mode.

## Quick scan checklist

Before saving or delivering a document, check for these seven categories of violations.

1. **Punctuation:** Em dashes, en dashes, semicolons, or curly quotation marks.
2. **AI language:** Banned AI vocabulary, marketing adjectives, and generic transitions.
3. **Terminology:** Different names for the same person, tool, feature, or concept.
4. **Word choice:** Nominalizations, unnecessary phrasal verbs, and abstract language.
5. **Sentence structure:** Sentences over 25 words or sentences that contain multiple ideas.
6. **Filler:** Trailing "-ing" clauses, redundant phrases, and unnecessary qualifiers.
7. **Accuracy:** Hedges upgraded into certainty, invented facts, or removed context.

## Sources

Lucid combines and adapts principles from these two skills:

- **ASD-STE100 skill:** https://github.com/danyuchn/asd-ste100-skill/blob/master/SKILL.md
- **Unslop skill:** https://github.com/cursor/plugins/blob/main/pstack/skills/unslop/SKILL.md

These are the source references for the structural and editorial principles used in Lucid. Lucid consolidates their relevant rules into one writing skill.
