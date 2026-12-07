# androidportnative.github.io

This repository only holds the GitHub Pages deploy workflow.

The site is not built from the files in this repository. On every push to
`main`, `.github/workflows/pages.yml` downloads a prebuilt site archive,
unpacks it and publishes it with GitHub Pages.
