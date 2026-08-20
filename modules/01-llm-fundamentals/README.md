# Lab 1: Exploring Modern LLMs

## Objective

Move from reading about tokens, context windows, and temperature to seeing them directly. By the end of this lab, these should feel like concrete, observable properties of a system you've poked at — not abstract vocabulary.

## Instructions

1. **Tokenization.** Open the [OpenAI Tokenizer](https://platform.openai.com/tokenizer) or [tiktokenizer](https://tiktokenizer.vercel.app/). Paste in a paragraph of your own writing (e.g. from a doc you've written). Note the token count vs. word count. Try a paragraph of code and compare the ratio.
2. **Temperature.** Using a playground or API of your choice, send the same short creative prompt (e.g. "write a one-sentence product tagline for a coffee mug") 3 times at a low temperature and 3 times at a high temperature. Compare the variation.
3. **Determinism.** Send the identical prompt at temperature 0 twice. Note whether the outputs are identical or not.
4. **Context window.** Find the stated context window size for the model you're using (check its official docs). Roughly estimate how many pages of text that represents, using ~750 words per 1,000 tokens as a rule of thumb.

## Deliverables

- A short notes doc (`notes.md` in this folder) capturing:
  - Your token-count observations from step 1
  - The outputs you got from step 2, and your read on how "different" low vs. high temperature actually felt
  - What happened in step 3, and whether it matched what the module's reading said to expect
  - Your context window estimate from step 4

## Reflection Questions

- Did anything about tokenization surprise you (e.g. how code tokenizes differently from prose)?
- Where would low temperature clearly be the right choice for a documentation-adjacent task? Where would high temperature be?
- Does "temperature 0 = deterministic" hold up in your own test, or did you see the same caveat the reading described?
