# Datasets de la edición

Mantener una fila por dataset que se publique o use en una clase. El chequeo identifica un dato
sintético por la palabra **Sintético** en su fila.

| Archivo | Creador, origen y procedencia | Licencia | Usado en |
|---|---|---|---|
| `operaciones_bancarias.csv` | **Sintético**. Creado por Sebastián Contreras mediante `_prep_01_operaciones_bancarias.py` (solo repo privado). 480 transacciones bancarias ficticias en CLP; no representa a una organización real. | No declarada | Clase 01 |

Para datos de terceros, documentar fuente y licencia efectivas. Para un dato propio sintético, escribir
**Sintético**, nombrar el script generador `.py` sin enlazarlo y declarar que no representa una
organización real. El script vive solo en el repo privado: `export-colab` no lo copia al repo público,
donde un enlace quedaría roto. Si el titular no ha declarado una licencia para ese dato, indicar
`No declarada`; no inventar una condición legal para completar la tabla.
