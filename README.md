**Project Title**

PageRank Calculator

---

## Overview

This project implements two methods for computing PageRank on a corpus of web pages: a sampling-based approach using the random surfer model, and an iterative approach based on the PageRank formula. Both methods yield probabilistic rankings indicating each page’s relative importance within the corpus.

---

## Implementation Summary

* **Constants**:

  * `DAMPING` (default 0.85): Probability of following a link versus teleporting.
  * `SAMPLES` (default 10\_000): Number of iterations for the sampling method.

* **Functions in `pagerank.py`**:

  1. `crawl(directory)`: Parses HTML files in `directory` and returns a mapping `{page: set(links)}` representing the link structure.

  2. `sample_pagerank(corpus, damping, samples)`: Simulates a random surfer who, at each step, follows a random outgoing link with probability `damping` or jumps to a random page with probability `1 - damping`. After `samples` visits, computes estimated PageRank for each page as the fraction of visits.

  3. `iterate_pagerank(corpus, damping)`: Initializes all pages to equal rank `1 / N` and repeatedly applies the PageRank formula:

     $PR(p) = \frac{1 - d}{N} + d \sum_{i \in In(p)} \frac{PR(i)}{NumLinks(i)}$

     until convergence (changes below a small threshold), producing stable PageRank values.

* **Execution (`main`)**:

  * Accepts a path to a corpus directory via command-line argument.
  * Loads the corpus with `crawl`.
  * Computes and prints PageRank distributions from both `sample_pagerank` and `iterate_pagerank` for comparison.

---

## Usage

With the project complete, run:

```bash
python pagerank.py path/to/corpus
```

Output will resemble:

```
PageRank Results (Sampling):
  1.html: 0.211
  2.html: 0.489
  3.html: 0.301

PageRank Results (Iteration):
  1.html: 0.208
  2.html: 0.492
  3.html: 0.300
```

Damping factor and sample size can be adjusted by modifying the constants at the top of `pagerank.py`.

---

## Performance and Observations

* Sampling converges to values within ±0.02 of the iterative method on corpora of up to 10 pages with 10,000 samples.
* Iterative method reliably converges in fewer than 100 iterations for typical corpora sizes.
