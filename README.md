# Challenge 03 - Inteligencia Geo-Temporal y de Redes

Analisis multidimensional de los activos de TechLogistics S.A.: sensores agricolas del
Oriente Antioqueno y red electrica nacional. Series de tiempo, procesamiento de senales,
grafos y visualizacion geoespacial, siguiendo la metodologia CRISP-DM.

- Curso: Analisis de Datos - Series de Tiempo Avanzado
- Docente: Jorge Ivan Padilla-Buritica
- Universidad EAFIT - Maestria en Ciencia de los Datos - Periodo 2026-2

## Integrantes

- Miguel Angel Cano Salinas
- Daniel Correa Botero
- Daniel Arango Guarin

## Contenido

```
challenge03/
  analisis_challenge03.ipynb  Todo el taller: codigo, graficas y respuestas por tarea
  informe.md                  Informe tecnico con las respuestas de negocio ampliadas
  data/                       Los CSV de entrada
  requirements.txt            Dependencias
```

Todo el analisis vive en el notebook, organizado en el mismo orden del enunciado:
preparacion, Tarea 1 (mapa y clustering), Tarea 2 (ADF y ventanas moviles), Tarea 3 (FFT y
espectrogramas), Tarea 4 (filtro Butterworth), Tarea 5 (grafo y centralidades), preguntas
P1 a P3 y preguntas de validacion del checklist. Cada tarea cierra con una celda de
respuesta en lenguaje simple.

## Como ejecutar

Requiere Python 3.10 o superior.

```bash
pip install -r requirements.txt
jupyter notebook analisis_challenge03.ipynb
```

y luego Run All. El notebook ya viene ejecutado, asi que tambien se puede leer sin correr
nada. La semilla aleatoria esta fijada (3): cualquier persona que lo ejecute obtiene los
mismos numeros.
