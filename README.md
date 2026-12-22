# Bent Spectrum

A free, shareable horseshoe-theory quiz that doesn't require the Nazi app. Horseshoe theory says the far left and far right bend round until they meet. This quiz draws the "shoe" from real party polling, so it bends where the data bends and stays apart where it doesn't.

**Live:** https://HoudtKoers.github.io/BentSpectrum/

## Two quizzes

- **Foreign policy** (36 statements): four rings (Ukraine and Russia, Israel and Palestine, US power and a multipolar world, and the European Union) plus ten values statements.
- **Economics** (43 statements): three rings (spending, pensions and welfare; trade; and property and big business) plus the same ten values statements. The spending ring leaves out who pays, because that's where the two ends part company. Answer every question the way a certain 19th-century economist would and you'll find a secret result.

## How it works

- **Bands.** The shoe is split into seven bands, sized by their share of Western voters: far left 2%, radical left 5%, progressive 13%, liberal centre 25%, centre-right 26%, national right 24%, far right 5%. "Western" means the EU, EFTA, the Five Eyes and Ukraine, weighted by population (about 980 million people).
- **Rings.** Each ring is a curve of how strongly each part of the spectrum leans on that issue, built from party-level polling (mainly Germany, France, the UK and the US). Colour shows the side favoured; faded colour means opinion is split.
- **Scoring.** Each answer counts towards one side of a ring. "Unsure" counts as half a vote for the middle. The quiz finds the point on the shoe that best fits your rings and values together.
- **Results.** You get a band, an archetype, your position (roughly what share of Western voters sit to your left) and a ring-by-ring breakdown. Answers that pull to opposite parts of the shoe come out **Off the Chart**; answers that contradict each other, such as agreeing with both sides of the same question, or that are mostly Unsure come out **The Weathervane**.

## Well-known figures

Fifty public figures are scored as if they had answered every statement the way their public record suggests. They're run through the same scoring and lined up one per 2% wedge, and each result tells you who you're most like. Off the Chart results are matched to the fringe figure with the nearest mix; Weathervanes get Kanye West or Count Binface. These are editorial readings of public records, not polls of the people named.

## Privacy

Everything runs in your browser. No answers are sent anywhere, and shared result links carry only your scores, never your individual answers.

## Sources

Full source links are listed under each quiz on the page. They include Pew Research Center, Gallup, YouGov (UK and Germany), Ipsos (UK and Germany), Forsa, Ifop, Elabe, ZDF Politbarometer, the Chicago Council, Konrad-Adenauer-Stiftung and More in Common.

## Running it

It's a single self-contained `index.html` with no build step. Open it in a browser or host it anywhere static, such as GitHub Pages. If you host your own copy, change `QUIZ_URL` in the script so copied results link to your copy.

## Caveats

Party placement into bands and the exact points where the rings switch colour involve judgement. Treat the shoe as a sketch, not a measurement.
