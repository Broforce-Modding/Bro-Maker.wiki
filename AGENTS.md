# Bro-Maker wiki

The GitHub wiki of [Bro-Maker](https://github.com/Broforce-Modding/Bro-Maker), served at `https://github.com/Broforce-Modding/Bro-Maker/wiki/<Page-Name>`.

## Scope

- This wiki holds only what a reader needs BroMakerLib for. General modding (setup, `bt`, the build system, Unity Mod Manager, logs and debugging, Harmony, the game's code, multiplayer, releasing, RocketLib) belongs on the [BroforceMods wiki](https://github.com/alexneargarder/BroforceMods/wiki): link its page directly instead of covering the topic here.
- Give each fact one page and link it from the others instead of restating it. Navigation may repeat links.

## Pages and links

- A page's title is its file name with hyphens shown as spaces. `&` and `'` stay literal in file names (`FAQ-&-Common-Issues.md`). A hyphen that must show in the title is U+2010 `‐` in the file name, and every link to that page uses the same character.
- Page names ignore folders: a page in a subfolder is linked by its file name alone, so no two files share a name.
- Link a page here with `[[Page Name]]` or `[[display text|Page-Name]]`, display text first. The target is the file name without `.md`, matched case-insensitively, with spaces or hyphens.
- Give a section link display text, `[[display text|Page-Name#anchor]]`: without it the link text shows the raw `#anchor`.
- A heading's anchor is its text lowercased, with every character other than letters, digits, spaces, `-` and `_` dropped (backticks and dots included) and each space turned into `-`. A repeated heading gets `-1`, `-2` and so on. Rewording a heading changes its anchor: search the pages for the old `#anchor` and fix each link.
- In a table cell, escape the wiki link's pipe, `[[display text\|Page-Name]]`: an unescaped one splits the cell.
- Never put backticks inside a wiki link's display text. Keep a code-formatted term outside the link.
- `[[ ]]` reaches only this wiki. Link anything else, BroforceMods wiki pages included, with a markdown link to its full URL.
- Put a link on its natural anchor in the sentence, not in a trailing `See [[X]]` sentence, unless that anchor would mislead (a file name that reads as a link to the file) or several links would make the sentence unreadable.
- Link a repo or library at its first prose mention in each top-level section (the page's highest heading level), or once on a page without headings (a path is no mention): its Thunderstore package where the reader installs it, its GitHub repo where the text is about its code.
- Put a new image in Bro-Maker's [`images/wiki/`](https://github.com/Broforce-Modding/Bro-Maker/tree/main/images/wiki) on `main` first: the page shows a broken image until it's there. Name it in lowercase with `-` between words, starting with the program it shows. Embed it by raw URL with alt text saying what it shows: `![alt text](https://raw.githubusercontent.com/Broforce-Modding/Bro-Maker/main/images/wiki/<file>)`.

## Navigation

- Link every page from `_Sidebar.md` or from a page linked that way. A new page adds such a link, and a new ability page also adds its row to its slot's presets table.
- Renaming or deleting a page breaks every link to its old name: update the links to it here and on the BroforceMods wiki, which links pages here by full URL.
- `AGENTS.md` and the squash-merge message template (live at `/wiki/SQUASH_TEMPLATE`) are no reader pages: never link them from Home or `_Sidebar`. The every-page-linked rule exempts them.

## Writing

- Address the reader as "you", someone building a bro. State prerequisites and limitations before the steps they gate.
- A page holds only what a reader needs to set up, make, debug and release their own bro. Leave out how the game or BroMakerLib works inside where the reader needs only what it does, precedence orders and edge cases a reader following the page doesn't meet, workflows for contributing to BroMaker or for AI agents, and exhaustive lists of conditions where one sentence of the behavior serves the reader.
- Recommend an approach where one suits the reader better, with its trade-offs. Keep "I" for the author's own recommendations, experience and work. FAQ questions are in the reader's voice ("How do I...?").
- Write a caveat as a plain sentence, not a bold imperative.
- Describe current behavior only: no previous versions, old behavior or migration notes ("previously", "no longer", "as of version X", "this replaces").
- A page that documents a version of a mod or library that isn't released yet opens with one notice line, followed by a blank line: `> This page describes <name> <version>, which isn't released yet.`, or `> Parts of this page describe <name> <version>, which isn't released yet.` on a page mostly about the game or tools. With two versions it's `> This page describes <name> <version> and <version>, which aren't released yet.` Remove the line in the change that goes out with that release.
- Cite only public sources, never private notes, benchmarks or tracking. State a number as a fact or leave it out.
- No superlatives ("easiest", "best", "fastest") without a comparison behind them, and no completeness words ("complete", "every", "all", "full list") unless the page is the exhaustive source.
- Files, folders, tools and builds don't act: not "lives", "sits", "hooks into", "wires up", "bakes in", "spins up", "hands off". Use "is located at", "is installed in", "configures", "creates", "includes", "copies", "runs".
- Use the direct technical word over a colorful one, and never call a page or section a "tour", "deep dive", "walk-through", "rundown" or "breakdown". Delete connecting phrases that carry nothing ("regardless of which path you take", "here's the deal").
- Not "ships"/"ships with" (use "includes", "provides", "contains"), "adopt" for using a tool or file (use "use", "set up"), or "tune"/"tuning" for setting fields (use "set", "configure", "override").
- No em dashes, en dashes or ` -- `. No semicolons outside code. Straight quotes and apostrophes only.
- Never use these words, in any form: delve, tapestry, testament, interplay, intricate, pivotal, foster, garner, underscore, showcase, leverage, utilize, robust, comprehensive, seamless, streamline, meticulous, multifaceted, nuanced, myriad, plethora, holistic, empower, harness, elevate, synergy, paradigm, boasts, renowned, groundbreaking, load-bearing, furthermore, moreover, additionally, notably, subproject. Nor these phrases: "not just", "not only", "not merely", "it's worth noting", "needless to say", "in summary", "in conclusion", "let me know if", "I hope this helps". No marketing adjectives.
- Write Windows paths with backslashes (`Mods\BroMaker-BroMaker\`). A Linux path beside one, and a path inside a JSON value, uses forward slashes.
- Take a C# example from a working bro where one fits, such as those in [BroforceMods](https://github.com/alexneargarder/BroforceMods), opening with `// From <bro name>`.
- JSON examples may carry `//` comments, such as a value's type (`// float`, `// Projectile`): BroMaker's JSON loader skips them.

## Page structure

- An ability preset page: `- **Source bro:**` and `- **Preset for JSON:**` lines (a passive's page puts a short description above them), `## JSON` (the minimum configuration, then one overriding fields), `## Fields` (a line linking Common-Ability-Options, then a `Field | Type | Default | Purpose` table of the preset's own fields or a sentence that it adds none, then any `###` sections for its projectile, grenade or other defaults), `## Animation defaults`, then any `## Conflicts`. A defaults section gives a `Field | Default` table of the values the preset sets itself, a link to the shared or base defaults it uses unchanged, or both, or else a sentence that the preset has none. A defaults table covering several configs gives each config its own column, headed by its field name, in place of `Default`. A page covering several presets states a description or `## Conflicts` they share once and repeats the rest under an `##` per preset.
- A page opening with a table of contents gets a line in it for each section or entry added.

## Checking claims

Check each claim before it goes on a page, against the source that settles its kind:
- What BroMaker does (JSON keys, fields and defaults, mod files, loading, `CustomHero` members): BroMakerLib's source on [Bro-Maker](https://github.com/Broforce-Modding/Bro-Maker) `main`. An ability page's fields belong to the class whose `[SpecialPreset]`, `[MeleePreset]` or `[PassivePreset]` name is the page's preset.
- What a reader installs, and its version: the [BroMaker](https://thunderstore.io/c/broforce/p/BroMaker/BroMaker/) package on Thunderstore.
- Vanilla bros' fields, their defaults and what the game's methods do: the game's code, decompiled from `Assembly-CSharp.dll`. The [Broforce-Docs wiki](https://github.com/Broforce-Modding/Broforce-Docs/wiki) is generated and can be wrong: use it to find a class or member, then confirm in the decompiled code.
- How a bro behaves in play (animation, timing, hit ranges, sounds): a run in the game.
- A C# snippet: compile it, wrapped in the smallest class or method that holds it, in a .NET Framework 3.5 project referencing BroforceMods' `libs/`, BroMakerLib and RocketLib.
- Open every link, and match every `#anchor` to a heading on its target page.
