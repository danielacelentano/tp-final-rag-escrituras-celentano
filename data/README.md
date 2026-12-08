# Datos (no incluidos)

Las escrituras públicas contienen datos personales de terceros (nombres, DNI, CUIT/CUIL, domicilios) protegidos por la Ley 25.326 y por el secreto profesional notarial. **Por eso este repositorio no incluye las escrituras ni ningún archivo derivado de ellas** (tablas, chunks, metadatos, respuestas guardadas ni el golden set con preguntas reales).

Para reproducir el flujo con datos propios, la estructura esperada es:

```
escrituras_docx/        # un .docx por escritura (entrada del notebook 01)
salida_txt/             # .txt por escritura (salida del 01)
tabla_ingesta.csv       # salida del 01
tabla_entidades.json    # salida del 02
metadatos.json          # salida del 04
chunks.csv              # salida del 05 (corte tradicional)
chunks_titulo.csv       # salida del 05 (título en cada chunk)
```

Todos están en `.gitignore`.
