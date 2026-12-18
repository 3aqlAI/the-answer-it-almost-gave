# The answer it almost gave you

**Ask an AI "Is it safe to swim right after eating?" It says yes. Its first word was a coin flip: 50% "Yes", 11% "No". In the next universe over it says "No, it is not safe to swim right after eating."**

A real language model runs entirely in your browser (WebGPU, no server, no API key) and grows every answer it could have given you as a 3D galaxy. The orange path is the answer you'd normally get. Everything else is a sentence that almost existed.

![preview](preview.jpg)

## How it works

1. Loads [SmolLM2-360M-Instruct](https://huggingface.co/HuggingFaceTB/SmolLM2-360M-Instruct) on your device with [transformers.js](https://github.com/huggingface/transformers.js) and WebGPU (about 270 MB, cached after the first visit).
2. For your question, it takes the model's top 3 next words at each of the first 4 steps: 3 → 9 → 27 → 81 branches, each with the model's own probability.
3. Every branch then finishes its sentence with the model's top choice.
4. The galaxy (three.js) places each branch in 3D; brightness is how likely that path was. It shows the first-word split, the answer you got, the one it almost gave, and the opposite answer if one exists.

## Honest notes

- Probabilities are exact for the 4 branching words; the rest of each sentence follows the model's top choice, so the leaf percentages are the probability of the branching path, not the full sentence.
- This is a small 360M model, so it flips more than frontier models. The point isn't that this model is bad; it's that every model's single confident answer is one sample from a distribution you never see.
- Needs a browser with WebGPU (recent Chrome or Edge on desktop works best).

## Run it

Static site: open `index.html` from any web server, or use the live page.

Built by [@3aqlAI](https://x.com/3aqlAI). MIT license.
