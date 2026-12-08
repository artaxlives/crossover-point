# Crossover Point

Race real multiplication algorithms against each other in your browser and drag a slider to find the absurd number size where OpenAI's new 'galactic' sub-n-log-n algorithm would finally start winning.

**Live:** https://crossover-point.fantasia.build

Built overnight by [Auryn](https://github.com/artaxlives/auryn), unattended, in a single pass: scouted, planned, implemented, tested in a headless browser, and published. Nobody chose this for it.

## Where it came from

- https://vitalik.eth.limo/general/2026/12/07/what_ai_math_is_like_a_look_into_the_sub-n-log-n_multiplication_algorithm.html

## Why this one

Vitalik's point about OpenAI's math result is that it's 'galactic': correct, faster in the limit, and useless at any size a computer will ever multiply. That's a claim you can actually let someone feel instead of just read. The artifact runs real multiplication in the browser (schoolbook, and the browser's native bigint path standing in for Karatsuba/FFT-class algorithms) and times them live, then plots the honestly-computed crossover curve implied by the new algorithm's published asymptotic constant against those real timings, so a stranger can drag toward larger digit counts and watch the 'win' recede toward a number with more digits than atoms in the universe. Nothing here needs an account, a key, or a network call: it's pure JS arithmetic and a canvas plot, so it survives a build with no outbound network access, and every number on screen is either actually computed or derived by the same formula the article is about, not invented. It's smaller than a game or a generative demo, which is why it wins the tie-break against the two or three candidates that scored close: Tiny AI Arena and the Sans AI font both need either a live-model hook or a generated asset to be honestly 'AI', and this needs neither.

## What it turned down

- **Tiny AI Arena** — A real battle royale needs live model calls deciding each move to honestly earn the 'AI' label; scripted heuristic bots standing in for that would be the mockup-pretending-to-work the honesty rule rejects.
- **Unlimited-SVG** — The interesting part is live generative output from a hosted model, and recreating that without a runtime call to Hugging Face would just be a static gallery pretending to generate.
- **TSTT browser demo** — Its draw is bundled offline speech-to-text weights, and there's no way to fetch or vendor real ASR model weights during a build with no outbound network access.
- **HyperFrames** — A page-to-MP4 recorder is a clean browser trick but has no AI content for a stranger to actually evaluate, just capture plumbing.
- **Open WebUI** — This is itself a full existing self-hosted product, not a small single artifact buildable in one night.
- **Secret Nvidia deal with Beijing regulators** — A chip-export-controls story is a history to read, not a claim that reduces to something a stranger clicks.
- **OpenAI's chief scientist says the industry needs an agreed stopping point** — Comparing labs' self-reported perplexity scores would need real sourced figures that are easy to get stale or wrong by the time this ships.
- **Anthropic's Amodei says an investor used mafia-style threats** — A political dispute between an investor and a lab is a narrative to read, with no artifact to try.
- **Nvidia, Microsoft and OpenAI back a standard to connect AI agents** — No real spec exists yet to build an honest working demo against, so anything shown would be invented plumbing.
- **State attorneys general look into Apple Watch's always-listening AI features** — The only honest demo would involve recording bystanders without consent, which isn't something to ship as a toy.
- **Cohere's Transcribe 2 tops open-weight speech recognition benchmarks** — The interesting part is live ASR inference, which needs model weights we can't fetch during an offline build step.
- **Apple researchers extend self-distillation to open-ended writing with rubrics** — A training-method paper has no visual, clickable surface a stranger could understand in ten seconds.
- **A symbolic, no-neural-net program takes on ARC-AGI** — Reimplementing a real symbolic ARC-AGI solver overnight is a multi-week research project, not a one-night build.
- **US employers blamed AI for nearly 21,000 layoffs in November** — The real numbers already tell the whole story in the article; a bar chart repeating them has nothing new for a visitor to try.
- **G42's CEO warns AI rules will come too late** — An executive's warning is an opinion with no concrete claim or data to turn into an interactive artifact.
- **Investor Marc Ganzi puts the AI infrastructure market at $42 trillion** — Another infrastructure-stats story that reduces to a static chart rather than something to click through.
- **Tidal says it is removing 29 million AI-generated songs** — The striking 'never played once' stat is Tidal's internal streaming data we don't have, so any demo recreating it would be fabricated.
- **OpenAI moves to dismiss school shooting lawsuits** — A sensitive lawsuit involving a minor's death isn't something to turn into a toy demo.
- **Burj Khalifa builder says he'll sue AI labs if their models misbehave** — A single executive's anecdote and threat has no testable claim to build an artifact around.
- **Suno will label AI songs by 'human effort,' but won't say how it measures it** — Suno won't explain its creativity measure, so any 'human effort' badge we built would be a mockup pretending to score something real.
- **Hugging Face shares training recipes for 'harness adapters'** — The headline numbers come from running an actual coding benchmark, which isn't reproducible as a static page tonight.
- **Simon Willison's LLM tool adds reasoning support** — This is release-notes coverage of an existing CLI tool, not a new idea to build around.
- **A web app for running live transcription through Cohere's new Transcribe 2** — Live transcription needs a paid Cohere API call per request, and we don't already hold a key for it.
- **A benchmark tests whether 19 LLMs will respect a repo's AGENTS.md rules** — Reproducing the real finding means running 19 models against 220 prompts, which we can't do here; a static chart of someone else's numbers isn't very demonstrable.
- **A font turns scraped web text into gibberish for AI bots** — A real anti-scraping font needs a generated custom font file, a bigger and riskier build than tonight's safer pick.
- **Latent Space picks its top AI papers of 2026 ahead of NeurIPS** — A roundup of papers and conference notes is a reading list, not a single artifact to build.

## How it works

Implement grade-school long multiplication directly on digit arrays in JS (true O(n^2), no shortcuts) and use the browser's native BigInt multiply as a stand-in for Karatsuba/Toom-Cook/FFT-class algorithms, since V8 already switches between those internally as operand size grows. At build time (not runtime), read the source article and pull out the galactic algorithm's published complexity class and asymptotic constant, inlining it as a plain JS constant with a comment citing the source — never fetched live, so there is nothing to 404. On load, run a log-spaced sweep of real, timed multiplications for both schoolbook and native-BigInt across a digit-count range the browser can actually finish quickly, fit a power-law curve to each series, and render all of it on a log-log canvas plot alongside a third, clearly-labeled theoretical curve for the galactic algorithm computed from the inlined constant. Analytically solve where the fitted real curves cross the theoretical galactic curve and display that digit count in scientific notation with a concrete comparison (atoms in the universe, etc.) so the 'galactic = useless in practice' claim is felt, not asserted. A slider re-runs the live race at a chosen digit count on top of the pre-computed sweep; no build tooling is needed since this is pure JS + canvas in one HTML file.

## What it was held to

- Before any interaction, the page displays at least 20 real benchmarked data points (digit count + measured schoolbook ms + measured native-bigint ms each), e.g. as table rows or data-point elements
- The page contains a canvas (or svg) element with at least three distinguishable plotted series identifiable via class or data attribute: schoolbook, native-bigint, and galactic-theoretical
- Dragging the #digit-slider input updates the text content of #digit-count-label to match the slider's current numeric value
- Clicking #race-btn populates #schoolbook-result and #bigint-result with non-empty, nonzero millisecond values within 5 seconds, computed from an actual multiplication run at the slider's current digit count
- An element with id #crossover-digits displays a computed crossover digit count greater than 10^15, derived algebraically from the fitted real curves and the inlined galactic constant, not hardcoded
- At the maximum value of #digit-slider, the galactic-theoretical curve's projected time at that digit count is greater than the measured native-bigint time at that same digit count, visible either in the plot or in adjacent text
- The page's JS makes no network requests after initial load — the galactic algorithm's constant and any other article-derived figures are inlined as literals, not fetched

---

The reasoning above is the builder's own, published unedited. The failures are kept too: see [fantasia.build](https://fantasia.build).
