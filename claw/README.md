# Claw LaTeX Beamer Template

**Contents:** [Features](#features) · [Usage](#usage) · [Configuration](#configuration) · [Diagrams](#diagrams) · [Colors](#colors) · [Tools](#tools)  
**Deutsch:** [Deutsche Version](README.de.md)

Claw is a clean, minimalist theme for [LaTeX Beamer](https://ctan.org/pkg/beamer) presentations. It ships with a complete example presentation, a coordinated color system, typographic presets, semantic text commands, TikZ graph styles, yEd palettes, and an Inkscape color-scheme source.

<img src="examples/claw-overview.png" width="720" alt="Claw LaTeX overview slide with text formatting, math, a graph, and highlighted code">

The theme lives in [`beamer/`](beamer/), the rendered example slides are in [`examples/`](examples/), the diagram palettes are in [`yed/`](yed/), and the color scheme is in [`colors/`](colors/).

The template can also be imported into online LaTeX editors such as [Overleaf](https://www.overleaf.com/): upload the project as a ZIP archive or import the repository, and compile there without a local LaTeX installation.

## Features

| Feature | Description |
| --- | --- |
| Modular theme | Combined theme or individually selectable color, font, inner, and outer themes |
| Minimal title page | Centered title, author, date, and optional logos or background |
| Clean slide layout | Centered frame titles, no navigation symbols, compact footer |
| Structured content | Consistent, easy-to-scan structure |
| Semantic text formatting | Commands for emphasis, alerts, highlights, terms, and technical terms |
| Text colors and sizes | Named text colors plus standard styles and sizes |
| Code listings | Preconfigured listings with line numbers and syntax colors |
| Frame options | Support for `fragile`, `plain`, `squeeze`, and `shrink` |
| Mathematics | Formulas, equations, and footnotes |
| Blocks | Normal, example, and alert blocks with alternative color variants |
| TikZ graphs | Predefined node styles for subject–predicate–object diagrams |
| Appendix color reference | Ready-made frames for all color groups |
| References | Bibliography support with a dedicated frame |
| Design assets | yEd palettes for diagrams and an Inkscape source for the color scheme |

### Usage

This LaTeX template has already been used for numerous scientific publications, project presentations, and doctoral disputations.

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
- [More examples at dice-research.org/publications](https://dice-research.org/publications/)

### Example slides

#### Title page

<img src="examples/claw-slide-01.png" width="640" alt="Title page with centered title, author, and date">

#### Motivation and contents

<img src="examples/claw-slide-02.png" width="640" alt="Motivation text and table of contents in two columns">

#### Quick start

<img src="examples/claw-slide-03.png" width="640" alt="Quick start instructions and a minimal LaTeX listing">

#### Predefined text styles

<img src="examples/claw-slide-04.png" width="640" alt="Predefined text styles such as emphasis, alert, links, terms, and technical terms">

#### Additional text commands

<img src="examples/claw-slide-05.png" width="640" alt="Additional text commands for styles, font families, colors, and sizes">

#### Code listings and frame arguments

<img src="examples/claw-slide-06.png" width="640" alt="Code listings and frame arguments fragile, plain, squeeze, and shrink">

#### Mathematics and miscellaneous

<img src="examples/claw-slide-07.png" width="640" alt="Mathematics example with a footnote and an equation">

#### Blocks with default colors

<img src="examples/claw-slide-08.png" width="640" alt="Normal, example, and alert blocks in blue, turquoise, and purple">

#### Blocks with alternative colors

<img src="examples/claw-slide-09.png" width="640" alt="The same blocks in orange, green, and red alternative colors">

#### Graphs

<img src="examples/claw-slide-10.png" width="640" alt="TikZ graph with a subject, predicate, and object node">

#### Appendix: base colors

<img src="examples/claw-slide-11.png" width="640" alt="Appendix listing the predefined base colors">

#### Appendix: text colors

<img src="examples/claw-slide-12.png" width="640" alt="Appendix listing the predefined text colors">

#### Appendix: element colors

<img src="examples/claw-slide-13.png" width="640" alt="Appendix listing the predefined element colors">

#### Appendix: light colors

<img src="examples/claw-slide-14.png" width="640" alt="Appendix listing the predefined light colors">

#### Appendix: background colors

<img src="examples/claw-slide-15.png" width="640" alt="Appendix listing the predefined background colors">

#### References

<img src="examples/claw-slide-16.png" width="640" alt="References frame with bibliography entries">

### Minimal overview examples

| File | Slides | Focus |
| --- | --- | --- |
| [`claw-overview.tex`](examples/claw-overview.tex) | 1 | Text, math, block, graph, and highlighted code |

Rendered versions: [PNG](examples/claw-overview.png) and [PDF](examples/claw-overview.pdf).

Compile from the `examples/` directory:

```bash
pdflatex claw-overview.tex
```

## Configuration

### Quick start

Create a `.tex` file, copy the theme files and `packages.tex` next to it, and compile:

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

Instead of `\usetheme{claw}`, the four component files `template/beamercolorthemeclaw`, `template/beamerfontthemeclaw`, `template/beamerinnerthemeclaw`, and `template/beamerouterthemeclaw` can be loaded individually with `\usepackage{...}`.

### Title page and metadata

Available options:

- `\title[short]{long}` – short title for the footer; long title for the title page and PDF metadata.
- `\subtitle{...}` – optional subtitle.
- `\date{...}` – fixed date, `\today`, or `\date[short]{Conference name, year}`.
- `\author[short]{long}` – one author; multiple authors with `\and` and `\inst{n}`.
- `\institute[short]{...}` – plain text, multiple institutes, or text with `\includegraphics` logo.
- `\titlegraphic{...}` – one logo or multiple logos separated by `\hspace*{...}`.

Minimal example:

```latex
\title[Claw]{Claw LaTeX Beamer Template}
\author[A.~Wilke]{Adrian Wilke}
\date{\today}
```

### Title page background and frame numbering

Available options:

- Title page without background: `{\usebackgroundtemplate{}\frame[plain]{\titlepage}}`.
- Title page with background: set `\usebackgroundtemplate` to an image before `\frame[plain]{\titlepage}`.
- Start frame numbering at the second frame with `\addtocounter{framenumber}{-1}`.

Minimal example:

```latex
{\usebackgroundtemplate{}
\frame[plain]{\titlepage}}
\addtocounter{framenumber}{-1}
```

### Background image and frame title width

Available options:

- `\graphicspath{{./images/}}` – set the image search path.
- `\usebackgroundtemplate{\includegraphics[width=\paperwidth]{background}}` – optional background image with logos.
- `\renewcommand{\frametitlewidth}{.8\textwidth}` – reduce the maximum frame title width; default is `1.0\textwidth`.

Minimal example:

```latex
\graphicspath{{./images/}}
\renewcommand{\frametitlewidth}{.8\textwidth}
```

### Specific blue variant

The second blue variant can replace the default blue globally: `textblue` → `textbluespecific`, `elementblue` → `elementbluespecific`, `lightblue` → `lightbluespecific`, and `backgroundblue` → `backgroundbluespecific` via `\colorlet`.

Minimal example:

```latex
\colorlet{textblue}{textbluespecific}
```

### Language, encoding, and hyperlinks

Available options:

- `inputenc` with `utf8x` for input encoding.
- `babel` with `english` or `german`.
- `hyperref` with `colorlinks=true`, `linkcolor=footertext`, and `urlcolor=urls`.
- `appendixnumberbeamer` to restart frame numbering in the appendix.

Minimal example:

```latex
\usepackage[english]{babel}
\usepackage{hyperref}
\usepackage{appendixnumberbeamer}
```

### Fonts

| Package | Purpose |
| --- | --- |
| `fontenc` with `T1` | Standard font encoding |
| `bera` | Serif font |
| `nimbusmononarrow` | Monospaced font |
| `tgheros` | Sans-serif fallback |
| `roboto` with `sfdefault,condensed` | Default sans-serif font: Roboto Condensed |
| `fontspec` with `Arial Narrow` | Optional alternative; requires XeTeX or LuaTeX |

Minimal example:

```latex
\usepackage[sfdefault,condensed]{roboto}
```

### TikZ diagrams

Available options:

- Libraries: `shapes`, `positioning`, `arrows.meta`, `arrows`.
- `resource` style: rounded rectangle with `lightblue` fill.
- `literal` style: rectangle with `lightgreen` fill.
- Arrow tip `triangle 45`, thick pictures, and `\small` node font.

Minimal example:

```latex
\begin{tikzpicture}[node distance=1cm and 2cm]
	\node[resource] (subject) {Subject};
	\node[literal, right=of subject] (object) {Object};
	\draw[->] (subject) -- node[above]{Predicate} (object);
\end{tikzpicture}
```

### Code listings

Available options:

- Base style `\small\ttfamily`.
- Syntax colors: keywords `textblue`, comments `textgray`, emphasized words `textpurple`.
- Line numbers on the left, `7pt` separation, scriptsize gray numbers.
- Tab size `2` and automatic line breaking.
- Per-frame or per-listing overrides with `\lstset{...}` and `\begin{lstlisting}[...]`; frames with listings need `fragile`.

Minimal example:

```latex
\lstset{language=TeX, numbers=none}
```

### Beamer layout

Available options:

- Hide navigation symbols with `\setbeamertemplate{navigation symbols}{}`.
- Shift title page contents down by `2\baselineskip`.
- Optional alternative footer with `\useoutertheme{infolines}`, an empty headline, and a medium-weight frame title font.
- Optional alternative header and footer colors using `lightgray` for the primary, secondary, and tertiary palette and the frame title.
- Content margins of 8 mm left and right, centered frame titles, and total frame numbers in the footer.

Minimal example:

```latex
\setbeamertemplate{navigation symbols}{}
\useoutertheme{infolines}
```

### Semantic text commands

Text colors:

| Command | Result |
| --- | --- |
| `\bluedark{...}` | Dark blue text |
| `\blue{...}` | Blue text |
| `\gray{...}` | Gray text |
| `\magenta{...}` | Magenta text |
| `\orange{...}` | Orange text |
| `\purple{...}` | Purple text |
| `\red{...}` | Red text |
| `\turquoise{...}` | Turquoise text |
| `\green{...}` | Green text |

Semantic styles:

| Command | Result |
| --- | --- |
| `\alert{...}` | Bold red warning text |
| `\emph{...}` | Blue emphasized text |
| `\good{...}` | Turquoise positive highlight |
| `\bad{...}` | Purple negative highlight |
| `\heading{...}` | Bold heading followed by a small vertical space |
| `\tech{...}` | Gray monospaced technical term |
| `\term{...}` | Gray italic term or brand name |

`\alert` and `\emph` are redefined by the template. Use `\textbf`, `\textit`, or `\textcolor` if the original LaTeX behavior is needed.

### Optional block and highlight variants

| Variant | Block colors | Highlight command |
| --- | --- | --- |
| Example blocks in green | `block title example` = `lightgreen`, `block body example` = `backgroundgreen` | `\good` → `\green` |
| Alert blocks in red | `block title alerted` = `lightred`, `block body alerted` = `backgroundred` | `\bad` → `\red` |
| Alert blocks in magenta | `block title alerted` = `lightmagenta`, `block body alerted` = `backgroundmagenta` | `\bad` → `\magenta` |

Minimal example:

```latex
\setbeamercolor{block title example}{bg=lightgreen,fg=templatetext}
\setbeamercolor{block body example}{bg=backgroundgreen}
\renewcommand{\good}[1]{\green{#1}}
```

### Theme internals

| File | Purpose |
| --- | --- |
| `beamer/template/beamerthemeclaw.sty` | Combined theme; loads the color, font, inner, and outer themes |
| `beamer/template/beamercolorthemeclaw.sty` | Palette definitions, block colors, item colors, and palette colors |
| `beamer/template/beamerfontthemeclaw.sty` | Title, subtitle, author, date, institute, frame title, and footer fonts |
| `beamer/template/beamerinnerthemeclaw.sty` | Table-of-contents markers, itemize markers, and bibliography style |
| `beamer/template/beamerouterthemeclaw.sty` | Centered frame title, frame title width, footer layout, content margins, and total frame numbers |

Settings can be overridden with `\setbeamercolor`, `\setbeamerfont`, `\setbeamertemplate`, and `\renewcommand{\frametitlewidth}{...}`.

### Per-frame settings used in the example

- Table-of-contents links in blue via `\hypersetup{linkcolor=textblue}`.
- Purple labels in description lists via `\setbeamercolor{local structure}{fg=textpurple}`.
- TeX listings with escaping for inline LaTeX commands (`language=TeX`, `escapechar=\@`, keyword and emphasis colors, no line numbers).
- Appendix via `\appendix`; bibliography via `\nocite{*}`, `ieeetr`, and `bibliography.bib`.

Minimal example:

```latex
\hypersetup{linkcolor=textblue}
\setbeamercolor{local structure}{fg=textpurple}
```

## Diagrams

The [`yed/`](yed/) directory contains palettes and an example for [yEd Graph Editor](https://www.yworks.com/products/yed):

| File | Contents |
| --- | --- |
| [`yed/claw-palette.yed.graphml`](yed/claw-palette.yed.graphml) | Complete color palette |
| [`yed/claw-palette-base.yed.graphml`](yed/claw-palette-base.yed.graphml) | Base colors |
| [`yed/claw-palette-text.yed.graphml`](yed/claw-palette-text.yed.graphml) | Text colors |
| [`yed/example.png`](yed/example.png) | Overview of the palettes and graph styles |

### Palette overview

<img src="yed/example.png" width="720" alt="Overview of the yEd color palettes and node styles">

The palettes use the font **Roboto Condensed**. Install it from [Google Fonts](https://fonts.google.com/specimen/Roboto+Condensed) or [GitHub](https://github.com/googlefonts/roboto).

### Add the palettes to yEd

1. Open **Edit → Manage Palette…**
2. Click **Import Section…**
3. Select one of the `*.yed.graphml` files.

### Beautify a graph

1. Open **Tools → Fit Node to Label**.
2. Set **Horizontal Space** to `10`.
3. Set **Vertical Space** to `4`.
4. Use the **Layout** menu to refine the arrangement.

### Export a diagram

1. Open **File → Export…**
2. Choose SVG, PDF, PNG, or another format.
3. Set **Margin** to `3` (at least `1`).
4. Set **Scaling Factor** to `0.8` to match 16 pt text (`20 pt × 0.8 = 16 pt`).

The TikZ node styles in `packages.tex` use the same palette, so diagrams created in yEd and diagrams created directly in LaTeX can be combined in one presentation.

## Colors

The color scheme is provided in several formats:

| File | Purpose |
| --- | --- |
| [`colors/claw-colors.svg`](colors/claw-colors.svg) | Visual overview of the palette |
| [`colors/claw-colors.inkscape.svg`](colors/claw-colors.inkscape.svg) | Inkscape working file |
| [`colors/claw-colors.yed.graphml`](colors/claw-colors.yed.graphml) | yEd palette for the color scheme |
| `beamer/template/beamercolorthemeclaw.sty` | Authoritative LaTeX color definitions |

### Color scheme overview

![Claw color scheme](colors/claw-colors.svg)

The tables below list the production palette defined in `beamercolorthemeclaw.sty`. Experimental and temporary development colors from the working files are intentionally omitted. The yEd palettes contain the same colors as swatches; the hex values below are the authoritative values for LaTeX.

### Base colors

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

### Text colors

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

### Element colors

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

### Light colors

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

### Background colors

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

## Tools

The template and its design assets were created with these tools:

- [TeX Live](https://www.tug.org/texlive/) – open-source LaTeX distribution. [MiKTeX](https://miktex.org/) is an alternative.
- [Inkscape](https://inkscape.org/) – open-source vector graphics editor used for the color-scheme source.
- [yEd Graph Editor](https://www.yworks.com/products/yed) – free graph editor used for the diagram palettes.
- [Roboto Condensed](https://fonts.google.com/specimen/Roboto+Condensed) – font used by the theme and the yEd palettes (Apache License 2.0).

---

This info file was created by Adrian on 14.12.2026 with OpenCode and DeepSeek V4.1 Flash Free.

