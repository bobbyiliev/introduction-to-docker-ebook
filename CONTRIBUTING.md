# Contributing

Thank you for helping to improve this book.

## Pull requests

To suggest a change, open a pull request. If you have not done that before, [this tutorial](https://www.digitalocean.com/community/tutorials/how-to-create-a-pull-request-on-github) shows how.

The English chapters are the Markdown files in [`ebook/en/content`](ebook/en/content). They are built into a PDF and an EPUB in the order of their file names. The other folders in `ebook/` hold community translations of earlier editions.

Every pull request builds the eBook, so you can see if a change breaks the build before it is merged.

## Writing chapters

- Run every command on a current Docker Engine and paste the real output in a `text` block right after it.
- Give every code block a language: `bash` for commands (without a `$` prompt), `text` for output, and `dockerfile`, `yaml` or `json` for files.
- Use specific image tags such as `postgres:19`, not `latest`.
- Write in plain English with short sentences, so readers whose first language is not English can follow. Avoid emoji.

## Building the eBook

The eBook is built with [Ibis Next](https://github.com/Hi-Folks/ibis-next). See the [Build the eBook](README.md#build-the-ebook) section of the README for the steps.

## Issues

If you find a mistake or have an idea for the book but do not want to change it yourself, open an issue. Pick the template that fits: bug report, feature request or help request.
