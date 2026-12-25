# Daily storyboards

This repository supplies reviewed JSON data only. The local renderer and its approval records stay on the production machine. No repository contents are executed.

## Files

- `story.schema.json` is the v1 JSON Schema, Draft 2020-12.
- `examples/story.json` is fictional test data. It is never scheduled.
- `stories/YYYY-MM-DD.json` is the only daily input, by India calendar date. Use one file per date.

Use UTF-8, at most 65,536 bytes, unique JSON object keys and no extra properties. Do not add a $schema field to the story. A version of 1, title, showTitle and scenes are required. Scenes contain seconds, background, camera, actors, speaker, lines, subtitles and effect. The schema enumerates all permitted actions, camera settings, positions and characters. Optional free-text directions and character descriptions are review notes. They do not control the animation.

The complete acceptance rules include the following checks in the trusted local validator. JSON Schema alone cannot enforce them all.

- 1–30 scenes, each 1–15 seconds in 0.25-second steps, at most 60 seconds in total.
- Actor names must be unique per scene. The camera focuses on center or a present actor. Speakers are present actors, narrator or silent. Silent scenes require zero lines. Other scenes require one or two. The renderer measures string lengths in JavaScript UTF-16 code units.
- No arbitrary markup, links, file paths, account details or personal data. Keep dialogue original and rights-cleared. Review every string, including optional notes. An allowed filename and a passing schema cannot establish privacy or usage rights.
- A successful validation does not grant rendering approval. The operator reviews the exact bytes locally and approves their SHA-256. A changed file needs a fresh review.

Submit only a single dated story per content change. Review the diff and changed-file list before merging. Keep credentials, approval markers, executable code, configuration, workflows, logs, databases, generated media and machine paths outside this repository. The included ignore file is a convenience, not an access control. No publishing is configured.
