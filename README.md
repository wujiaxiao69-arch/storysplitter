# SHOTFLOW Free Tools

A set of browser utilities for people making short-form video and AI drama. Every tool runs locally in the browser: no account, no upload, no tracking.

**Live site:** https://jingjinshop.com

## Why these exist

Short-form production has a lot of small, repetitive jobs: splitting a script into shots, checking whether a character looks the same in episode 12, calculating dialogue timing, building a shot list, making a subtitle file. Each tool here does one of those jobs and gets out of the way.

The full method lives in **SHOTFLOW Studio Kit**, a paid workflow that connects these steps into one pipeline. The free tools are usable on their own.

## Tools

### Write and break down
| Tool | What it does |
|---|---|
| [StorySplitter](https://jingjinshop.com/) | Paste a script, get a timed shot list with dialogue and action detection |
| [Dialogue Timing Calculator](tools/dialogue-timing.html) | Read time per line and per scene, with three pace settings |
| [Scene Description Writer](tools/scene-description.html) | Build a renderable scene line from setting, action, sound, and camera |
| [Script Format Converter](tools/format-converter.html) | Convert notes into a numbered shot script, or back to plain lines |
| [Episode Recap Generator](tools/recap-generator.html) | A 30-second "previously" for new viewers |
| [Subtitle SRT Generator](tools/subtitle-srt.html) | Turn lines into a valid .srt file with timing |

### Check and improve
| Tool | What it does |
|---|---|
| [Dialogue Tone Checker](tools/tone-checker.html) | Flag formal wording, filler, and overlong lines |
| [Reading Level Checker](tools/reading-level.html) | Spot hard words and lines that run past a breath |
| [Character Consistency Checker](tools/character-check.html) | Track face, outfit, and props across episodes |
| [Shot Continuity Tracker](tools/continuity-tracker.html) | Log eye line, door state, props, and lighting between shots |
| [Visual Style Card](tools/style-card.html) | Lock palette, lighting, lens, and texture for a series |
| [Platform Spec Checker](tools/platform-spec.html) | Check ratio, resolution, and length per platform |

### Plan and generate
| Tool | What it does |
|---|---|
| [Video Prompt Builder](tools/prompt-builder.html) | Assemble a prompt from references, action, sound, and camera |
| [Episode Structure Planner](tools/episode-planner.html) | Hook, setup, turn, payoff, end frame in five beats |
| [Emotional Beats Mapper](tools/emotion-map.html) | One emotion per beat, with a low point and high point |
| [Series Bible Builder](tools/series-bible.html) | Premise, cast, world rules, and unchangeable details |
| [Shot List Exporter](tools/shot-list.html) | Build a shot board from notes, export CSV or Markdown |
| [Camera Move Library](tools/camera-moves.html) | Pick a camera move by purpose and copy the prompt phrasing |

### Grow and budget
| Tool | What it does |
|---|---|
| [Opening Hook Builder](tools/hook-builder.html) | Three-second hooks from a promise, claim, or question |
| [Title and Thumbnail Tester](tools/title-tester.html) | Score a title for length, specificity, and curiosity |
| [A/B Title Split Tester](tools/ab-title-test.html) | Compare two titles and pick a winner with a reason |
| [Hashtag and Tag Generator](tools/hashtag-generator.html) | Balanced tag sets for reach, intent, and story |
| [Short Drama Budget Estimator](tools/budget-estimator.html) | Generation, references, voice, and cleanup costs |
| [Episode Asset Checklist](tools/asset-checklist.html) | Exactly which assets an episode needs |

### Advanced planning
| Tool | What it does |
|---|---|
| [Scene Pacing Analyzer](tools/pacing-analyzer.html) | Find slow stretches and shots that hold too long |
| [Dialogue Splitter](tools/dialogue-splitter.html) | Break a long speech into natural beats |
| [Voice Cast Planner](tools/voice-cast.html) | Lines and read time per character |
| [Scene Transition Planner](tools/transition-planner.html) | Match on action, sound, or a held object |
| [Series Title Generator](tools/title-generator.html) | Series names from genre, lead, and hook |
| [Line Balance Checker](tools/line-balance.html) | See who talks too much |
| [Continuity Score](tools/continuity-score.html) | Rate setup readiness before rendering |
| [Retention Hook Builder](tools/retention-builder.html) | Open loop, mid payoff, next-episode reason |
| [Shot Density Checker](tools/density-check.html) | Spot shots that look busy but carry no action |
| [Next Episode Hook Builder](tools/next-episode-hook.html) | Visual, line, and sound hooks for the next episode |

### Labs
| Tool | What it does |
|---|---|
| [Frame Decoder](tools/frame-analyzer.html) | Contact sheet, action timeline, and motion curve from any video, fully in-browser |

### Know your audience
| Tool | What it does |
|---|---|
| [Comment Miner](tools/comment-miner.html) | Ranked demand signals and content ideas from your own comment section |

### For your business
| Tool | What it does |
|---|---|
| [Invoice Follow-up Planner](tools/invoice-chaser.html) | Plan payment reminders with due-date status for each unpaid invoice. |
| [Cash Runway Calculator](tools/cash-runway.html) | See how many months your business can keep going on current cash flow. |
| [Payment Fee Calculator](tools/fee-calculator.html) | Work out what a card payment nets you and how much to add if the buyer covers the fee. |
| [Brand Deal Rate Card](tools/deal-tracker.html) | Price a sponsored post from views, production, usage rights, and exclusivity. |
| [Freelance Rate Calculator](tools/rate-calculator.html) | Find the hourly rate that covers your target income after unpaid time and a buffer. |
| [Attribution Link Builder](tools/utm-builder.html) | Build tracked links in a batch so you know which channel brought someone in. |
| [Thumbnail Safe Zone Preview](tools/thumbnail-crop.html) | Check a thumbnail and title in feed and vertical player safe areas. |
| [Lead Follow-up Tracker](tools/follow-up-tracker.html) | Keep leads from slipping through a spreadsheet with a simple next-contact list. |
| [Competitor Change Log](tools/competitor-log.html) | See only what changed between two notes on a competitor. |
| [Ad Click Auditor](tools/click-audit.html) | Flag repeated IPs, tiny dwell times, and odd hours in a click log. |

## How it works

Each tool is a single HTML file with inline CSS and JavaScript. There is no build step, no framework, and no server. Open any `tools/*.html` file directly in a browser and it works offline.

Nothing is collected. Text you paste stays in the page and disappears when you close the tab. See the [privacy policy](privacy.html) for details.

## Run locally

```bash
git clone https://github.com/wujiaxiao69-arch/storysplitter.git
cd storysplitter
python -m http.server 8000
```

Then open http://localhost:8000/hub.html. You can also open any tool file directly without a server.

## Studio Kit

The [Studio Kit](https://jingjinshop.com/studio.html) is the full workflow behind these tools: a workbook, a printable quick card, timing rules, and a 16-point pre-delivery check for short-form AI drama. Individual and Studio licenses are available.

## License

The free tools are provided as-is for personal and commercial use. You may use the output in your own projects. The Studio Kit has its own license terms, described on its page.

## Contact

Questions: wujiaxiao69@gmail.com
