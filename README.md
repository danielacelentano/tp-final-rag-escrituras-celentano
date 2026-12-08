# RAG sobre escrituras públicas: extracción de datos para el SIE

Trabajo final de la **Diplomatura en Inteligencia Artificial – FIUBA** (Facultad de Ingeniería, UBA).
Autora: Daniela Celentano – Escribana, Registro 2044 (CABA).

## ¿Qué problema resuelve?

Para cargar una escritura en el SIE (y armar el índice anual) hay que encontrar datos puntuales (partes, actos, inmueble, partida, montos, sellos, folio, fecha) dentro de documentos Word de muchas páginas. Este proyecto arma un sistema **RAG** (búsqueda + generación) que responde esas preguntas sobre un conjunto de 42 escrituras y permite generar un PDF seleccionable con los datos a cargar.

## Arquitectura

![Arquitectura](docs/arquitectura.png)

| Etapa | Notebook | Qué hace |
|---|---|---|
| Preparación | `01_Ingesta_Escrituras` | Lee los .docx (párrafos y tablas) y los pasa a texto + tabla |
| Preparación | `02_Entidades_Escrituras` | Reconoce entidades con expresiones regulares (datos de la escritura, actos, sujetos, inmueble) |
| Preparación | `03_EDA_Escrituras` | Describe el dataset: tokens por escritura y por tipo de acto |
| Preparación | `04_Metadatos_Escrituras` | Arma una ficha JSON por escritura |
| Chunkeado y búsqueda | `05_Chunks_y_Retrieval` | Chunks de 150 palabras con solape de 25; embeddings `intfloat/multilingual-e5-small`; índice FAISS; K = 3 |
| Generación y evaluación | `06_Generacion_y_Metricas` | Gemini (temperatura 0), golden set de 10 preguntas, 4 métricas, demo en chat |

El EDA del dataset (notebook `03_…`, distribución de tokens por tipo de escritura) justifica el tamaño de chunk.

## Las 4 versiones comparadas

| Versión | Corte de chunks | Ficha de metadatos |
|---|---|---|
| V1 (baseline) | tradicional | no |
| V2 | tradicional | sí |
| V3 | título de la escritura en cada chunk | no |
| V4 (sistema final) | título en cada chunk | sí |

Resultados (promedio de 12 preguntas; Hit@K / Cobertura / Correctitud / Fidelidad):

| | Hit@K | Cobertura | Correctitud | Fidelidad |
|---|---|---|---|---|
| V1 | 0,917 | 0,417 | 0,500 | 0,944 |
| V2 | 0,917 | 0,889 | 0,889 | 1,000 |
| V3 | 1,000 | 0,333 | 0,500 | 0,944 |
| V4 | 1,000 | 0,972 | 0,972 | 1,000 |

![Resultados](docs/resultados_versiones.png)

Latencia ≈ 2,2 s por respuesta (búsqueda ≈ 0,17 s; generación ≈ 2 s). Costo ≈ US$ 0,003 por respuesta.

## Cómo correrlo

1. Instalar dependencias: `pip install -r requirements.txt` (o correr los notebooks en Google Colab).
2. Poner los .docx propios en `escrituras_docx/` y correr los notebooks en orden: 01 → 02 → 04 → 05 → 06.
3. **Clave de la API:** el notebook 06 lee `GEMINI_API_KEY` desde los *Secretos* de Colab o desde la variable de entorno. **Nunca se escribe en el código.**

## Privacidad

Las escrituras contienen datos personales de terceros (Ley 25.326) y están bajo secreto profesional. **Este repositorio no incluye escrituras ni archivos derivados** (ver `data/README.md` y `.gitignore`). En los notebooks se reemplazaron los apellidos reales por apellidos ficticios y se borraron las salidas. Antes de enviar texto a la API se enmascaran DNI y CUIT.

## Stack

Python 3.13 · sentence-transformers 5.7.0 · faiss-cpu 1.16.0 · google-genai 2.12.1 · pandas 2.2.3 · numpy 2.4.6 · matplotlib 3.10.0 · openpyxl 3.1.5 · modelo de lenguaje `gemini-3.5-flash`.

## Documentación

Documentación: ver Informe_Tecnico_TP_Final.pdf y Demo_Day_TP_Final.pdf
