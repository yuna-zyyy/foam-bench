# Foam Bench

A lab tool for shampoo foam tests. It tells you which mix to test next, and when to stop.

**Open it:** https://yuna-zyyy.github.io/foam-bench/

## How it works

1. **Plan:** name the ingredient and the surfactants
2. **Test:** get one mix at a time. Weigh one shared base, split it into cups, and type in the foam heights or read them from photos
3. **Decide:** if the foam did not go up, the mix is dropped. If it did, it comes back for a repeat
4. **Results:** see which changes are bigger than the margin of error, and estimate ratios you have not tested

The list keeps mixes that share surfactants next to each other, so the same bottles stay out.

## Does it save tests?

In a simulation with the same spread as the example data, 29 mixes took about 116 tests instead of 174.
It found 65% of the truly better mixes, against 67% when everything was tested three times.
Replayed on the 21 mixes of the example that were fully repeated, it needed about 87 tests instead of 126, and the two strongest mixes were always kept.
This has not been tried in a lab yet.

## The example

The page opens with 158 real foam tests of 29 mixes from 2024 and 2025. The ingredient is called Ingredient X.
In this data it seems to add foam in 3 of 29 mixes, and 21 are still unclear.

## Limits

- A mix dropped after one or two tests is a quick check, not proof that it does not work
- Verdicts are not corrected for comparing many mixes at once, so repeat a winner before you rely on it
- Estimates miss a hidden test by about 11 ml on average, so use them to choose tests, not to replace them
- Foam height alone does not prove that an ingredient is a surfactant. That needs a surface tension test
- Results you enter stay in your own browser

Built with Claude. One HTML file, no install.
