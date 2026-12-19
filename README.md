# Classic resume

A single-column, ATS-friendly resume in the Harvard classic style.

## Build

```sh
tectonic resume.tex
```

This writes `resume.pdf`. [Tectonic](https://tectonic-typesetting.github.io) downloads the fonts and packages on the first run.

## Tailor for each job

Change `\targettitle` near the top of `resume.tex` to the title of the job you apply for.

## Private contact details

The build reads `contact.tex` if it exists. Git ignores this file, so the phone number stays out of the repo. Example content:

```tex
\href{tel:+910000000000}{+91 00000 00000} \textbar{}
```
