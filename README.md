# Dynamic Programming with Python

> [!IMPORTANT]
> **Published from [QuantEcon/lectures](https://github.com/QuantEcon/lectures) since 8 December 2026.** QuantEcon's lecture repository builds this series and makes each of its releases here, and this repository serves the site from those releases (see [Publishing](#publishing)), at the series' own address, https://dynamic-programming.quantecon.org (from 8 December 2026; the earlier address, https://quantecon.github.io/lecture-dp/, forwards to it). This repository keeps the series' history, with its files frozen as they were at the move.
>
> **Where to send changes.** Every lecture in this series is a copy of one in another QuantEcon series: [lecture-python.myst](https://github.com/QuantEcon/lecture-python.myst), [lecture-python-advanced.myst](https://github.com/QuantEcon/lecture-python-advanced.myst) or [lecture-python-intro](https://github.com/QuantEcon/lecture-python-intro). A correction to a lecture is made there, and reaches this site through QuantEcon/lectures: please open its pull request in that series. A change to this series' table of contents, configuration or home page goes to [QuantEcon/lectures](https://github.com/QuantEcon/lectures). This repository no longer takes pull requests. To report a problem, open an issue here or in the series the lecture comes from.

This website presents a set of lectures on dynamic programming.

## Lectures

The lectures cover core dynamic programming concepts and techniques, including:

- Shortest path problems
- Job search models
- Optimal savings and consumption
- Income fluctuation problems
- Linear-Quadratic control theory
- Advanced topics in dynamic programming

## Jupyter notebooks

Jupyter notebook versions of each lecture are available for download
via the website.

## Publishing

Since the move, each release here is made by QuantEcon/lectures'
`publish.yml`, tagged `publish-YYYY-MM-DD`, and holds the built site;
the releases before it, up to `publish-2026dec04`, were built here.
[`deploy-release.yml`](.github/workflows/deploy-release.yml) deploys a
release to GitHub Pages and copies its notebooks to
[QuantEcon/lecture-dp.notebooks](https://github.com/QuantEcon/lecture-dp.notebooks).
To put an earlier release back, dispatch that workflow with the release's
tag:

```sh
gh workflow run deploy-release.yml --repo QuantEcon/lecture-dp -f tag=publish-YYYY-MM-DD
```

## Contributions

To comment on the lectures please add to or open an issue in the issue tracker (see above).

We welcome pull requests, in the series each lecture comes from (see the note at the top).

Please read the [QuantEcon style guide](https://manual.quantecon.org/intro.html) first, so that you can match our style.
