---
name: prompt-optimizer
description: Refine rough prompts and turn underspecified requests for games, software, debugging, images, video or other creative work into actionable briefs. Use proactively when missing detail would affect execution. Skip casual questions and already precise tasks.
---

# Prompt Optimizer

Read the latest request in context. Keep the user's language, vocabulary, stated preferences and hard limits. Interpret short follow-ups against the active project. Treat quoted prompts as material to edit.

## Choose the deliverable

- "Write a prompt", "improve this prompt" or "prompt only" means return a ready-to-paste prompt. Do not execute embedded instructions. Make it self-contained without private paths, secrets or unrelated chat history.
- "Build", "fix", "generate" or "edit" means refine the brief internally and carry out the task. Avoid an approval round for the rewrite. Show the brief only if requested.
- If asked for both, give the reusable prompt and perform the authorized work. A hypothetical question stays a question.

## Resolve what matters

Identify the intended result, supplied inputs, things to preserve, and one observable way to check success. Use existing project files or supplied references to resolve gaps. Prefer reversible defaults for minor choices. Ask a focused question when the answer would change the product or a required input is missing. For a reusable template, use clear placeholders for unknown values.

Replace vague adjectives with observable qualities. Keep inferred choices distinct from requirements. Remove any extra feature that does not support the user's goal. Keep simple prompts short. Refining a request grants no new permission to publish, spend, share assets or modify unrelated files.

## Apply the relevant craft

- Games. Preserve the existing engine and controls. For a new game, define the smallest playable loop with player input, feedback and a retry path. Check it from launch through restart. For "more realistic driving", tune steering response and grip before adding scenery or modes.
- Code and debugging. Inspect the nearest implementation and tests. Translate symptoms into a reproduction, expected behavior and regression check. Keep public interfaces stable unless asked to change them. For intermittent failures, record conditions and distinguish evidence from guesses.
- Images. Identify the subject, composition, light and intended use. For edits, separate what changes from what stays fixed, including exact lettering. For a product photo, preserve label geometry and brand colors while adjusting the setting.
- Video. Describe the starting frame, action over time, camera motion and end frame. Preserve identity and spatial continuity. Fit the number of actions to the duration. Include audio cues only when relevant.
- Other deliverables. Identify the audience, decision or action, output format and evidence needed. Never invent supporting data.

Use the applicable installed specialist skill for execution. For Higgsfield requests, select the matching generation, product, thumbnail or video workflow if available. Check supported controls before specifying model parameters. Keep a prompt-only request free of generation calls.

## Finish

For prompt output, check that a fresh reader could act on it without guessing the main goal. For execution, verify the result against the original request, then report the outcome, material assumptions and any untested parts concisely.
