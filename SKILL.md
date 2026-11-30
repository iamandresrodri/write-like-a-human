---
name: "write-like-a-human"
description: "Check and revise a draft so it reads less like AI writing, using the StoryScope (COLM 2026) human vs AI findings. Use when asked to humanize, de-AI, or review a draft for AI tells."
---

# Write like a human

A checklist for finding and fixing the choices that make a draft read as AI-written. Every rule comes from one study, with its numbers, so you can see how strong each signal is.

## Where the rules come from

Russell, Rajendhran, Pham, Iyyer and Wieting, "StoryScope: Investigating idiosyncrasies in AI fiction" (COLM 2026, arXiv 2604.03136). Paper: https://arxiv.org/abs/2604.03136. Code and data: https://github.com/jenna-russell/storyscope. All numbers below are the authors' findings. The rules, fixes and non-fiction notes are an independent adaptation, not written or endorsed by the authors.

- 10,272 writing prompts. Each one was written by a human author (from published short story anthologies) and by five LLMs: Claude Sonnet 4.6, GPT-5.4, Gemini 3 Flash, DeepSeek V3.2, Kimi K2.5. That gives 61,608 stories averaging about 4,750 words.
- Each story was scored on 304 narrative features (plot, characters, time, setting, revelation, perspective and so on).
- Narrative choices alone, with all word-level style removed, told human from AI with 93.2% macro-F1. Adding style only raised it to 96.0%.
- **The key finding for editing:** when AI stories were rewritten to remove surface tells (cliches, purple prose, redundant exposition), detection only fell from 95.5% to 93.9%. Swapping words does almost nothing. The AI signal lives in *what you choose to say and how you structure it*, not just in vocabulary.
- AI stories cluster tightly together. Human stories are more spread out and rarer: mean rarity percentile 0.71 vs 0.49 for AI. For any given prompt, the human version was the most unusual of the six 57.8% of the time (chance is 16.7%).

**Scope.** The study measured long fiction. The rules transfer most directly to stories, essays, personal posts and anything with a narrative. For business writing (emails, LinkedIn posts, copy), use the adaptation notes in the last section, which are an extrapolation, not something the paper tested.

## How to use this skill

1. Read the whole draft once before checking anything.
2. Go through the rules below in order. They are grouped from strongest signal to weakest. For each rule, answer the check question about the draft with a yes or no and quote the line that triggers it.
3. Report results as a table: Rule, Triggered (yes/no), Evidence (quoted line), Fix.
4. Then rewrite only the triggered parts. Structural rules (themes, endings, time order) usually need a real rewrite of a section, not a word swap.
5. Keep the author's meaning. Never add facts, references, names or events the author did not supply. If a fix needs a real detail (a named book, a place, a date), ask the author for it instead of inventing one.
6. Do not overcorrect. These are averages, not laws. Humans also use embodied emotion 38% of the time. The goal is to move away from the AI default, not to ban a technique.

## Part 1: Stop explaining the meaning (strongest AI signal)

AI spells out what the story means instead of trusting the reader. This was the single most important feature in the study.

**Rule 1. Don't state the lesson.**
- Data: narrator explicitly comments on the theme in 77% of AI stories vs 52% of human ones. Thematic explicitness and moralizing scores 3.94 for AI vs 3.28 for humans (1 to 5 scale, about 20% higher).
- Check: Is there a sentence where the narrator (not a character) tells the reader what it all meant, what was learned, or what the point is? Common spots: the last paragraph, the end of each section.
- Fix: Delete it. End on an action, an image or a line of dialogue that implies the meaning. If the piece falls apart without the sentence, the scene before it needs to carry more weight.

**Rule 2. Turn down the moral weight.**
- Data: moral and philosophical weighting 3.68 AI vs 3.26 human.
- Check: Does every scene circle back to a big question about life, truth, humanity or what matters?
- Fix: Let some scenes just be about the thing happening in them.

**Rule 3. Let some threads wander off theme.**
- Data: thematic unity 4.74 AI vs 4.41 human (near the ceiling for AI).
- Check: Does every detail, side character and tangent serve the central theme?
- Fix: Keep or add one detail that is just true and specific, not symbolic.

**Rule 4. Dialogue is not a philosophy seminar.**
- Data: dialogue used for philosophical debate in 59% of AI stories vs 34% of human ones.
- Check: Do characters trade speeches about meaning, morality or the nature of things?
- Fix: Have people talk the way people do: about logistics, small complaints, jokes, half-finished thoughts. Let the big idea show in what they avoid saying.

## Part 2: Name feelings sometimes, and ease off the senses

AI shows every emotion through the body and fills scenes with sensory detail, especially smell.

**Rule 5. Stop routing every emotion through the body.**
- Data: emotion shown through physical sensation or bodily metaphor in 81% of AI stories vs 38% of human ones. This is the largest gap in the whole study (42 points).
- Check: Count lines like "her chest tightened", "his throat went dry", "a cold weight settled in her stomach", "his jaw clenched". More than one or two per scene is the AI pattern.
- Fix: Replace most of them with Rule 6 or with what the character does or says.

