# data-mining-project

Pipeline de minería de textos para identificar materiales relacionados con detección de neutrones.

## Ejecución

1. Colocar `dataset.zip` junto a `Notebook_belico.ipynb`.
2. Ejecutar todas las celdas del notebook.
3. Revisar los archivos generados:
   - `observaciones.csv`: observaciones extraídas.
   - `reacciones.csv`: reacciones nucleares detectadas.
   - `vectores_por_especie.csv`: resúmenes por especie.
   - `vectores_por_elemento.csv`: resúmenes por elemento.
   - `frontera_pareto.csv`: candidatos comparables no dominados.
   - `candidatos_pendientes_pareto.csv`: candidatos que necesitan una sección transversal compatible.

La frontera actual separa detectores de moderadores, absorbentes, materiales fisibles y otros usos. Es una primera aproximación basada en el corpus histórico, no una validación mediante bases modernas ENDF/JEFF/JENDL/EXFOR.
