<img src="public/favicon.svg" width="72" alt="">

# Workshop-Generator

**Deutsch** · [English](README.en.md)

Ein Generator für agile Workshops. Du wählst Format, Dauer, Teilnehmerzahl, Setting und Beginn und bekommst eine moderierbare Agenda mit Uhrzeiten, Pausen, Methoden, Ablaufschritten, Skizzen und Materialliste.

Alles läuft im Browser in einer einzigen HTML-Datei. Es gibt kein Backend, kein Tracking und keine externen Abhängigkeiten.

## Funktionen

- **8 Formate:** Retrospektive, Team-Kickoff, Produktvision & Ziele, Story Mapping & Refinement, Ideenfindung, Team-Vereinbarungen, Konfliktklärung, PI Planning
- **Dauer:** 45 Minuten bis 8 Stunden. Die Zeit wird automatisch auf die Phasen verteilt, mit Pausen, Mittagspause, Energizern und Puffer.
- **Methodenbibliothek** aus Retrospektiven, Liberating Structures, Management 3.0, Design Thinking, Mediation und SAFe. Es werden nur Methoden vorgeschlagen, die zu Gruppengröße (2–150 Personen) und Setting (vor Ort, remote, hybrid) passen.
- **Skizze zu jeder Methode:** Board, Flipchart oder Raumaufstellung als SVG, auch im Dunkelmodus.
- **Einzelne Blöcke tauschen** mit „Andere Methode“, ohne dass sich die Zeitplanung verschiebt.
- **Material und Moderationstipps** passend zu Format, Gruppe und Setting.
- **Export als Markdown** für Wiki, Einladung oder Ticket.
- Eingaben werden lokal im Browser gespeichert (`localStorage`).

## Lokal nutzen

`public/index.html` im Browser öffnen. Fertig.

## Veröffentlichung

Die Pipeline in `.gitlab-ci.yml` veröffentlicht den Ordner `public/` bei jedem Push auf den Standard-Branch über GitLab Pages. Eine eigene Domain lässt sich unter **Deploy → Pages** eintragen.

## Aufbau

```
public/
  index.html     Generator (HTML, CSS, JavaScript und Methodendaten)
  favicon.svg    Icon
.gitlab-ci.yml   GitLab-Pages-Deployment
LICENSE          CC BY 4.0
README.en.md     English README
```

Methoden stehen im Array `RAW`, Formate in `F`, die Skizzen-Zuordnung in `V` – jeweils in `public/index.html`. Eine neue Methode braucht einen Eintrag in `RAW` (Name, Phasen, Min-/Max-Dauer, Gruppengröße, Setting, Beschreibung, Schritte, Material, Remote-Tipp) und optional einen in `V`.

## Design

Farben, Schrift und Regenbogenbalken folgen dem Erscheinungsbild von [crisisindata.org](https://crisisindata.org).

## Lizenz

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.de) – © 2026 Torsten Albrecht. Nutzung, Weitergabe und Bearbeitung sind erlaubt, auch kommerziell, solange der Name genannt und auf die Lizenz verwiesen wird. Details in [`LICENSE`](LICENSE).