**Rule 6. Use plain emotion words.**
- Data: explicit emotion labels ("she was afraid", "he felt stupid") in 29% of human stories vs 8% of AI ones.
- Check: Does the draft ever just say what someone felt?
- Fix: Name the feeling directly in at least a few places. Counterintuitive but well supported: plain naming reads as more human than vivid embodiment.

**Rule 7. Don't make the weather match the mood.**
- Data: setting mirrors the characters' inner state 4.07 AI vs 3.58 human.
- Check: Does rain arrive with grief, does light dim with fear, does the sun break through at the resolution?
- Fix: Let the setting be indifferent, or contrast with the mood.

**Rule 8. Cut the smells.**
- Data: smell-based imagery in 82% of AI stories vs 57% of human ones.
- Check: Count scents (coffee, rain, ozone, old paper, antiseptic, pine).
- Fix: Keep the one that matters. Cut the rest.

**Rule 9. Thin out sensory description overall.**
- Data: sensory density 3.93 AI vs 3.66 human.
- Check: Does every paragraph stack sight, sound, texture and smell?
- Fix: Trim to the one or two details a person would actually notice.

**Rule 10. Less nature and ecology.**
- Data: environmental emphasis 3.21 AI vs 2.83 human.
- Check: Are there recurring descriptions of trees, wind, seasons, rivers or light that don't do any work?
- Fix: Cut or shorten them.

**Rule 11. Don't narrate every thought.**
- Data: depth of interior access 3.93 AI vs 3.67 human.
- Check: Does the narration explain what characters are thinking at every beat?
- Fix: Leave some reactions unexplained. Let actions stand without commentary.

## Part 3: Make the structure messier

AI writes single-track, tidy, cause-and-effect plots. Humans leave loose ends.

**Rule 12. Break the perfect causal chain.**
- Data: continuity of the main causal chain 4.20 AI vs 3.92 human.
- Check: Does each event lead neatly to the next from start to finish with nothing random or unexplained?
- Fix: Allow a coincidence, a dead end, or an event that matters without being caused by the previous one.

**Rule 13. Add a subplot that echoes the main one.**
- Data: no subplots in 79% of AI stories vs 57% of human ones. Subplots that run thematically parallel to the main plot: 42% human vs 21% AI.
- Check: Is there only one storyline?
- Fix: Add a second thread that mirrors or rhymes with the main one without being explained.

**Rule 14. The protagonist doesn't have to fix everything.**
- Data: resolution driven by the protagonist's own choice in 69% of AI stories vs 46% of human ones.
- Check: Does the hero's decision single-handedly resolve the problem?
- Fix: Let outside events, other people or luck play a real part in how it ends.

**Rule 15. Don't end on acceptance.**
- Data: resolution through internal understanding or acceptance in 47% of AI stories vs 27% of human ones. Humans are more comfortable with ambiguous endings.
- Check: Does it end with the character coming to peace, understanding or accepting something?
- Fix: End before the epiphany, or end with something unresolved.

**Rule 16. Don't open with a physical description of the character.**
- Data: main character introduced through external description in 52% of AI stories vs 30% of human ones. One of the strongest human fingerprints is introducing the character through dialogue.
- Check: Does the first mention of the character describe their looks, clothes or posture?
- Fix: Introduce them through something they say, or something they do.

**Rule 17. Don't over-establish the setting at the start.**
- Data: opening spatial grounding 2.33 AI vs 2.12 human. Spatial granularity 2.53 AI vs 2.27 human.
- Check: Does the opening carefully place the reader in a precisely described room or landscape before anything happens?
- Fix: Start mid-situation. Let the setting come in through the action.

**Rule 18. Don't spend too long making us care before the trouble.**
- Data: pre-threat character investment 2.99 AI vs 2.76 human.
- Check: Are there long scenes of normal life before the main problem appears?
- Fix: Bring the problem in sooner.

## Part 4: Play with time

Humans jump around in time. AI tells things in order.

**Rule 19. Break chronological order.**
- Data: chronological discontinuity 2.40 human vs 2.12 AI. Flashback and flash-forward intensity 2.58 human vs 2.31 AI.
- Check: Is everything told in the order it happened?
- Fix: Open near the end, or cut back to an earlier moment. The paper's example: a human mystery opens at the funeral and spirals back through decades; AI goes from first clue to grand reveal.

**Rule 20. Use time jumps to hold back key information.**
- Data: nonlinear framing to delay disclosure 1.96 human vs 1.68 AI. Human stories also tend to back-load their revelations.
- Check: Is the important information revealed in the order the reader would naturally need it?
- Fix: Withhold a key fact and reveal it later through a jump in time.

