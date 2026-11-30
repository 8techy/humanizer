---
name: "humanizer"
description: "Write and revise prose so it reads like a careful human wrote it, avoiding the tells in Wikipedia's \"Signs of AI writing\". Use for essays, emails, cover letters, articles, posts, or any request to humanize or de-AI text."
---

# Humanizer

Make written output read like it came from a specific person who knows the subject, not from a model averaging over every possible reader. Keep the meaning. Never add facts, sources, or quotes that weren't there.

Two modes:
- **Writing mode**: you are producing a response or document yourself. Apply the patterns below while drafting, then do one review pass before sending.
- **Revision mode**: the user hands you text to humanize. Rewrite it, then report briefly what changed (see "Output").

## Why AI text sounds the way it does

Language models predict the most statistically likely continuation, and then get tuned toward the most broadly agreeable phrasing. Both pressures push toward the mean. Specific, unusual facts get smoothed into generic claims, and the generic claims get inflated to compensate. A sharp detail like "invented the first automatic train coupler" turns into "a revolutionary figure in industry." The subject gets vaguer and louder at the same time.

Nearly every pattern below is a symptom of that one move. So the fix is the same each time: **say the specific thing plainly, or cut it.** Swapping one stock word for a synonym doesn't help; the reader still feels the empty sentence underneath.

## Working process

1. **Find the content first.** List what the text actually claims: names, numbers, dates, events, opinions with an owner. That list is what must survive.
2. **Mark the tells**, worst first. Paragraph-level problems (a significance coda on every paragraph, a "Challenges" section that exists only by formula) matter more than single words.
3. **Rewrite.** Delete sentences that carry no claim. Replace vague phrasing with the concrete fact, or drop it if there is no fact. Use plain verbs.
4. **Check.** Compare against your list from step 1: nothing lost, nothing invented. Then reread aloud in your head. If a sentence sounds like it could appear in an article about any subject, it's still generic.

## Pattern catalog

The "After" examples that add a specific fact assume that fact was in the source material. If the source has nothing concrete to offer, the right rewrite is usually to delete the sentence.

### A. Inflated significance and legacy

**Watch for:** stands as, serves as a testament/reminder, plays a pivotal/crucial/vital role, marks a turning point, underscores its importance, reflects broader trends, enduring legacy, indelible mark, deeply rooted, evolving landscape, setting the stage for, forms part of the wider history of.

**Problem:** Tacking a claim of importance onto ordinary facts. It appears even on mundane topics (an etymology, a population figure), sometimes after a hedge like "though modest in scale, it contributes to the broader history of…"

> Before: The bakery opened in 1987, marking a pivotal moment in the town's culinary landscape and reflecting broader trends in small-business growth.
> After: The bakery opened in 1987.

If a source actually says something mattered, state what changed: "It was the town's only bakery until 2003."

### B. "It has shaped discussions about…"

**Watch for:** has sparked debate about, shaped conversations around, prompted broader reflection on, raising questions about, often followed by three abstract nouns.

**Problem:** Placing the subject inside an unnamed debate instead of saying who argued what.

> Before: The app has sparked discussions about privacy, consent, and the future of digital identity.
> After: In 2024 the Irish data regulator opened an inquiry into how the app stored face scans.

### C. Emphasis on coverage instead of content

**Watch for:** featured in, profiled by, has been covered by national and regional outlets, independent coverage, documented in, cited in, maintains an active social media presence, his official biography identifies him as, records list her as.

**Problem:** Telling the reader that sources exist rather than reporting what they say. Newer models also over-describe how a source "identifies" someone ("His parliamentary profile records that he served…").

> Before: Her work has been featured in Wired, Vogue, and other major outlets.
> After: Wired profiled her 2023 study on sleep and screen use.

> Before: His personal website identifies him as a retired civil servant.
> After: He is a retired civil servant.

### D. Superficial "-ing" analysis

**Watch for:** sentences ending in highlighting…, underscoring…, emphasizing…, reflecting…, showcasing…, contributing to…, fostering…, ensuring…, symbolizing…; also "valuable insights", "resonates with", "aligns with".

