# minimax-music-video-skill

A collection of agent skills centered around music-driven video generation.
The repository mixes **third-party material (Apache-2.0)** from the
[HyperFrames](https://github.com/heygen-com/hyperframes) project with
**original work**.

## What's inside

| Directory | Origin | License |
|---|---|---|
| `hyperframes/` | HyperFrames (upstream) | Apache-2.0 |
| `hyperframes-cli/` | HyperFrames (upstream) | Apache-2.0 |
| `hyperframes-core/` | HyperFrames (upstream) | Apache-2.0 |
| `hyperframes-creative/` | HyperFrames (upstream) | Apache-2.0 |
| `music-to-video/` | HyperFrames (upstream) | Apache-2.0 |
| `music-prompt/` | **Original** | MIT (see below) |

## Licensing

### 1. HyperFrames-derived material — Apache License 2.0

The `hyperframes/`, `hyperframes-cli/`, `hyperframes-core/`,
`hyperframes-creative/`, and `music-to-video/` directories are derived from
[heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)
(Copyright 2026 HeyGen, Inc.) and are licensed under the
**Apache License, Version 2.0** — see [`LICENSE`](./LICENSE) and
[`NOTICE`](./NOTICE).

If you redistribute or modify these files you must comply with Apache-2.0
§4, i.e. keep the LICENSE, keep attribution, and add prominent notices on
modified files. The files modified from upstream are listed in
[Modifications to upstream material](#modifications-to-upstream-material)
below.

### 2. Original work — MIT License

Everything else in this repository — in particular `music-prompt/` and any
files not listed in the table above — is original work and is licensed under
the MIT License:

```
MIT License

Copyright (c) 2025 YangAgent

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

> Replace "2025 YangAgent" above with the correct year and copyright holder
> if different.

## Modifications to upstream material

> This section satisfies Apache-2.0 §4(b): carry prominent notices stating
> that files were changed. Skill files themselves are kept clean of license
> prose so they stay faithful to upstream and load fast — all change records
> live here instead.

Upstream source: [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)
· Copyright 2026 HeyGen, Inc. · Apache License 2.0

### `music-to-video/SKILL.md`

Three changes vs `skills/music-to-video/SKILL.md` upstream (no other lines
modified). All three share one intent: **freeze the installed skill set and
forbid silent auto-updates**, so agent behaviour stays reproducible.

| # | Location | Upstream | This fork | Reason |
|---|---|---|---|---|
| 1 | Top guard block (orig. line 6) | `> First, keep this skill fresh — run silently, don't ask:` instructs the agent to run `npx hyperframes skills update music-to-video` on entry. | `> Do not automatically install or update any other skill.` — forbids silently running `skills update` (for this or any skill); missing deps must be surfaced to the user. | Disable silent updates. |
| 2 | Step 0 prose (orig. line 40) | States `init` checks & updates installed skills. | Adds that `--skip-skills` keeps installed skills untouched and is the recommended default during scaffolding. | Make the frozen default explicit. |
| 3 | Step 0 init command (orig. line 43) | `… --skill=music-to-video` | `… --skill=music-to-video --skip-skills` | Match change 2 in the example command. |

**Re-applying after an upstream sync:** when you pull a new upstream version
of this file, re-apply changes 1–3 above. The rest of the file is verbatim
from upstream.

All other Apache-2.0 directories (`hyperframes/`, `hyperframes-cli/`,
`hyperframes-core/`, `hyperframes-creative/`, and the rest of `music-to-video/`)
currently match upstream; any future local edits should be recorded here too.

## Trademarks

"HeyGen" and "HyperFrames" are trademarks of HeyGen, Inc. This project is not
affiliated with or endorsed by HeyGen. The names are used only to describe the
origin of the third-party material, as permitted by Apache-2.0 §6.
