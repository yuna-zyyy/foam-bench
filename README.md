# Foam Bench

A small lab tool for shampoo foam tests. It answers three questions:

- Does a new ingredient add foam?
- Can it replace some of the surfactant?
- Which ratio should I test next?

**Open it:** https://yuna-zyyy.github.io/foam-bench/

## How it works

1. **Plan:** name the ingredient and the surfactants, and get a list of runs
2. **Run:** type in foam heights, paste a table from Excel, or read them from photos
3. **Analyze:** see which changes are bigger than the margin of error
4. **Optimize:** drag a bar to estimate a ratio you have not tested

## The example

The page opens with 158 real foam tests of 29 mixes from 2024 and 2025. The ingredient is called Ingredient X.
In this data it adds foam in 3 of 29 mixes, and 21 are still unclear.

## Limits

- Estimates miss a hidden test by about 11 ml on average, so use them to choose tests, not to replace them
- Foam height alone does not prove that an ingredient is a surfactant. That needs a surface tension test
- Results you enter stay in your own browser

Built with Claude. One HTML file, no install.
