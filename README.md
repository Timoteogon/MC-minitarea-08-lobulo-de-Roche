# Minitarea 8: el lóbulo de Roche de las estrellas en un sistema binario

Minitarea 8 de Mecánica Celeste (2026-2), Universidad de Antioquia, profesor Jorge I. Zuluaga. Autor: Mateo Chavarria Gonzalez.

Se calcula el radio efectivo $r_L$ del lóbulo de Roche de las dos estrellas de un sistema binario con el problema circular restringido de tres cuerpos y una integración Monte Carlo, y se compara con la ecuación (2) de Eggleton (1983).

## Qué hace

1. Halla el punto de Lagrange L1 por bisección y la constante de Jacobi en ese punto.
2. Decide si un punto está dentro del lóbulo con la superficie de velocidad cero que pasa por L1.
3. Estima el volumen del lóbulo con Monte Carlo y obtiene $r_L$, el radio de la esfera de igual volumen.
4. Muestra el lóbulo de ambas estrellas con sliders interactivos para las masas.
5. Hace un barrido en $\alpha$ y compara con la ecuación de Eggleton.

## Resultado

Para todo el intervalo probado, $r_L$ de Monte Carlo coincide con el de Eggleton con una diferencia menor al 1 %, la precisión que reporta el artículo. La diferencia es mayor en los extremos de $q$, sobre todo para la estrella más pequeña.

## Contenido

| Archivo | Qué es |
|---|---|
| `El_lobulo_de_Roche_en_sistemas_binarios.ipynb` | Notebook de la minitarea. |
| `LICENSE` | Licencia MIT. |

## Cómo correrlo

Se escribió y corrió en Google Colab. Abre el notebook y ejecuta las celdas en orden; la primera instala `pymcel`. NumPy, SciPy, Matplotlib e ipywidgets ya vienen en Colab. Los sliders tardan en actualizarse porque el Monte Carlo usa hasta $10^6$ puntos.

## Fuentes

- [pymcel](https://pypi.org/project/pymcel/), la librería del curso.
- Eggleton, P. P. (1983), *Approximations to the radii of Roche lobes*, The Astrophysical Journal, 268, 368-369.
- Notebook de clase *RegionesDeExclusion* (prof. Zuluaga), base del notebook.

## Uso de IA

Se usó Claude (Anthropic) como asistente para la gráfica de comparación con Eggleton. Los modelos exactos están en la nota del notebook.

## Licencia

MIT, © 2026 Mateo C. Gonzalez. Ver [`LICENSE`](LICENSE).
