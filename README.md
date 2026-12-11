# Akalanka Chandralal — academic website

The six `.qmd` files are the editable pages. `notes.qmd` contains the example of inline math, a displayed equation, and a numbered proposition. The example is labeled as such.

## Preview and render

Install the free [Quarto CLI](https://quarto.org/docs/get-started/). Run the following commands from this directory.

```sh
quarto preview
quarto render
```

The project renders to `docs/`. The generated equations use MathML. The Contact page embeds the hosted Tally form and links to it directly. The CV uses its existing public URL.

## Publish on GitHub Pages

1. Create a public repository named `YOUR-USERNAME.github.io` in your own GitHub account.
2. Upload this project's contents, including the built `docs/` folder, to the repository's `main` branch.
3. In **Settings → Pages**, select **Deploy from a branch** and set the source to **main** and **/docs**.
4. Edit the `.qmd` files and render the project again before committing later updates. Keep the `.nojekyll` file in the project root so Quarto can copy it into `docs/`.

[Quarto's GitHub Pages guide](https://quarto.org/docs/publishing/github-pages.html) explains this publishing method.

