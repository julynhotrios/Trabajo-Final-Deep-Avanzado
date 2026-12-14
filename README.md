# Trabajo Final Deep Learning Avanzado (INF3813)

Proyecto final, Opción 1: detección de emociones en mensajes de X con Transformers.

**Integrantes:** Julynho Merlin Toledo Ríos, Armando Arredondo Valle y Sebastián Enrique Mancilla Vargas.

## Qué hay en el repositorio

| Archivo | Contenido |
|---|---|
| `Proyecto_Emociones_Transformers.ipynb` | Notebook ejecutado, con todo el código y sus resultados |
| `Informe_Proyecto_Emociones.pdf` | Informe del proyecto |
| `Informe_Proyecto_Emociones.docx` | El mismo informe en Word, por si hay que editarlo |
| `resultados_corridas.csv` | Métricas de cada corrida (método, semilla, validación y test) |
| `figuras/` | Las figuras que usa el informe |

## Los pesos del modelo

El archivo `pesos_modelo_emociones.pt` pesa 476 MB y GitHub no acepta archivos de más de 100 MB, por eso no está acá. Se genera al ejecutar el notebook completo, que con GPU demora unos 12 minutos, y queda guardado en la misma carpeta.

## Cómo ejecutarlo

Se necesita Python con PyTorch (idealmente con GPU). El resto de las librerías las instala la primera celda del notebook si faltan:

```
pip install transformers datasets accelerate scikit-learn seaborn
```

Después basta con abrir el notebook y ejecutar todas las celdas en orden. El dataset (`dair-ai/emotion`) y los modelos se descargan solos desde Hugging Face.

## Resultados en test

| Método | Accuracy | F1 macro |
|---|---|---|
| TF-IDF + regresión logística | 0.867 | 0.803 |
| DistilBERT congelado (solo cabeza) | 0.606 | 0.465 |
| DistilBERT fine-tuning | 0.927 ± 0.002 | 0.884 ± 0.003 |
| RoBERTa fine-tuning (modelo entregado) | 0.928 ± 0.001 | 0.887 ± 0.004 |
| RoBERTa fine-tuning + pesos por clase | 0.927 ± 0.000 | 0.893 ± 0.000 |
