# Open Lab Cosmology

Three Quarto slides for the undergraduate Open Lab, covering our research questions, how we test cosmological models, and examples of student projects.

## Preview the slides

With [uv](https://docs.astral.sh/uv/) installed, run these commands from a terminal:

```sh
git clone https://github.com/blhuillier/OpenLabCosmology.git
cd OpenLabCosmology
uv run --locked quarto preview index.qmd
```

The first run creates a local `.venv` and downloads Python 3.12 and Quarto as needed. Use `uv run --locked quarto render index.qmd` to regenerate the standalone HTML.

To view the saved slides offline, open `index.html` in a browser. Use the arrow keys to change slides. Edit the slide text and speaker notes in `index.qmd` and the theme in `slides.css`.