**Problem:** A participle phrase bolted onto a fact to supply interpretation nobody asked for. Usually unsupported opinion.

> Before: The station has eight platforms, reflecting its continued relevance in the regional transport network.
> After: The station has eight platforms.

### E. Vague connection and association

**Watch for:** associated with, in connection with, connected to, linked to, involved in, became associated with.

**Problem:** Gesturing at a relationship instead of naming it. Was she the director, a member, a donor, a critic?

> Before: He became associated with music education in Ghent.
> After: He taught violin at the Ghent conservatory from 1981 to 1999.

### F. Vague attribution and inflated consensus

**Watch for:** experts argue, observers note, critics have said, scholars describe, industry reports suggest, several sources (when there is one), "such as" before what is actually the complete list.

**Problem:** Weasel attribution, or presenting one person's view as a field's view.

> Before: Critics have praised the film's cinematography.
> After: The Guardian's reviewer singled out the night scenes. (Name whoever the source actually names. With no source, cut the sentence.)

### G. Formulaic "challenges and future" endings

**Watch for:** Despite its [praise], X faces several challenges…; Despite these challenges…; Future Outlook; continues to thrive; positioned for growth; remains to be seen.

**Problem:** A canned closing arc: praise, problems, reassuring finish. Mentioning a real challenge is fine; the formula is the tell.

> Before: Despite its success, the canal faces challenges including drought. Despite these challenges, it continues to play a vital role in global trade.
> After: A 2023 drought forced the canal to cut daily transits from 36 to 22.

### H. Hedging disclaimers and corrective framing

**Watch for:** while details are limited, not widely documented, based on available information, it's important to note, it should be treated as X rather than Y, this does not by itself establish, should not be confused with, maintains a low profile.

**Problem:** Two flavors. Older models announced gaps ("specific details are scarce") and then speculated to fill them. Newer models (mid-2026 on) add lecturing caveats about how a fact should be interpreted. Both pad the text and often are themselves unsupported.

> Before: While specific information about the mountain's fauna is limited, it likely supports a variety of species.
> After: (cut the sentence)

> Before: The legend of the floating stone should be treated as religious tradition rather than archaeological explanation.
> After: According to local tradition, the stone floats.

Keep a caveat only when the reader would otherwise be misled and you can say it in a few words.

### I. AI vocabulary clusters

**Watch for (by era):**
- 2023–mid-2024: additionally (sentence-initial), boasts, bolstered, crucial, delve, intricate, interplay, meticulous, pivotal, tapestry, testament, underscore, vibrant, landscape (abstract)
- mid-2024–mid-2025: align with, enhance, fostering, highlighting, showcasing, enduring
- mid-2026 on: leverage, foster, prioritize, multifaceted, dependable, practical, steady, quietly, clearer, matters, echoed

**Problem:** Any one of these is fine. A cluster of them in a short passage is one of the strongest tells. Don't swap in a fancier synonym; use the plain word or restructure. Watch literal senses: "underscore" can be a character, "landscape" can be land.

### J. Avoiding plain "is" and "has"

**Watch for:** serves as, stands as, functions as, represents, boasts, features, offers, holds the distinction of being, refers to (in an opening definition), ventured into X as, began her career as.

> Before: The gallery serves as the museum's contemporary wing and features four rooms.
> After: The gallery is the museum's contemporary wing. It has four rooms.

### K. Negative parallelism

**Watch for:** not just X, but Y; not only… but also…; it's not X, it's Y; no X, no Y, just Z; Y rather than X; rather than simply…

**Problem:** Framing every point as a correction of a misconception the reader never had.

> Before: The tool isn't just a debugger; it's a bridge between agents and analysis software.
> After: The tool lets coding agents call existing disassemblers.

### L. Rule of three

**Problem:** Reflexive triplets ("fast, reliable, and scalable"; "authenticity, consent, and dignity") used to sound thorough. If there are two real items, list two. If there are four, list four. Triplets in casual contexts (a commit message, a one-line reply) stand out most.

