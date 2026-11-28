# FORM-IC-01 — Investigación individual: arquitecturas distribuidas en la industria

**Asignatura:** Sistemas Distribuidos — UTEQ, Ingeniería de Software
**Estudiante:** Elian Jossue Mendoza Villarroel
**Caso:** LinkedIn — Apache Kafka, estilo **arquitectura orientada a eventos (EDA)**

## Contenido

| Archivo | Descripción |
|---|---|
| `main.tex` | Documento principal (carátula, análisis de 1 página, referencias y anexos) |
| `referencias.bib` | Referencias en formato `biblatex` (estilo IEEE) |
| `capturas/` | Captura anotada de la fuente principal del caso |
| `main.pdf` | Documento compilado |

## Compilación

- **Compilador:** `pdflatex` (TeX Live 2023 o superior / MiKTeX)
- **Gestor de bibliografía:** `biber`
- **Archivo principal:** `main.tex`

Orden de comandos:

```bash
pdflatex main.tex
biber main
pdflatex main.tex
pdflatex main.tex
```

En Overleaf: subir todos los archivos, compilador **pdfLaTeX**; Overleaf ejecuta `biber` automáticamente.

## Dependencias (paquetes LaTeX)

`inputenc`, `fontenc`, `babel` (spanish), `lmodern`, `mathptmx`, `geometry`, `graphicx`, `enumitem`, `csquotes`, `biblatex` + `biblatex-ieee`, `hyperref`.

En Debian/Ubuntu:

```bash
sudo apt install texlive-latex-extra texlive-lang-spanish texlive-bibtex-extra biber
```

## Fuentes

- Fuentes oficiales del caso (LinkedIn Engineering Blog): J. Kreps, "The Log...", 2013; J. Lee y W. Wu, "How LinkedIn customizes Apache Kafka for 7 trillion messages per day", 2019.
- R. Laigner *et al.*, *Proceedings of the VLDB Endowment*, vol. 14, n.º 13, pp. 3348–3361, 2021. DOI: 10.14778/3484224.3484232
- T. Raptis y A. Passarella, *IEEE Access*, vol. 11, pp. 85333–85350, 2023. DOI: 10.1109/ACCESS.2023.3303810
