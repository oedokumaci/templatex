# Templatex

<div align="center">

This is a LaTeX project template to kick start your research paper or document projects with a standardized structure and tools.

[![Checked with mypy](https://www.mypy-lang.org/static/mypy_badge.svg)](https://mypy-lang.org/)
[![Code style: black](https://img.shields.io/badge/code%20style-black-000000.svg)](https://github.com/psf/black)
[![pdm-managed](https://img.shields.io/badge/pdm-managed-blueviolet)](https://pdm.fming.dev)
![pre-commit](https://img.shields.io/badge/pre--commit-enabled-brightgreen?logo=pre-commit&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

</div>

# Getting Started

1. Install [Python](https://www.python.org/downloads/) >=3.11 in your local machine.
2. Click on the `Use this template` button [at this page](https://github.com/oedokumaci/templatex) to create a new repository from this template (you must be logged in to GitHub to see the button).
3. Name your repository and click `Create repository from template`. If the repository name is more than one word, make sure to use -hyphens- instead of spaces or underscores.
4. Git clone the repository to your local machine.
5. Cd into the repository directory.
6. There is a Makefile in the project directory, run `make setup` to setup the project. You can run `make help` to see the available commands as below. The Makefile is also used in the CI/CD pipeline.
7. Install a TeX distribution with `latexmk` and `pdflatex`, then run `make run` to build `src/main.pdf`.
8. Remember to edit this README file to reflect your project details.
