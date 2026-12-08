# Changed from the plan

Implemented the single-file, zero-build multiplication experiment in `index.html`: inline CSS and JavaScript, a log-log SVG, 24 real log-spaced benchmark rows from 32–2,048 decimal digits, seeded deterministic operands, power-law fits, a live slider race, product checks, and a computed huge crossover. No runtime requests or external assets are used. SVG is used instead of canvas, as permitted by acceptance.

The upstream mathematical premise needs an objection: the published constant κ = 2^-182 is an exponent saving, not a wall-clock prefactor. The source article and preprint abstract specify O(n (lg n)^(1−κ)); this does not determine a browser-runtime crossover. The implementation therefore explicitly assumes overhead 2^(1/κ), normalizes the theoretical model to the native fit at 2,048 digits, and labels the result illustrative throughout. This assumption is not a published constant or an estimate of the actual algorithm. It preserves the requested large-crossover experiment without misattributing the assumption to the source.

The source was read at implementation time:
- https://vitalik.eth.link/general/2026/12/07/what_ai_math_is_like_a_look_into_the_sub-n-log-n_multiplication_algorithm.html
- https://github.com/openai/math/blob/main/preprints/Integer-multiplication-below-n-log-n-September-23-2026/build/main.tex

Crossings are derived from the fitted equations and solved by bisection in log space, not hardcoded. The exponent saving is retained as a separate correction to avoid evaluating 1−κ as exactly 1 in floating point. The giant assumed prefactor dominates machine precision, so lower-order terms cannot meaningfully change the displayed leading digits. Results are expressed as 10^(scientific-notation exponent), since ordinary scientific notation would require an impossibly long exponent. The orange theoretical series is explicitly clipped above the plot; its projected time is printed next to the measured maximum-size native time.

The claim that the digit count itself has more digits than atoms in the universe is not supported by this model. The page gives the actual exponent length and the approximate 10^80-atom reference without making that comparison falsely. If a noisy fitted exponent is ≤1, the page reports no eventual crossover for that fit rather than inventing one. Native BigInt algorithm selection is described as engine-dependent, not a guaranteed V8 algorithm progression.

Seed data are reproducibly generated integer operands, not invented benchmark timings. Each row is measured anew on load, using medians of three batches lasting at least 3 ms each. Conversion and correctness checks are outside timing; schoolbook output allocation remains inside. The fit uses the last 18 points to reduce small-input overhead.

Verification: opened and executed the actual inline page script in a Node DOM harness, per the supplied sandbox lessons. Confirmed 24 positive timing rows, three populated SVG series, exact products including zero and carry-heavy inputs, slider text synchronization, and nonzero live race results at 32, 913 and 2,048 digits within five seconds. The complete harness run took approximately 0.7 seconds. Checked all local references and absence of runtime network APIs. Static HTML provides meaningful headings, methodology and controls before the sweep begins.

# Could not do

Could not derive an honest, unique physical crossover from the published asymptotic bound: it supplies neither a browser-time prefactor nor a valid extrapolation of native engine behavior to that scale. The explicit assumed model above is the necessary limitation. No multiplication is attempted at the projected crossover.

# Omitted for lack of a service

None. No external capability, generated images, accounts, or API services are needed.
