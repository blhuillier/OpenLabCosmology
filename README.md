# Open Lab Cosmology

Two Quarto slides for the undergraduate Open Lab. The first presents our research questions and the second shows how we use simulations and observations to test cosmological models.

## Render the slides

With Quarto and uv installed, run:

```sh
uv venv --python 3.12
quarto render index.qmd
```

Open `index.html` in a browser. The HTML includes everything needed for offline presenting. Use the arrow keys to change slides and press **S** for speaker view. The deck does not require Python packages. Edit the slide text and speaker notes in `index.qmd` and the theme in `slides.css`.
