# Claw LaTeX Beamer Template (Deutsch)

**Inhalt:** [Funktionen](#funktionen) · [Nutzung](#nutzung) · [Konfiguration](#konfiguration) · [Diagramme](#diagramme) · [Farben](#farben) · [Werkzeuge](#werkzeuge)  
**English:** [English version](README.md)

Claw ist ein klares, minimalistisches Theme für [LaTeX-Beamer](https://ctan.org/pkg/beamer)-Präsentationen. Es enthält eine vollständige Beispielpräsentation, ein abgestimmtes Farbsystem, typografische Voreinstellungen, semantische Textbefehle, TikZ-Grafikstile, yEd-Paletten und eine Inkscape-Quelldatei für das Farbschema.

<img src="examples/claw-overview.png" width="720" alt="Claw-LaTeX-Übersichtsfolie mit Textformatierung, Mathematik, einem Graphen und hervorgehobenem Code">

Das Theme liegt in [`beamer/`](beamer/), die gerenderten Beispiel-Folien in [`examples/`](examples/), die Diagramm-Paletten in [`yed/`](yed/) und das Farbschema in [`colors/`](colors/).

Das Template kann auch einfach in Online-LaTeX-Editoren wie [Overleaf](https://www.overleaf.com/) importiert werden: Projekt als ZIP-Archiv hochladen oder das Repository importieren und dort ohne lokale LaTeX-Installation kompilieren.

## Funktionen

| Funktion | Beschreibung |
| --- | --- |
| Modulares Theme | Kombiniertes Theme oder einzeln wählbare Farb-, Schrift-, Inner- und Outer-Themes |
| Minimalistische Titelseite | Zentrierter Titel, Autor, Datum sowie optionale Logos oder Hintergrund |
| Aufgeräumtes Folienlayout | Zentrierte Folientitel, keine Navigationssymbole, kompakte Fußzeile |
| Strukturierte Inhalte | Einheitliche, einfach erfassbare Struktur |
| Semantische Textformatierung | Befehle für Hervorhebungen, Warnungen, Markierungen, Begriffe und technische Begriffe |
| Textfarben und -größen | Benannte Textfarben sowie Standardstile und -größen |
| Code-Listings | Vorkonfigurierte Listings mit Zeilennummern und Syntaxfarben |
| Frame-Optionen | Unterstützung für `fragile`, `plain`, `squeeze` und `shrink` |
| Mathematik | Formeln, Gleichungen und Fußnoten |
| Blöcke | Normale, Beispiel- und Alert-Blöcke mit alternativen Farbvarianten |
| TikZ-Grafiken | Vordefinierte Knotenstile für Subjekt-Prädikat-Objekt-Diagramme |
| Farbreferenz im Anhang | Fertige Frames für alle Farbgruppen |
| Literaturverzeichnis | Bibliografie-Unterstützung mit eigenem Frame |
| Design-Assets | yEd-Paletten für Diagramme und eine Inkscape-Quelle für das Farbschema |

### Nutzung

Diese LaTeX-Vorlage wurde bereits für etliche wissenschaftliche Publikationen, Projektvorstellungen und Disputationen von Doktorarbeiten verwendet.

- [Relicensing Combined Datasets (ReCoDa) (Adrian Wilke, Arwa Bannoura, Axel-Cyrille Ngonga Ngomo)](https://de.slideshare.net/slideshow/relicensing-combined-datasets-recoda/242067548)
- [No Need to Be a Know-It-All: Fact Checking with Shallow Knowledge (Umair Qudus, Neha Pokharel, Michael Röder, Axel-Cyrille Ngonga Ngomo)](http://web.archive.org/web/20260808154539/https://papers.dice-research.org/2026/ESWC_shallknow/presentation/public.pdf)
- [ANTS: Abstractive Entity Summarization in Knowledge Graphs (Asep Fajar Firmansyah, Hamada M. Zahera, Mohamed Ahmed Sherif, Diego Moussallem, Axel-Cyrille Ngonga Ngomo)](http://web.archive.org/web/20260808154539/https://papers.dice-research.org/2025/ESWC_ANTS/presentation/presentation_public.pdf)
- [Evaluating Approximate Nearest Neighbour Search Systems on Knowledge Graph Embeddings (Gaurav Pandit, Michael Röder, Axel-Cyrille Ngonga Ngomo)](http://web.archive.org/web/20260808154539/https://papers.dice-research.org/2025/ESWC_ANN_Benchmark/presentation/presentation_public.pdf)
- [Explainable Benchmarking through the Lense of Concept Learning (Quannian Zhang, Michael Röder, Nikit Srivastava, N'Dah Jean Kouagou, Axel-Cyrille Ngonga Ngomo)](http://web.archive.org/web/20260808154539/https://papers.dice-research.org/2025/KCAP_Explainable-QA-Benchmarking/presentation/presentation_public.pdf)
- [Benchmarking Low-Resource Machine Translation Systems (Ana Alexandra Morim da Silva, Nikit Srivastava, Tatiana Moteu Ngoli, Michael Röder, Diego Moussallem, Axel-Cyrille Ngonga Ngomo)](http://web.archive.org/web/20260808154539/https://papers.dice-research.org/2024/ACL_LoResMT/presentation/public.pdf)
- [BLINK: Blank Node Matching Using Embeddings (Alexander Becker, Mohamed Ahmed Sherif, Axel-Cyrille Ngonga Ngomo)](http://web.archive.org/web/20260808154539/https://papers.dice-research.org/2024/ISWC_BLINK/Presentation/presentation_public.pdf)
- [ESLM: Improving Entity Summarization by Leveraging Language Models (Asep Fajar Firmansyah, Diego Mousallem, Axel-Cyrille Ngonga Ngomo)](http://web.archive.org/web/20260808154539/https://papers.dice-research.org/2024/ESWC_ESLM/presentation/presentation_public.pdf)
- [FaVEL: Fact Validation Ensemble Learning (Umair Qudus, Franck Lionel Tatkeu Pekarou, Ana Alexandra Morim da Silva, Michael Röder, Axel-Cyrille Ngonga Ngomo)](http://web.archive.org/web/20260808154539/https://papers.dice-research.org/2024/EKAW_FaVeL/presentation/public.pdf)
- [Explainable Integration of Knowledge Graphs using Large Language Models (Abdullah Fathi Ahmed, Asep Fajar Firmansyah, Mohamed Ahmed Sherif, Diego Mousallem, Axel-Cyrille Ngonga Ngomo)](http://web.archive.org/web/20260808154539/https://papers.dice-research.org/2023/NLDB_NMVLS/presentation/presentation_public.pdf)
- [HybridFC: A Hybrid Fact-Checking Approach for Knowledge Graphs (Umair Qudus, Michael Röder, Muhammad Saleem, Axel-Cyrille Ngonga Ngomo)](http://web.archive.org/web/20260808154539/https://papers.dice-research.org/2022/ISWC_HybridFC/HybridFC-A_Hybrid_Fact-Checking_Approach_for_Knowledge_Graphs_slides_public.pdf)
- [Applying Grammar-based Compression to RDF (Michael Röder, Philip Frerk, Felix Conrads, Axel-Cyrille Ngonga Ngomo)](http://web.archive.org/web/20260808154539/https://papers.dice-research.org/2021/ESWC2021_Compression/presentation/compression-presentation-public.pdf)
- [GATES: Using Graph Attention Networks for Entity Summarization (Asep Fajar Firmansyah, Diego Moussallem, Axel-Cyrille Ngonga Ngomo)](http://web.archive.org/web/20260808154539/https://papers.dice-research.org/2021/KCAP2021_GATES/presentation/presentation_public.pdf)
- [Using Compositional Embeddings for Fact Checking (Ana Alexandra Morim da Silva, Michael Röder, Axel-Cyrille Ngonga Ngomo)](http://web.archive.org/web/20260808154539/https://papers.dice-research.org/2021/ISWC2021_Esther/presentation/ESTHER_ISWC_2021_public.pdf)
- [Weitere Beispiele unter dice-research.org/publications](https://dice-research.org/publications/)

### Beispiel-Folien

Die 16 Beispiel-Folien sind in der englischen Version eingebettet und hier direkt verlinkt:

| Folie | Inhalt |
| --- | --- |
| [1](examples/claw-slide-01.png) | Titelseite ohne Kopf- und Fußzeile sowie ohne Hintergrund |
| [2](examples/claw-slide-02.png) | Motivation und Inhaltsverzeichnis nebeneinander |
| [3](examples/claw-slide-03.png) | Quick Start mit einem minimalen LaTeX-Beispiel |
| [4](examples/claw-slide-04.png) | Vordefinierte semantische Textstile |
| [5](examples/claw-slide-05.png) | Weitere Textbefehle, Farben und Schriftgrößen |
| [6](examples/claw-slide-06.png) | Code-Listings und Frame-Optionen |
| [7](examples/claw-slide-07.png) | Mathematik, Gleichungen und Fußnoten |
| [8](examples/claw-slide-08.png) | Blöcke in der Standardpalette |
| [9](examples/claw-slide-09.png) | Blöcke mit alternativen Farben aus `packages.tex` |
| [10](examples/claw-slide-10.png) | TikZ-Grafik mit den vordefinierten Knotenstilen |
| [11](examples/claw-slide-11.png) | Anhang: vordefinierte Basisfarben |
| [12](examples/claw-slide-12.png) | Anhang: vordefinierte Textfarben |
| [13](examples/claw-slide-13.png) | Anhang: vordefinierte Elementfarben |
| [14](examples/claw-slide-14.png) | Anhang: vordefinierte Light-Farben |
| [15](examples/claw-slide-15.png) | Anhang: vordefinierte Hintergrundfarben |
| [16](examples/claw-slide-16.png) | References-Frame mit Bibliografie-Einträgen |

### Minimale Übersichtsbeispiele

| Datei | Folien | Schwerpunkt |
| --- | --- | --- |
| [`claw-overview.tex`](examples/claw-overview.tex) | 1 | Text, Mathematik, Block, Graph und hervorgehobener Code |

Gerenderte Versionen: [PNG](examples/claw-overview.png) und [PDF](examples/claw-overview.pdf).

Kompilieren im Verzeichnis `examples/`:

```bash
pdflatex claw-overview.tex
```

## Konfiguration

### Schnellstart

Eine `.tex`-Datei anlegen, die Theme-Dateien und `packages.tex` daneben kopieren und kompilieren:

```latex
\documentclass{beamer}
\usetheme{claw}
\input{packages.tex}

\begin{document}
\begin{frame}{Hello World}
	Hello World
\end{frame}
\end{document}
```

Anstelle von `\usetheme{claw}` können die vier Komponenten `template/beamercolorthemeclaw`, `template/beamerfontthemeclaw`, `template/beamerinnerthemeclaw` und `template/beamerouterthemeclaw` einzeln mit `\usepackage{...}` geladen werden.

### Titelseite und Metadaten

Mögliche Optionen:

- `\title[short]{long}` – Kurztitel für die Fußzeile; Langtitel für Titelseite und PDF-Metadaten.
- `\subtitle{...}` – optionaler Untertitel.
- `\date{...}` – festes Datum, `\today` oder `\date[short]{Konferenzname, Jahr}`.
- `\author[short]{long}` – ein Autor; mehrere Autoren mit `\and` und `\inst{n}`.
- `\institute[short]{...}` – reiner Text, mehrere Institute oder Text mit `\includegraphics`-Logo.
- `\titlegraphic{...}` – ein Logo oder mehrere Logos getrennt durch `\hspace*{...}`.

Minimalbeispiel:

```latex
\title[Claw]{Claw LaTeX Beamer Template}
\author[A.~Wilke]{Adrian Wilke}
\date{\today}
```

### Hintergrund der Titelseite und Foliennummerierung

Mögliche Optionen:

- Titelseite ohne Hintergrund: `{\usebackgroundtemplate{}\frame[plain]{\titlepage}}`.
- Titelseite mit Hintergrund: `\usebackgroundtemplate` vor `\frame[plain]{\titlepage}` auf ein Bild setzen.
- Foliennummerierung beim zweiten Frame beginnen mit `\addtocounter{framenumber}{-1}`.

Minimalbeispiel:

```latex
{\usebackgroundtemplate{}
\frame[plain]{\titlepage}}
\addtocounter{framenumber}{-1}
```

### Hintergrundbild und Breite des Folientitels

Mögliche Optionen:

- `\graphicspath{{./images/}}` – Bildsuchpfad setzen.
- `\usebackgroundtemplate{\includegraphics[width=\paperwidth]{background}}` – optionales Hintergrundbild mit Logos.
- `\renewcommand{\frametitlewidth}{.8\textwidth}` – maximale Breite des Folientitels verringern; Standard ist `1.0\textwidth`.

Minimalbeispiel:

```latex
\graphicspath{{./images/}}
\renewcommand{\frametitlewidth}{.8\textwidth}
```

### Spezifische blaue Variante

Die zweite blaue Variante kann das Standardblau global ersetzen: `textblue` → `textbluespecific`, `elementblue` → `elementbluespecific`, `lightblue` → `lightbluespecific` und `backgroundblue` → `backgroundbluespecific` per `\colorlet`.

Minimalbeispiel:

```latex
\colorlet{textblue}{textbluespecific}
```

### Sprache, Kodierung und Hyperlinks

Mögliche Optionen:

- `inputenc` mit `utf8x` für die Eingabekodierung.
- `babel` mit `english` oder `german`.
- `hyperref` mit `colorlinks=true`, `linkcolor=footertext` und `urlcolor=urls`.
- `appendixnumberbeamer`, um die Foliennummerierung im Anhang neu zu starten.

Minimalbeispiel:

```latex
\usepackage[german]{babel}
\usepackage{hyperref}
\usepackage{appendixnumberbeamer}
```

### Schriften

| Paket | Zweck |
| --- | --- |
| `fontenc` mit `T1` | Standard-Schriftkodierung |
| `bera` | Serifenschrift |
| `nimbusmononarrow` | Nichtproportionale Schrift |
| `tgheros` | Sans-Serif-Fallback |
| `roboto` mit `sfdefault,condensed` | Standard-Sans-Serif-Schrift: Roboto Condensed |
| `fontspec` mit `Arial Narrow` | Optionale Alternative; benötigt XeTeX oder LuaTeX |

Minimalbeispiel:

```latex
\usepackage[sfdefault,condensed]{roboto}
```

### TikZ-Diagramme

Mögliche Optionen:

- Bibliotheken: `shapes`, `positioning`, `arrows.meta`, `arrows`.
- Stil `resource`: abgerundetes Rechteck mit `lightblue`-Füllung.
- Stil `literal`: Rechteck mit `lightgreen`-Füllung.
- Pfeilspitze `triangle 45`, dicke Grafiken und `\small`-Knotenschrift.

Minimalbeispiel:

```latex
\begin{tikzpicture}[node distance=1cm and 2cm]
	\node[resource] (subject) {Subject};
	\node[literal, right=of subject] (object) {Object};
	\draw[->] (subject) -- node[above]{Predicate} (object);
\end{tikzpicture}
```

### Code-Listings

Mögliche Optionen:

- Basisstil `\small\ttfamily`.
- Syntaxfarben: Schlüsselwörter `textblue`, Kommentare `textgray`, hervorgehobene Wörter `textpurple`.
- Zeilennummern links, `7pt` Abstand, graue Nummern in Scriptsize.
- Tabulatorbreite `2` und automatischer Zeilenumbruch.
- Lokale Anpassungen pro Frame oder Listing mit `\lstset{...}` und `\begin{lstlisting}[...]`; Frames mit Listings benötigen `fragile`.

Minimalbeispiel:

```latex
\lstset{language=TeX, numbers=none}
```

### Beamer-Layout

Mögliche Optionen:

- Navigationssymbole ausblenden mit `\setbeamertemplate{navigation symbols}{}`.
- Inhalt der Titelseite um `2\baselineskip` nach unten verschieben.
- Optionale alternative Fußzeile mit `\useoutertheme{infolines}`, leerer Kopfzeile und mittlerer Schriftstärke für den Folientitel.
- Optionale alternative Kopf- und Fußzeilenfarben mit `lightgray` für Primary-, Secondary- und Tertiary-Palette sowie den Folientitel.
- Inhaltsränder von 8 mm links und rechts, zentrierte Folientitel und Gesamtfolienzahl in der Fußzeile.

Minimalbeispiel:

```latex
\setbeamertemplate{navigation symbols}{}
\useoutertheme{infolines}
```

### Semantische Textbefehle

Textfarben:

| Befehl | Ergebnis |
| --- | --- |
| `\bluedark{...}` | Dunkelblauer Text |
| `\blue{...}` | Blauer Text |
| `\gray{...}` | Grauer Text |
| `\magenta{...}` | Magenta-farbener Text |
| `\orange{...}` | Orangefarbener Text |
| `\purple{...}` | Violetter Text |
| `\red{...}` | Roter Text |
| `\turquoise{...}` | Türkiser Text |
| `\green{...}` | Grüner Text |

Semantische Stile:

| Befehl | Ergebnis |
| --- | --- |
| `\alert{...}` | Fetter roter Warntext |
| `\emph{...}` | Blau hervorgehobener Text |
| `\good{...}` | Türkise positive Markierung |
| `\bad{...}` | Violette negative Markierung |
| `\heading{...}` | Fette Überschrift mit kleinem vertikalem Abstand |
| `\tech{...}` | Grauer nichtproportionaler technischer Begriff |
| `\term{...}` | Grauer kursiver Begriff oder Markenname |

`\alert` und `\emph` werden durch das Template neu definiert. Für das ursprüngliche LaTeX-Verhalten `\textbf`, `\textit` oder `\textcolor` verwenden.

### Optionale Block- und Highlight-Varianten

| Variante | Blockfarben | Highlight-Befehl |
| --- | --- | --- |
| Beispiel-Blöcke in Grün | `block title example` = `lightgreen`, `block body example` = `backgroundgreen` | `\good` → `\green` |
| Alert-Blöcke in Rot | `block title alerted` = `lightred`, `block body alerted` = `backgroundred` | `\bad` → `\red` |
| Alert-Blöcke in Magenta | `block title alerted` = `lightmagenta`, `block body alerted` = `backgroundmagenta` | `\bad` → `\magenta` |

Minimalbeispiel:

```latex
\setbeamercolor{block title example}{bg=lightgreen,fg=templatetext}
\setbeamercolor{block body example}{bg=backgroundgreen}
\renewcommand{\good}[1]{\green{#1}}
```

### Aufbau des Themes

| Datei | Zweck |
| --- | --- |
| `beamer/template/beamerthemeclaw.sty` | Kombiniertes Theme; lädt Farb-, Schrift-, Inner- und Outer-Theme |
| `beamer/template/beamercolorthemeclaw.sty` | Palettendefinitionen, Blockfarben, Item-Farben und Palettenfarben |
| `beamer/template/beamerfontthemeclaw.sty` | Schriften für Titel, Untertitel, Autor, Datum, Institut, Folientitel und Fußzeile |
| `beamer/template/beamerinnerthemeclaw.sty` | Markierungen im Inhaltsverzeichnis und in Aufzählungen sowie Bibliografie-Stil |
| `beamer/template/beamerouterthemeclaw.sty` | Zentrierter Folientitel, Titelbreite, Fußzeilenlayout, Inhaltsränder und Gesamtfolienzahl |

Einstellungen können mit `\setbeamercolor`, `\setbeamerfont`, `\setbeamertemplate` und `\renewcommand{\frametitlewidth}{...}` überschrieben werden.

### Lokale Einstellungen im Beispiel

- Links im Inhaltsverzeichnis in Blau via `\hypersetup{linkcolor=textblue}`.
- Violette Beschriftungen in Description-Listen via `\setbeamercolor{local structure}{fg=textpurple}`.
- TeX-Listings mit Escaping für Inline-LaTeX-Befehle (`language=TeX`, `escapechar=\@`, Keyword- und Emphasis-Farben, keine Zeilennummern).
- Anhang via `\appendix`; Literaturverzeichnis via `\nocite{*}`, `ieeetr` und `bibliography.bib`.

Minimalbeispiel:

```latex
\hypersetup{linkcolor=textblue}
\setbeamercolor{local structure}{fg=textpurple}
```

## Diagramme

Das Verzeichnis [`yed/`](yed/) enthält Paletten und ein Beispiel für den [yEd Graph Editor](https://www.yworks.com/products/yed):

| Datei | Inhalt |
| --- | --- |
| [`yed/claw-palette.yed.graphml`](yed/claw-palette.yed.graphml) | Vollständige Farbpalette |
| [`yed/claw-palette-base.yed.graphml`](yed/claw-palette-base.yed.graphml) | Basisfarben |
| [`yed/claw-palette-text.yed.graphml`](yed/claw-palette-text.yed.graphml) | Textfarben |
| [`yed/example.png`](yed/example.png) | Übersicht der Paletten und Grafikstile |

### Palettenübersicht

<img src="yed/example.png" width="720" alt="Übersicht der yEd-Farbpaletten und Knotenstile">

Die Paletten verwenden die Schrift **Roboto Condensed**. Sie ist bei [Google Fonts](https://fonts.google.com/specimen/Roboto+Condensed) oder auf [GitHub](https://github.com/googlefonts/roboto) erhältlich.

### Paletten in yEd hinzufügen

1. **Edit → Manage Palette…** öffnen.
2. Auf **Import Section…** klicken.
3. Eine der Dateien `*.yed.graphml` auswählen.

### Grafik verschönern

1. **Tools → Fit Node to Label** öffnen.
2. **Horizontal Space** auf `10` setzen.
3. **Vertical Space** auf `4` setzen.
4. Die Anordnung über das Menü **Layout** verfeinern.

### Diagramm exportieren

1. **File → Export…** öffnen.
2. SVG, PDF, PNG oder ein anderes Format wählen.
3. **Margin** auf `3` setzen (mindestens `1`).
4. **Scaling Factor** auf `0.8` setzen, um 16-pt-Text zu erhalten (`20 pt × 0.8 = 16 pt`).

Die TikZ-Knotenstile in `packages.tex` verwenden dieselbe Palette. Dadurch lassen sich Diagramme aus yEd und direkt in LaTeX erzeugte Diagramme in einer Präsentation kombinieren.

## Farben

Das Farbschema ist in mehreren Formaten verfügbar:

| Datei | Zweck |
| --- | --- |
| [`colors/claw-colors.svg`](colors/claw-colors.svg) | Visuelle Übersicht der Palette |
| [`colors/claw-colors.inkscape.svg`](colors/claw-colors.inkscape.svg) | Inkscape-Arbeitsdatei |
| [`colors/claw-colors.yed.graphml`](colors/claw-colors.yed.graphml) | yEd-Palette für das Farbschema |
| `beamer/template/beamercolorthemeclaw.sty` | Verbindliche LaTeX-Farbdefinitionen |

### Farbübersicht

![Claw-Farbschema](colors/claw-colors.svg)

Die folgenden Tabellen listen die Produktionspalette aus `beamercolorthemeclaw.sty`. Experimentelle und temporäre Entwicklungsfarben aus den Arbeitsdateien werden bewusst weggelassen. Die yEd-Paletten enthalten dieselben Farben als Farbfelder; die Hex-Werte unten sind die verbindlichen Werte für LaTeX.

### Basisfarben

| Name | Hex |
| --- | --- |
| `primarybluedark` | `#00205b` |
| `primarybluelight` | `#18b0e2` |
| `primarygraylight` | `#c7c9c7` |
| `primarygraydark` | `#555555` |
| `secondarymagenta` | `#d73367` |
| `secondaryblue` | `#007eb9` |
| `secondarygreen` | `#a4c424` |
| `secondaryorange` | `#f29512` |
| `secondarypurple` | `#a93983` |
| `activeyellow` | `#ffc600` |
| `activered` | `#c63527` |
| `activeturquoise` | `#009b77` |
| `activegreen` | `#84bd00` |
| `specificblue` | `#3a78b8` |

### Textfarben

| Name | Hex |
| --- | --- |
| `textbluedark` | `#00205b` |
| `textgray` | `#555555` |
| `textmagenta` | `#d73367` |
| `textblue` | `#007eb9` |
| `textorange` | `#dc8100` |
| `textpurple` | `#a93983` |
| `textred` | `#c63527` |
| `textturquoise` | `#009b77` |
| `textgreen` | `#5e8400` |
| `textbluespecific` | `#0e5fae` |

### Elementfarben

| Name | Hex |
| --- | --- |
| `elementgray` | `#c7c9c7` |
| `elementmagenta` | `#e95b88` |
| `elementblue` | `#7bbddc` |
| `elementorange` | `#f3ab45` |
| `elementpurple` | `#d971b6` |
| `elementyellow` | `#f7d03f` |
| `elementred` | `#e97369` |
| `elementturquoise` | `#94daca` |
| `elementgreen` | `#aad34b` |
| `elementbluespecific` | `#7babdc` |

### Light-Farben

| Name | Hex |
| --- | --- |
| `lightgray` | `#dbdcdb` |
| `lightmagenta` | `#f194b2` |
| `lightblue` | `#a9d4e8` |
| `lightorange` | `#f7c886` |
| `lightpurple` | `#e6a3d0` |
| `lightyellow` | `#fae082` |
| `lightred` | `#f1a49d` |
| `lightturquoise` | `#b9e7dc` |
| `lightgreen` | `#c8e28a` |
| `lightbluespecific` | `#a9c9e8` |

### Hintergrundfarben

| Name | Hex |
| --- | --- |
| `backgroundgray` | `#f4f4f4` |
| `backgroundmagenta` | `#fbdee7` |
| `backgroundblue` | `#e5f2f8` |
| `backgroundorange` | `#fdeeda` |
| `backgroundpurple` | `#f7e3f0` |
| `backgroundyellow` | `#fdf6d9` |
| `backgroundred` | `#fbe3e1` |
| `backgroundturquoise` | `#eaf8f4` |
| `backgroundgreen` | `#eef6db` |
| `backgroundbluespecific` | `#e5eff8` |

## Werkzeuge

Template und Design-Assets wurden mit diesen Werkzeugen erstellt:

- [TeX Live](https://www.tug.org/texlive/) – Open-Source-LaTeX-Distribution. [MiKTeX](https://miktex.org/) ist eine Alternative.
- [Inkscape](https://inkscape.org/) – Open-Source-Vektorgrafikprogramm für die Farbschema-Quelldatei.
- [yEd Graph Editor](https://www.yworks.com/products/yed) – kostenloser Graphen-Editor für die Diagramm-Paletten.
- [Roboto Condensed](https://fonts.google.com/specimen/Roboto+Condensed) – Schrift für Theme und yEd-Paletten (Apache License 2.0).

---

Dieses Info-Datei wurde erstellt von Adrian am 14.12.2026 mit OpenCode und DeepSeek V4.1 Flash Free.
