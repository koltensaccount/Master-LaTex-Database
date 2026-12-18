# Master LaTeX Database

Master LaTeX Database is a LaTeX starter kit for notes, homework, lecture and discussion handouts, and lab reports.

This repository stores source files only. The `.gitignore` file excludes PDFs, logs, `.aux` files, and `latexmk` output folders.

## What is inside

```text
tex/
  core/       shared packages, colors, macros, and TikZ helpers
  styles/     document styles for notes, homework, and reports
  system/     wrappers that make project files compile on their own
  modules/    adapters for embedding project files in the textbook

projects/
  homework/     homework template
  lecture/      lecture notes example
  discussion/   discussion notes example
  reports/      lab report template
  textbook/src/ longer notes and textbook example
```

## Build

Install a TeX distribution with XeLaTeX and `latexmk`. Run `latexmk` inside the project directory you want to compile:

```sh
cd projects/homework
latexmk -xelatex homework_template.tex
```

```sh
cd projects/lecture
latexmk -xelatex lecture-example.tex
```

```sh
cd projects/discussion
latexmk -xelatex discussion-example.tex
```

```sh
cd projects/reports
latexmk -xelatex Master_Lab_Report_Template.tex
```

To build the textbook into its separate output directory, pass `-outdir=../output`:

```sh
cd projects/textbook/src
latexmk -xelatex -outdir=../output main.tex
```

## Clean

The `.gitignore` file excludes most generated build files. To delete generated files from a working directory, run:

```sh
latexmk -C
```

If `latexmk` created a per-file output folder, remove that folder as well. For example, delete the homework template output folder with this command:

```sh
rm -rf projects/homework/homework_template
```

## Editing the shared style

- Edit `tex/core/colors.tex` to change colors.
- Edit `tex/core/base.tex` to change shared macros.
- Edit `tex/styles/notes.tex` to change the notes and textbook layout.
- Edit `tex/styles/homework.tex` to change the homework layout.
- Edit `tex/styles/report/lab-report-template.sty` to change the lab report layout.

Put reusable commands in `tex/core/` or `tex/styles/`. Keep class-specific content in `projects/`.

Read `docs/quickstart.md` for more build details.
