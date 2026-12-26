<img src="public/favicon.svg" width="72" alt="">

# Workshop Generator

**English** · [Deutsch](README.de.md)

A generator for agile workshops. Pick a format, duration, number of participants, setting and start time, and you get a ready-to-facilitate agenda with times, breaks, methods, step-by-step instructions, sketches and a materials list.

Everything runs in the browser from a single HTML file. No backend, no tracking, no external dependencies.

> The user interface and method descriptions are in German.

## Features

- **8 formats:** retrospective, team kickoff, product vision & goals, story mapping & refinement, ideation, team agreements, conflict resolution, PI Planning
- **Duration:** 45 minutes to 8 hours. Time is distributed across the phases automatically, including breaks, a lunch break, energizers and buffer time.
- **Method library** drawing on retrospectives, Liberating Structures, Management 3.0, design thinking, mediation and SAFe. Only methods that fit the group size (2–150 people) and setting (on-site, remote, hybrid) are suggested.
- **A sketch for every method:** board, flipchart or room layout as SVG, in light and dark mode.
- **Swap individual blocks** with “Andere Methode” (other method) without changing the schedule.
- **Materials and facilitation tips** matched to format, group and setting.
- **Export as Markdown** for a wiki, an invitation or a ticket.
- Inputs are stored locally in the browser (`localStorage`).

## Use locally

Open `public/index.html` in a browser. That's it.

## Deployment

The pipeline in `.gitlab-ci.yml` publishes the `public/` folder via GitLab Pages on every push to the default branch. A custom domain can be added under **Deploy → Pages**.

## Structure

```
public/
  index.html     generator (HTML, CSS, JavaScript and method data)
  favicon.svg    icon
.gitlab-ci.yml   GitLab Pages deployment
LICENSE          CC BY 4.0
README.de.md     German README
```

Methods live in the `RAW` array, formats in `F` and the sketch mapping in `V`, all in `public/index.html`. A new method needs an entry in `RAW` (name, phases, min/max duration, group size, setting, description, steps, materials, remote tip) and optionally one in `V`.

## Design

Colours, typography and the rainbow bar follow the look of [crisisindata.org](https://crisisindata.org).

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) – © 2026 Torsten Albrecht. You may use, share and adapt this work, including commercially, as long as you give credit and link to the license. See [`LICENSE`](LICENSE) for details.
