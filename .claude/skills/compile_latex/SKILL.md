---
name: compile_latex
description: Use when the user wants to compile, build, or render a LaTeX/Beamer .tex file into a PDF in this repo (e.g. "compile_latex", "compila el latex", "build the slides", "recompila la presentación").
---

# compile_latex

Compila un archivo `.tex` (presentaciones Beamer de este repo) a PDF usando **xelatex**.

## Cuál archivo compilar

1. Si el usuario nombra un `.tex`, usá ese.
2. Si no, usá el `.tex` abierto en el IDE (ver `ide_opened_file` en el contexto).
3. Si no hay ninguno claro, el predeterminado es `paper/presentacion_paper.tex`.

Confirmá brevemente cuál vas a compilar solo si hay ambigüedad real.

## Procedimiento

Usar **xelatex** (no pdflatex): estas presentaciones usan `fontspec` con fuentes de Windows (Georgia/Arial/Consolas).

Ejecutar dos pasadas desde la carpeta del `.tex` (la 2ª fija la numeración de slides en el footer). Reemplazá `<archivo>` por el nombre base sin extensión y `<dir>` por su carpeta:

```bash
cd "<dir>" && \
xelatex -interaction=nonstopmode -halt-on-error <archivo>.tex > _b1.log 2>&1; E1=$?; \
xelatex -interaction=nonstopmode -halt-on-error <archivo>.tex > _b2.log 2>&1; E2=$?; \
echo "PASS1: $E1 | PASS2: $E2"; grep "Output written" _b2.log; rm -f _b1.log _b2.log
```

## Reportar resultado

- **Éxito** (ambos exit 0): informá "compilado ✅" con la cuenta de páginas (de la línea `Output written ... (N pages)`) y el link al PDF.
- **Error** (exit != 0): mostrá la causa con:
  ```bash
  cd "<dir>" && xelatex -interaction=nonstopmode <archivo>.tex 2>&1 | grep -A4 -i "^!" | head -40
  ```
  Diagnosticá y, si es claro, ofrecé el arreglo.

## Errores comunes

| Síntoma | Causa / arreglo |
|---|---|
| `File '...' not found` (imagen) | Falta la imagen o `img/`. Verificá que la carpeta de imágenes exista junto al `.tex` (`\graphicspath{{img/}}`). En este repo, la captura de la app se regenera con `pdfimages -png -f 15 -l 15 life-15-01628.pdf img/raw` y luego `magick img/raw-001.png -trim +repage img/app_screenshot.png`. |
| Fuentes no encontradas / error de `fontspec` | Se compiló con pdflatex. Usá **xelatex**. |
| `Illegal parameter number in \iterate` | Estilo TikZ parametrizado con `#1`; definí estilos explícitos sin parámetro. |

No dejes logs temporales (`_b1.log`, `_b2.log`) ni PNG de preview en el repo.
