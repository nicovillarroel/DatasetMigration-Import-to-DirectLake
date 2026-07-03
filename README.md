# Dataset Migration: Import → Direct Lake

Colección de notebooks para migrar modelos semánticos de **Power BI / Microsoft Fabric** desde modo
**Import (o DirectQuery)** hacia **Direct Lake**, usando la librería
[`semantic-link-labs`](https://github.com/microsoft/semantic-link-labs).

## 📋 Contenido

| Notebook | Modelo origen | Descripción |
|----------|---------------|-------------|
| [`Migration_to_Direct_Lake.ipynb`](Migration_to_Direct_Lake.ipynb) | *(plantilla genérica)* | Plantilla base del proceso de migración a Direct Lake. |
| [`Migration_AdventureWorks2020_to_DirectLake.ipynb`](Migration_AdventureWorks2020_to_DirectLake.ipynb) | `AdventureWorks2020` | Migración del modelo de ejemplo AdventureWorks. |
| [`Migration_VentasSpainTFGER_to_DirectLake.ipynb`](Migration_VentasSpainTFGER_to_DirectLake.ipynb) | `VentasSpainTFGER` | Migración del modelo de ventas España/Alemania. |

## 🎯 ¿Qué es Direct Lake?

**Direct Lake** es un modo de almacenamiento de Fabric que combina lo mejor de Import y DirectQuery:
lee directamente los archivos Parquet/Delta de un **Lakehouse** en OneLake, sin necesidad de importar
los datos al modelo ni de consultar el origen en tiempo real. Ofrece rendimiento cercano a Import con
datos siempre actualizados.

## 🔧 Requisitos previos

- Un **workspace de Microsoft Fabric** con capacidad habilitada.
- Un **Lakehouse** destino en OneLake donde residirán las tablas.
- Ejecutar los notebooks dentro de **Fabric** (usan el runtime y la autenticación integrada; no requieren tokens).
- La librería `semantic-link-labs` (se instala en el primer paso de cada notebook):

  ```python
  %pip install semantic-link-labs
  ```

## 🚀 Proceso de migración (resumen)

Cada notebook sigue estos pasos:

1. **Instalar** la librería `semantic-link-labs`.
2. **Definir parámetros** iniciales:
   - `dataset_name` — modelo Import de origen.
   - `workspace_name` — workspace del modelo origen.
   - `new_dataset_name` — nuevo modelo Direct Lake.
   - `new_dataset_workspace_name` — workspace destino.
   - `lakehouse_name` — Lakehouse destino.
3. **Crear el Power Query Template (`.pqt`)** que encapsula la lógica de transformación (M) del modelo.
4. **Importar el `.pqt` a Dataflows Gen2** para materializar las tablas en el Lakehouse.
5. **Crear el modelo Direct Lake** basado en el modelo Import/DQ original.
   > ⚠️ Las *columnas calculadas* no se migran a Direct Lake.
6. **Revisar objetos** migrados / no migrados y objetos no soportados.
7. **Rebind de informes** (reports) del modelo antiguo al nuevo modelo Direct Lake.
8. **Verificación de esquema** entre las tablas/columnas del modelo y las del Lakehouse.
9. **Repoint** (opcional): reapuntar tablas/particiones a otro Lakehouse/Warehouse.

## 📚 Referencias

- [semantic-link-labs (GitHub)](https://github.com/microsoft/semantic-link-labs)
- [semantic-link-labs (PyPI)](https://pypi.org/project/semantic-link-labs/)
- [Direct Lake — Microsoft Learn](https://learn.microsoft.com/power-bi/enterprise/directlake-overview)
- [Power Query Template — Microsoft Learn](https://learn.microsoft.com/power-query/power-query-template)

## ⚠️ Notas

- Los notebooks contienen **nombres de workspaces y modelos** de referencia, pero **no** credenciales ni secretos.
- Ajusta los parámetros iniciales a tu propio entorno antes de ejecutar.
