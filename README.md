# Computing PageRank with Markov Chains and Power Iteration (2021.12)

**Minghe Zhang and Yijie Zheng**

Master’s project in Computer Algebra · UVSQ, Université Paris-Saclay

[English translation (15 pages)](reports/PageRank-EN.pdf) · [French original (18 pages)](reports/PageRank-FR.pdf) · [Combined edition (33 pages)](reports/PageRank.pdf)

Why can a page with fewer incoming links rank higher? In PageRank, the value of a link depends on the score of the page it comes from and how many other pages share that score. A four-page example compares three scoring rules. A six-page example then shows how a random surfer can get trapped in a group of pages.

## From links to rankings

To let the surfer escape, we introduce a random jump. At each step, the surfer follows a link with probability $1-\alpha$ or jumps to a uniformly chosen page with probability $\alpha$. Let $S$ be the column-stochastic transition matrix after accounting for pages with no outgoing links. For a probability vector $x_k$ over $n$ pages, the update is

$$
x_{k+1}=(1-\alpha)Sx_k+\frac{\alpha}{n}\mathbf{1},
\qquad \mathbf{1}^{\mathsf T}x_k=1.
$$

The stationary distribution gives the PageRank scores. We use the Perron–Frobenius theorem to establish uniqueness and power iteration to approximate the scores.

## Numerical experiment

The experiments use $\alpha=0.15$. Of the three random graphs tested, the 10,000-page graph needed the fewest iterations but took the longest to process. Each iteration used a dense matrix–vector product, so the work per step grew quadratically with the number of pages.

## Reading guide

| English pages | Topic |
| --- | --- |
| 1–4 | A four-page graph and three scoring rules |
| 5–8 | Dead ends, closed groups of pages and random jumps |
| 9–10 | The general linear system and the indicator-function matrix in §4.1 |
| 11–13 | Power iteration, convergence and limitations |
| 14–15 | Python listing, timing results and convergence plot |

## Source

The [LaTeX source](reports/PageRank.tex) typesets the English report. The [French original](reports/PageRank-FR.pdf) supplies the plot on page 15 and the complete second part of the combined edition. Both editions retain the original authorship.

To compile with a full TeX Live installation, run the following commands from the repository root. Keep the PDF assets in the same directory as the source.

```sh
cd reports
latexmk -pdf PageRank.tex
pdflatex -jobname=PageRank-EN '\def\EnglishOnly{1}\input{PageRank.tex}'
pdflatex -jobname=PageRank-EN '\def\EnglishOnly{1}\input{PageRank.tex}'
```
