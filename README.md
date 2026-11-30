# write-like-a-human

A Claude skill that checks a draft for the choices that make writing read as AI-generated, and helps you fix them.

It's built on one research paper (credited below). Every rule comes with the paper's numbers, so you can see how strong each signal is.

## What it checks

Most "humanizer" advice is about words: cut the em dashes, drop "delve". The research behind this skill found that isn't where the signal is. When AI stories had their clichés and purple prose rewritten, a detector built on story structure still caught them almost as often as before (95.5% before, 93.9% after).

So the skill checks the bigger choices first:

| Group | Example rule | Human vs AI |
|---|---|---|
| Explaining the meaning | Don't state the lesson | Narrator states the theme: 52% vs 77% |
| Emotion and the senses | Name feelings sometimes | Plain emotion labels: 29% vs 8% |
| Structure | Don't end on acceptance | Ending through acceptance: 27% vs 47% |
| Time | Break chronological order | Humans jump around in time more |
| The real world | Name real things | Named references: 47% vs 24% |
| Range | Let the main character be morally mixed | 59% vs 38% |

There are 28 rules in total, plus habits specific to Claude, GPT, Gemini, DeepSeek and Kimi, plus a short pass for surface tells at the end.

## Try it

Once it's installed, paste a draft and ask Claude something like:

> Humanize this draft.

> Check this LinkedIn post for AI tells.

You get a table of the rules your draft trips, with the line that trips each one and a suggested fix, then a revision.

## A note on scope

The paper studied fiction: about 61,000 short stories of around 5,000 words. The rules fit stories, essays and personal posts best. The skill includes a section that adapts the findings to emails, LinkedIn posts and copy. That section is my extrapolation, not something the paper tested.

## Use it honestly

This is for making your own writing better and more specific. It's not a tool for passing off AI-generated work as human-written where that matters, like school, publishing, or anywhere you're asked to disclose AI use.

## Install

**No code (Claude.ai or the Claude app)**
1. Click the green **Code** button at the top of this page, then **Download ZIP**.
2. Upload the ZIP in the Skills section of your Claude settings.
3. Start a new chat and paste a draft.

**Claude Code**
```bash
git clone https://github.com/iamandresrodri/write-like-a-human ~/.claude/skills/write-like-a-human
```

## Credits

All findings and numbers come from:

> Jenna Russell, Rishanth Rajendhran, Chau Minh Pham, Mohit Iyyer and John Wieting. **StoryScope: Investigating idiosyncrasies in AI fiction.** Conference on Language Modeling (COLM), 2026. [arXiv:2604.03136](https://arxiv.org/abs/2604.03136)

University of Maryland, College Park and Google DeepMind. Their code and data are at [jenna-russell/storyscope](https://github.com/jenna-russell/storyscope). Please read and cite the paper rather than this repo if you use the findings.

- This skill is an independent adaptation. The authors didn't write, review or endorse it, and any mistakes in how the findings are turned into rules are mine.
- The repo doesn't include the paper or any of its text. Findings are summarized in my own words, with the paper's figures.
- The surface tells section (em dashes, "delve") mentions work the paper itself cites. See the paper's references for those sources.
- I drafted the skill with help from Claude.

If you cite the paper:

```bibtex
@inproceedings{russell2026storyscope,
  title     = {StoryScope: Investigating idiosyncrasies in AI fiction},
  author    = {Russell, Jenna and Rajendhran, Rishanth and Pham, Chau Minh and Iyyer, Mohit and Wieting, John},
  booktitle = {Conference on Language Modeling (COLM)},
  year      = {2026},
  eprint    = {2604.03136},
  archivePrefix = {arXiv}
}
```

## License

The skill text (SKILL.md and this README) is MIT. That covers my adaptation only. The research, the paper and its data belong to their authors and keep their own terms.

Made by [Andres Rodriguez](https://github.com/iamandresrodri), product marketer in Montreal.
