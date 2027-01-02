### Hi, I'm Samrat

First-year B.Tech AI student at Bennett University, India. I like building data and ML tools in Python, and I contribute to open source.

[![A comet swings round a black hole into a star, then 200 comets learn to do the same](https://raw.githubusercontent.com/Spy1198/slingstar/main/docs/slingstar.gif)](https://spy1198.github.io/slingstar/)

**[Slingstar](https://spy1198.github.io/slingstar/)** ([code](https://github.com/Spy1198/slingstar)): pull back, let go, hit the star, with 50+ levels across many different worlds. Or watch 200 comets learn to do it with an evolutionary algorithm, written in plain JavaScript.

**Open source**

- **[darnit](https://github.com/darnitdevorg/darnit)** (OpenSSF): 7 merged PRs
  - [#1525](https://github.com/darnitdevorg/darnit/pull/1525): recognize `npm-shrinkwrap.json` and `pylock.toml`, so projects that use them no longer fail the lock file check
  - [#1497](https://github.com/darnitdevorg/darnit/pull/1497): find license files named `LICENSE-MIT`, `LICENSE-APACHE` or `MIT-LICENSE`, the names many Rust projects use
  - [#1358](https://github.com/darnitdevorg/darnit/pull/1358): make a mistyped query an error, because it could count as a passed security check
  - [#1330](https://github.com/darnitdevorg/darnit/pull/1330): fix security checks that could pass wrongly because they read only the first 2,000 characters of a command's output
  - [#1203](https://github.com/darnitdevorg/darnit/pull/1203): show a clear error instead of a traceback when a control fails to load
  - [#1254](https://github.com/darnitdevorg/darnit/pull/1254): document how a shell pipeline can hide a failed check
  - [#1130](https://github.com/darnitdevorg/darnit/pull/1130): README fixes
- **[FLAML](https://github.com/microsoft/FLAML)** (Microsoft): 10 merged PRs, including
  - [#1811](https://github.com/microsoft/FLAML/pull/1811): use accuracy as the default metric when forecasting classes, because a single wrong prediction could give a loss of about 10^15
  - [#1815](https://github.com/microsoft/FLAML/pull/1815): fix stacking with `svc` or `enet`, which crashed when it ran in several processes
  - [#1782](https://github.com/microsoft/FLAML/pull/1782): fix `predict` for token classification models logged to MLflow
  - [#1784](https://github.com/microsoft/FLAML/pull/1784) and [#1792](https://github.com/microsoft/FLAML/pull/1792): stop hiding the GPUs from later code after a transformer is trained, or fails to train
  - [#1775](https://github.com/microsoft/FLAML/pull/1775): fix token classification, which failed in training when the labels had a custom index
- **[recommenders](https://github.com/recommenders-team/recommenders)**: [#2529](https://github.com/recommenders-team/recommenders/pull/2529), keep a column named `key` when pairing users and items
- **[causalml](https://github.com/uber/causalml)** (Uber): [#1362](https://github.com/uber/causalml/pull/1362), skip rows with a missing score when matching nearest neighbors
- **[Panel](https://github.com/holoviz/panel)** (HoloViz): [#9578](https://github.com/holoviz/panel/pull/9578), use the number of rows and columns you pass when copying a `GridSpec`
- **[RISC-V ISA Explorer](https://github.com/riscv/riscv-isa-explorer)**: [#904](https://github.com/riscv/riscv-isa-explorer/pull/904), explain the mistake when a profile name is pasted as `-march`
- **[OSS-CRS](https://github.com/ossf/oss-crs)** (OpenSSF): [measured why a fuzzer ignored its starting inputs](https://github.com/ossf/oss-crs/pull/692#issuecomment-7987443075), and tested a one-line fix that raised coverage about 2.8x on libxml2. Also [tested a fix for results lost on exit](https://github.com/ossf/oss-crs/pull/732) and showed a case it missed, which led to a new command in that PR

**Projects**

- **[ai-silent-mistakes](https://github.com/Spy1198/ai-silent-mistakes)**: does an AI agent tell you when your data is broken? In a small test it warned the user in 1 of 10 cases, and in 10 of 10 when its tool pointed the problem out
- **[inherited-risk-prototype](https://github.com/Spy1198/inherited-risk-prototype)**: do well-run apps depend on weaker ones? I measured 30 apps and their 1,432 direct dependencies with OpenSSF Scorecard, deps.dev and OSV
- **[oss-crs-atheris-poc](https://github.com/Spy1198/oss-crs-atheris-poc)**: a Python fuzzing harness that found a bug in isodate ([fix proposed](https://github.com/gweis/isodate/pull/131))
- **[darnit-toy-plugin](https://github.com/Spy1198/darnit-toy-plugin)**: a small compliance plugin, with notes on what was hard for a newcomer
- **[study-tutor](https://github.com/Spy1198/study-tutor)**: answers questions from my lecture PDFs and cites the page. It had the right page in its top 5 for 24 of 25 test questions
- **[code-search-index-engine](https://github.com/Spy1198/code-search-index-engine)**: a small code search tool with its own inverted index and BM25 ranking, benchmarked against ripgrep

**Games you can play in the browser**

- **[Bit Drop](https://spy1198.github.io/bit-drop/)** ([code](https://github.com/Spy1198/bit-drop)): numbers fall, and you flip bits to match them in binary before they land. Works offline
- **[Logic Four](https://spy1198.github.io/logic-four/)** ([code](https://github.com/Spy1198/logic-four)): four in a row where a logic gate decides whose disc falls. Play a friend online, or a computer player that uses minimax with alpha-beta pruning
- **[Type Along](https://spy1198.github.io/type-along/)** ([code](https://github.com/Spy1198/type-along)): type the lyrics of almost any song at the speed of the singer

**Learning now:** machine learning, and data structures and algorithms in Python
