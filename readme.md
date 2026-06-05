# Classifier Output

This README documents the expected output for the classifier node in the `code/` pipeline.

## Purpose

The classifier must return only a single JSON object with the following fields:

- `labels`: an array of labels selected from the supplied taxonomy.
- `confidence_notes`: a one-sentence note for every label in the taxonomy that explains why it was accepted or rejected.
- `rationale`: one or two sentences summarizing the final label decision.

## Rules

- Output must be valid JSON and nothing else.
- No markdown fences, no explanatory prose outside of the JSON object.
- `labels` may only include strings from the provided taxonomy.
- If no taxonomy label fits, return `labels: []` and explain why in `rationale`.

## Reference output file

The file `output.json` contains an example classifier response for a support ticket that mentions both a delayed shipment and a chat widget timeout.