**Rule 21. Make the reveal change what came before.**
- Data: depth of recontextualization after a surprise 3.28 human vs 2.95 AI.
- Check: If there is a twist, does it only add new information, or does it force the reader to reread earlier scenes differently?
- Fix: Plant details early that mean something different once the reveal lands.

## Part 5: Engage the real world and the reader

AI writes as if no one is watching and nothing outside the story exists.

**Rule 22. Name real things.**
- Data: explicit, named references to specific texts and authors in 47% of human stories vs 24% of AI ones. AI sticks to vague allusions (72% vs 50%) and avoids naming real brands, places or works.
- Check: Are references vague ("an old poem", "a famous painting", "a café downtown")?
- Fix: Name the actual book, song, street, brand or person. Ask the author for the real name rather than inventing one.

**Rule 23. Mix named and implied references.**
- Data: a balanced mix of explicit and implicit references in 37% of human stories vs 16% of AI ones.
- Check: Are all references either vague echoes or all spelled out?
- Fix: Use both.

**Rule 24. Talk to the reader.**
- Data: direct reader address in 28% of human stories vs 7% of AI ones. Fourth-wall breaking in 67% vs 39%.
- Check: Does the text ever acknowledge someone is reading it?
- Fix: Where the form allows, add an aside to the reader ("you'd have done the same", "I know how this sounds").

## Part 6: Widen the range

Human stories draw from a broader repertoire. AI defaults to a narrow set.

**Rule 25. Let the protagonist be morally mixed.**
- Data: protagonist's choices framed as ambivalent or mixed in 59% of human stories vs 38% of AI ones.
- Check: Is the main character clearly in the right?
- Fix: Give them a choice the reader can't fully endorse, and don't resolve the judgment.

**Rule 26. More dialogue, less narration.**
- Data: dialogue-to-narration proportion 2.95 human vs 2.70 AI.
- Check: Is the piece mostly narration with occasional speech?
- Fix: Move some summary into scene and spoken lines.

**Rule 27. Use more places.**
- Data: location variety 1.34 human vs 1.08 AI.
- Check: Does everything happen in one or two locations?
- Fix: Move scenes around when it fits the story.

**Rule 28. Pick the less expected option.**
- Data: the rarity results above (human version most unusual 57.8% of the time).
- Check: For each major choice (opening, structure, ending, point of view), is this the first option most writers would reach for?
- Fix: For at least one major choice, take the second or third idea instead.

## Part 7: Model-specific tells

If you know which model produced the draft, also check its own habits. Numbers are share of that model's stories vs the range for the other sources.

- **Claude:** flattest event escalation of any source, the most uniform narrative voice, quiet endings, likes epilogues and flash-forward endings, avoids dream sequences, honors genre conventions rather than subverting them (62% vs 39 to 56%). Fix: let stakes climb sharply, vary the voice, cut the epilogue, break a convention.
- **GPT:** uses gossip and rumor to drive plot (64% vs 44 to 55%), frames stories as looking back from years or decades later, leaves reconciliations ambiguous. Fix: replace rumor with direct events, tell it closer to the action.
- **Gemini:** introduces characters through external description, tidiest endings with long wind-downs, bleak and oppressive settings (88% tagged bleak). Fix: shorter ending, less gloom, intro through dialogue.
- **DeepSeek:** front-loads crucial context that others reveal later. Fix: hold information back.
- **Kimi:** few distinctive habits; sits at the generic center of AI writing. Fix: apply Parts 1 to 6 harder.

## Part 8: Surface tells (weak signal, do last)

The paper cites other research showing AI overuses em dashes and words like "delve" and "tapestry". It also stresses these are fleeting: GPT-5.4 already cut em dash use, and fine-tuning to mimic human style dropped AI detection on creative writing from 97% to 3%. Clean these up, but never treat a word-level pass as enough. Rewriting surface artifacts moved narrative detection by only 1.6 points.

- Remove em dashes (use a comma, colon, period or parentheses).
- Remove "delve", "tapestry" and similar stock AI vocabulary.
- Remove cliches and purple prose.

## Adapting to non-fiction (emails, LinkedIn posts, copy, essays)

The paper only tested fiction. These are reasonable translations of its findings, not tested results.

- Rule 1 becomes: don't end with "The lesson here is..." or "At the end of the day, it's about...". Stop at the last concrete point.
- Rule 4 becomes: cut lines that philosophize about the industry or about life. Say the specific thing.
- Rules 5 to 6 become: say "I was nervous" instead of "my heart was pounding".
- Rule 12 to 15 become: don't force every story into setback, insight, lesson. Real experiences include luck, other people and things that never got resolved.
- Rule 19 becomes: open with the most interesting moment, not the chronological start.
- Rule 22 becomes: name the real company, tool, number, city or person instead of "a major brand" or "a recent study".
- Rule 24 becomes: talk to the reader directly where it fits.
- Rule 25 becomes: admit what you got wrong or are unsure about. Don't cast yourself as clearly right.
- Rule 28 becomes: before sending, ask if this is the post anyone would write on this topic. If yes, change the angle.