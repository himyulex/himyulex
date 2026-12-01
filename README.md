# Hi, I'm himyulex

Python developer based in Nigeria. I build small, practical tools and I'm
working towards code-review and AI-training work.

I use AI coding assistants as part of my workflow, then read, run and debug
what they produce before I publish it.

---

### What I've built

**[mdcheck](https://github.com/himyulex/mdcheck)** - an offline Markdown linter
and command line tool. It reports broken relative links, missing heading
anchors, duplicate headings and images without alt text, with text or JSON
output and exit codes for CI use. Pure Python, no dependencies, with a pytest
suite and a GitHub Actions workflow that tests Python 3.10 to 3.13.

```bash
pip install git+https://github.com/himyulex/mdcheck
mdcheck README.md docs/
```

**[news-image-20261124](https://github.com/himyulex/news-image-20261124)** - a Python
script that renders a dense, newspaper-style "world in one day" summary into a
single 1600x900 PNG: 35 dated stories across 9 regions, colour-coded columns,
automatic text wrapping and font fallback. Built with Pillow.

```bash
git clone https://github.com/himyulex/news-image-20261124
cd news-image-20261124 && python3 main.py
```

### Tools

`Python` · `Pillow` · `Git` · `GitHub`

### Currently learning

Testing and CI for small Python projects, and reading code to find where it
breaks, not just where it works.

### Get in touch

Open to freelance work and AI-training / code-review engagements.
Reach me by opening an issue on any of my repos.
