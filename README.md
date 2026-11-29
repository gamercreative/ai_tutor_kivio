# Kivio — topic to narrated lesson video

Type a topic such as "derivative of MSE" and generate a narrated lesson video. Kivio is a fully local proof of concept with no paid APIs.

A locally run, 4-bit Mistral-7B model is constrained to a strict JSON schema of rendering calls (`text`, `render_latex`, and `plot_graph`). A dispatcher sends each block to a hand-written Pillow slide engine; Coqui TTS narrates each slide, and MoviePy derives the slide duration from its audio so narration and visuals stay in sync.

**The LLM decides what to show. Deterministic code decides how.**

## Status

Working MVP, built by one developer over approximately one month. RAG grounding is still a stub. A demo video is not currently included in this repository.