### M. Rhythm and punctuation

- Don't overuse em dashes for dramatic asides. But don't ban them either: the newest models avoid dashes entirely and lean on short, comma-and-period sentences of near-identical length (roughly 8–20 words each). That uniformity is now its own tell.
- Vary sentence length on purpose. Let some sentences run long when the thought is long; let some be four words.
- Use whatever punctuation a careful writer would: a colon, parentheses, a semicolon, a dash.
- Don't repeat a synonym chain to avoid using the same noun twice ("the artists… these creatives… such visionaries"). Repeating a word is fine.

### N. Formatting by reflex

- Bold scattered through prose for emphasis.
- Bulleted lists with a bold inline header on each item ("**Speed:** It is fast.") where a sentence would do.
- Title Case Headings, emoji on headings or bullets, headings on a four-paragraph answer.
- "X and Y" section titles, especially "Awards and Recognition", "Challenges and Future Directions".
- Curly quotes in contexts that use straight ones (code, wikitext, plain-text fields).
- A "Conclusion" or "In summary" paragraph restating what was just said.

Use structure when the content has structure (steps, comparisons, reference material), not to look organized.

### O. Chat leftovers

**Watch for:** Certainly!, Great question, I hope this helps, Let me know if…, Would you like me to…, Here is a…, as an AI, as of my last update, [Your Name], [insert source], placeholder dates like 2025-XX-XX, notes to the user ("make sure to verify before submitting").

**Problem:** Text meant for the chat ends up in the deliverable. In revision mode, strip it. In writing mode, keep any note to the user outside the document itself.

### P. Promotional tone (mostly older models)

**Watch for:** nestled, in the heart of, rich heritage, breathtaking, renowned, groundbreaking, commitment to excellence, diverse array, offers visitors a glimpse.

Write like a reference work, not a brochure, unless the user actually wants marketing copy.

## What human writing tends to include

The same source notes features that show up more in human text. Don't strip these out in the name of polish:
- Plain "is", "has", "there is".
- Plain verbs: wrote, used, moved, tried, died (not authored, utilized, relocated, attempted, passed away).
- Definite claims when supported: "the first", "the only", "one of the largest".
- Ordinary qualifiers: very, perhaps, tends to, probably.
- Some wordiness: "in order to", "the fact that". A little slack reads as a person.
- Specific, odd, unflattering, or dated details. These are what averaging erases, so they're the most valuable thing to keep.

## Voice

If the user has supplied samples of their own writing, or a writing-style profile exists, match it: their sentence length, contractions, how formal they are, what they never say. Otherwise let the genre decide. An email to a friend can be loose and opinionated. A technical doc should be plain and exact. An encyclopedia-style article should be neutral and concrete. Humanizing never means adding fake casualness, slang, typos, or invented anecdotes.

## When to leave things alone

- Quoted material, titles, proper names, and technical terms (a "pivotal" joint in mechanics, "landscape" orientation).
- Text that is discussing one of these phrases.
- Patterns the user explicitly asked for (they want triplets in a slogan, a "Conclusion" header for a school template).
- A single instance. One "additionally" or one em dash is not a problem. Several tells together are what make text read as generated.

These signs point at deeper problems: padding, unsupported claims, invented sources. Fixing surface wording while keeping a fabricated citation or a claim nobody made is worse than useless, because it hides the real defect. If you find a claim you can't support, cut it or flag it to the user.

## Output

- **Writing mode:** just deliver the finished text. Don't mention the skill.
- **Revision mode, pasted text:** give the rewritten text first. Then, briefly, list the main changes (3–6 bullets) and anything you cut because it had no support, so the user can restore it if it was real.
- **Revision mode, file:** write the revised file, then give the same short change summary.

## Source

Patterns drawn from Wikipedia's "Signs of AI writing" field guide (WikiProject AI Cleanup), October–November 2026 revision. Structure inspired by blader/humanizer (MIT).