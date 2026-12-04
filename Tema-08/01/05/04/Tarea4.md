## Tarea 4. Cascada y especificidad

1. Se inspeccionó el elemento `.precio`.
2. Se localizaron dos reglas CSS que modificaban la propiedad `color`.
3. La regla `color: green` prevalecía porque tenía la misma especificidad que la regla anterior y estaba situada más abajo en la hoja de estilos.
4. Se corrigió el problema eliminando la segunda regla o utilizando `color: var(--color-secundario)` para mantener la coherencia visual.
