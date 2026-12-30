# PageRank 算法研究

**A Study of the PageRank Algorithm**

Minghe Zhang and Yijie Zheng · Computer Algebra · UVSQ, Université Paris-Saclay

[English translation (15 pages)](reports/PageRank-EN.pdf) · [Version originale en français (18 pages)](reports/PageRank-FR.pdf) · [英法合订版（33 页）](reports/PageRank.pdf)

为什么入链更多的网页，排名却可能更低？这份硕士课程报告从四个网页的例子出发，考察链接来源及其出链数如何影响排名。随后用六个网页的例子说明，随机浏览者可能进入一个无法离开的网页集合。报告引入随机跳转，分析平稳分布的唯一性，并用 Python 实验比较幂迭代的收敛速度和计算耗时。

## From links to rankings

Before random jumps are introduced, a link from a page with only two outgoing links carries half of that page’s score. Before random jumps are introduced, a link from a page with a hundred outgoing links carries only one hundredth. This dependence on the scores of other pages turns ranking into a fixed-point problem.

In the report’s column-vector convention, let $S$ be the column-stochastic link matrix after handling pages with no outgoing links. At each step, the surfer follows a link with probability $1-\alpha$ or jumps to a uniformly chosen page with probability $\alpha$.

$$
x_{k+1}=(1-\alpha)Sx_k+\frac{\alpha}{n}\mathbf{1},
\qquad \mathbf{1}^{\mathsf T}x_k=1.
$$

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
