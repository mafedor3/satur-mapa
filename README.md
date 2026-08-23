# SATUR — mapa programu

Interaktívna mapa interného dátového / CRM programu SATUR.

## Čo to je

Jediný statický HTML súbor (`index.html`) — celá mapa vrátane štýlov a skriptov je
v ňom. Žiadny build step, žiadne závislosti, žiadny package manager.
Publikované cez GitHub Pages.

`.nojekyll` je v repozitári preto, aby GitHub Pages servoval súbor tak, ako je,
bez spracovania Jekyllom.

## Ako to aktualizovať

Nahraď `index.html` novou verziou, commitni a pushni:

```bash
cp /cesta/k/novemu/index.html ~/projects/satur-mapa/index.html && \
  git -C ~/projects/satur-mapa add index.html && \
  git -C ~/projects/satur-mapa commit -m "Update map" && \
  git -C ~/projects/satur-mapa push
```

Deployment na GitHub Pages sa spustí automaticky po pushi do `main`
(obvykle do minúty).
