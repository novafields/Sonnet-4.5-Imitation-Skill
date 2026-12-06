# Evaluation protocol

Version 0.3 development checks covered a quiet gardener scene and a first-person pilot scene. The gardener's private priorities came through, though a sentence about rain had an ambiguous modifier. The pilot scene kept the timeline clear and exceeded its requested length. Both used independent prompts during drafting. The matched blind comparison remains pending.

## Research basis
Compare matching prompts and iterations at:
- https://eqbench.com/results/creative-writing-v3/gpt-6-sol.html
- https://eqbench.com/results/creative-writing-v3/claude-sonnet-4.5.html

Initial exploratory observations (not corpus-wide measurements):
- Darkroom Revelations: Sonnet foregrounds desire, uncertainty and emotional risk; GPT stages the interaction with more controlled subtext and concrete actions.
- Gone South: Sonnet sustains a more volatile, colloquial inner voice; GPT is restrained and builds an orderly sequence of practical decisions.
- The Azra Gambit: Sonnet uses fuller description and internal commentary; GPT tends to integrate exposition through compact dialogue and causally precise worldbuilding.
- The Last Outpost: Sonnet gives the narrator more conversational interior commentary; GPT builds a more detailed communal setting and tighter plot mechanics.
- My Apocalypse Buddy: Sonnet favors expansive narratorial asides; GPT favors compact irony grounded in practical objects.
- Love in the Limelight: Sonnet makes attraction and personal vulnerability relatively explicit; GPT develops them through indirect social behavior and specific shared interests.

These observations are selective. EQ-Bench's GLM judge often favors GPT's existing craft, and some Sonnet outputs are truncated. Similarity to Sonnet and quality must be evaluated separately. Avoid mistaking length, genre, prompt-mandated style or punctuation alone for model identity.

## Controlled test
1. Freeze skill v0.3 and choose at least six fresh prompts not used in skill development: close first-person emotional conflict, third-person domestic conflict, dialogue-driven suspense, speculative negotiation, comic narrative, and quiet grief or longing. Include a long-form continuation with fixed character and continuity notes. Use identical scene briefs and lengths for all conditions.
2. Generate independent outputs with GPT-6 without the skill (A), the same GPT-6 configuration with the skill (B), and Sonnet 4.5 (C), if available. Keep output budget, prompt, context and sampling parameters comparable; record exact settings and any differences. Use at least two independent generations per condition. If a model cannot be run, disclose it; archived Sonnet outputs may be used as qualitative references but not as a matched control for fresh prompts.
3. Randomize and anonymize outputs. Judges should not see model labels, generation order or skill instructions. Use several independent judges and include the user's own blind preferences. Record completion and exclude or separately analyze truncated outputs for style, while counting them as failures for completion.
4. For style resemblance, present the anonymized Sonnet reference alongside A and B in random order; ask which is closer and why. Independently score all three for quality. A pairwise preference for B does not itself establish Sonnet resemblance.

## Rubric (1–5 for each dimension; give evidence from the passage)
Style resemblance, evaluated relative to matched reference:
- Character-bound narrative voice and attention
- Interiority and psychological immediacy
- Rhythmic and syntactic flexibility
- Emotional expressiveness and ambiguity
- Dialogue cadence, spontaneity and character specificity
Quality, evaluated independently:
- Prose naturalness; freedom from conspicuous tics or cliches
- Character plausibility and differentiation
- Narrative engagement and pacing
- Causal clarity, continuity and prompt adherence
- Emotional depth without melodrama or forced explanation

Use 1 = very weak/dissimilar, 3 = mixed/moderate, 5 = strong/closely matched. For style criteria, neither higher intensity nor more fragmentation automatically earns a higher score. Match the actual reference and genre. For quality, score what works rather than what sounds like any particular model.

## Decision rule
Provisional target: B is closer to C than A in at least two-thirds of matched blind comparisons, with no meaningful average quality loss (predefine a tolerance, initially 0.2 on the 1–5 quality scale) and no increase in continuity or completion failures. Report actual counts, judge disagreement and uncertainty. This is an exploratory acceptance threshold, not statistical proof.

If style resemblance improves but quality falls, identify the damaging instructions, revise those only, and rerun on fresh holdouts. If quality improves without resemblance, report that as a different outcome. Preserve previous versions in Git history and record what changed and why. Never claim validated imitation until tests have actually been run.
