# 🧠 Tecnologías de la Explotación de la Información (T.E.I.)

**De la entropía de Shannon al PageRank: la cursada completa, implementada y verificada.**

Notebooks de Jupyter con la formulación matemática rigurosa, el diseño algorítmico, la verificación numérica y la resolución comentada de los modelos de Minería de Datos, Aprendizaje Automático y Descubrimiento de Conocimiento (KDD) — cada resultado reproducible con semilla fija y cada métrica evaluada sobre datos reales.

![Python](https://img.shields.io/badge/Python_3.14+-3776AB?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-4D77CF?logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/JupyterLab-F37626?logo=jupyter&logoColor=white)

---

## 📖 Resumen de la teoría

Toda la cursada sigue un mismo hilo: **estructurar datos, discovered estructura, decidir con incertidumbre y extraer conocimiento navegable.**

1. **Inducción de árboles de decisión (01-tdidt)** — todo arranca midiendo información: entropía de Shannon, ganancia y gain ratio, y el algoritmo ID3 recursivo (con sus extensiones de C4.5) sobre el dataset del tenis. Cada árbol termina destilado en reglas SI–ENTONCES legibles y evaluado con exactitud de resustitución vs. leave-one-out.
2. **Redes bayesianas (02-redes-bayesianas)** — cuando la incertidumbre tiene estructura: grafos DAG, factorización de la distribución conjunta, estimación de CPTs por máxima verosimilitud e inferencia exacta por enumeración, validada contra las frecuencias empíricas del dominio climático.
3. **Mapas autoorganizados de Kohonen (03-som)** — aprendizaje no supervisado con preservación topológica: la neurona ganadora (BMU), la vecindad gaussiana con decaimiento temporal, y las métricas que dicen si el mapa aprendió de verdad: error de cuantización (QE) y error topológico (TE), con U-Matrix y mapas de activación sobre `breast` y `cars`.
4. **Descubrimiento de conocimiento, el flujo integral (04-descubrimiento-reglas)** — la síntesis de la cursada: los tres modelos anteriores working together sobre datos sociolaborales reales. El SOM descubre grupos latentes, el TDIDT los traduce a reglas con soporte y pureza, y la red bayesiana pondera cada regla con probabilities a priori y posteriores.
5. **Minería web (05-mineria-web)** — el conocimiento sale del mundo: minería de **contenido** con extracción DOM, TF-IDF, similitud coseno y K-Means; y minería de **estructura** con el grafo dirigido de enlaces, PageRank (iteración de potencias, $d=0.85$) y HITS, contrastando prestigio estructural contra volumen textual.

La regla de oro del repositorio: **ningún modelo se da por bueno sin verificación numérica** — métricas calculadas a mano y confirmadas contra las librerías de referencia (PageRank propio vs. `networkx`), sobreajuste medido honestamente (resustitución vs. leave-one-out) y sensibilidad de cada parámetro discutido con experimentos propios.

---

## ✨ ¿Qué hay acá?

Cinco notebooks que se leen en orden. Cada uno trae **marco teórico completo, alcance y aplicabilidad, formulación matemática, implementación desde cero, análisis de resultados y conclusiones de ingeniería.**

### 🌳 Track Modelos clásicos

| Notebook | Tema |
|---|---|
| `01-tdidt.ipynb` | 🌳 Inducción de árboles de decisión: ID3, C4.5, entropía, ganancia y reglas de clasificación |
| `02-redes-bayesianas.ipynb` | 🕸️ Redes bayesianas discretas: DAG, CPTs por MLE e inferencia exacta por enumeración |
| `03-som.ipynb` | 🗺️ Mapas autoorganizados de Kohonen: cuantización, topología, U-Matrix y QE/TE |

### 🔗 Track Integración y Web

| Notebook | Tema |
|---|---|
| `04-descubrimiento-reglas.ipynb` | 🧩 Flujo KDD integral: SOM + TDIDT + redes bayesianas sobre datos sociolaborales |
| `05-mineria-web.ipynb` | 🌐 Minería web: contenido (TF-IDF, K-Means) y estructura (PageRank, HITS) |

---

## 🔬 Cómo está construido cada notebook

1. **Alcance y aplicabilidad** — cuándo conviene (y cuándo no) usar el modelo, y qué información entrega.
2. **Marco teórico** — la definición, las fórmulas y los supuestos de cada técnica, con su análisis de complejidad computacional.
3. **Implementación** — el algoritmo implementado desde cero o con la librería de referencia, sobre conjuntos de datos reales (`data/`).
4. **Evaluación numérica** — exactitud, QE/TE, validación contra frecuencias empíricas, contraste contra implementaciones de librería y estudio de sensibilidad de parámetros.
5. **Figuras** — árboles, U-Matrix, mapas de activación, grafos de enlaces y proyecciones, todas generadas en las propias celdas.

---

## 🚀 Puesta en marcha

Requisitos: **Python 3.14+** en el PATH del sistema.

```powershell
# 1. Crear y activar el entorno virtual
python -m venv .venv
.\.venv\Scripts\Activate.ps1          # Windows (PowerShell)
# source .venv/bin/activate           # Linux / macOS

# 2. Instalar dependencias
python -m pip install --upgrade pip
python -m pip install -r requirements.txt

# 3. Abrir JupyterLab y ejecutar cualquier notebook (Run All)
python -m jupyter lab
```

Para reejecutar un notebook completo y actualizar sus salidas almacenadas:

```powershell
python -m jupyter nbconvert --to notebook --execute --inplace 01-tdidt.ipynb
```

Cada notebook es autocontenido y su ejecución secuencial reproduce todas las tablas y figuras. Los notebooks se entregan **con las salidas ya almacenadas**, así que todo es visible sin reejecutar nada.

---

## 📌 Convenciones

- **Verificación numérica**: ninguna métrica se da por buena sin contrastarla — cálculos manuales confirmados contra implementaciones de referencia y validación contra frecuencias empíricas.
- **Reproducibilidad**: dependencias fijadas por versión en `requirements.txt` (`numpy==2.5.4`, `pandas==3.1.0`, `scikit-learn==1.9.1`, `minisom==2.3.6`, `pgmpy==1.1.2`, `networkx==3.7`, …); los componentes estocásticos fijan semilla (`SEMILLA = 42`).
- **Honestidad estadística**: el sobreajuste se mide, no se esconde (brecha resustitución vs. leave-one-out); los límites de cada técnica se discuten explícitamente con experimentos de sensibilidad.
- **Supuestos explícitos**: cada modelo declara sus supuestos (iid, dimensionalidad, completitud de datos) y cuándo deja de cumplirlos.
- **Datos reales y local-first**: los conjuntos viven en `data/`, y el scraping de `05-mineria-web.ipynb` tiene respaldo serializado para ejecutarse sin conexión.
- **Referencias**: Mitchell y Han et al. para TDIDT y minería de datos; Pearl para redes bayesianas; Kohonen para SOM; Montgomery para la verificación de resultados.