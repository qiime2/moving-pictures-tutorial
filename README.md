# The Moving Pictures Tutorial source

[![Copier](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/copier-org/copier/master/img/badge/badge-grayscale-inverted-border-orange.json)](https://github.com/copier-org/copier)

To build this documentation locally for development purposes, first create your development environment.

```
cd moving_pictures_tutorial
conda env create -n moving-pictures-tutorial --file environment-files/readthedocs.yml
conda activate moving-pictures-tutorial
q2doc refresh-cache
```

Then, use one or more of the following make commands.

Build the book, but don't format or run commands:

```
make fast-preview
```

Build the book, and format but don't run commands:

```
make preview
```

Build the book, formatting and running commands:

```
make html
```

`make html` also runs `add_plausible.py` on the build output, before the data are copied in: it adds the snippet for the Plausible site `moving-pictures-tutorial.readthedocs.io` at https://stats.rachis.org to every page, because the book theme's `analytics_plausible` option can't add the inline `plausible.init()` call that the tracker needs.
The tracker ignores visits from `localhost`, so local builds record nothing; remove the script and its line in the `Makefile` once the theme can add the snippet itself.
