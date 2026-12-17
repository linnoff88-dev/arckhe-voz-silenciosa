# 🤫 Voz silenciosa

[![Voz silenciosa](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-voz-silenciosa/guia/es/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

> **Datos simulados. El kit no lee señales musculares reales ni es un dispositivo médico.**

## Qué es

Voz silenciosa es un kit educativo que muestra, paso a paso, cómo una computadora puede «oír» una frase que una persona
articula sin emitir sonido. Genera señales musculares **simuladas** en 4 canales (EMG, la actividad eléctrica que
producen los músculos al moverse), filtra la señal y mide sus características relevantes. Un clasificador pequeño
adivina la frase y el navegador la pronuncia en voz alta. El kit permite a estudiantes, docentes y personas curiosas
entender cómo se pasa de la señal a la voz. Solo requiere Python 3 y numpy. Funciona en tu computadora, sin conexión a
internet y sin descargar un modelo de IA.

📖 **Guía de uso:** https://linnoff88-dev.github.io/arckhe-voz-silenciosa/guia/es/ · 🛠️ **Construir desde cero:** [PLAYBOOK.md](PLAYBOOK.md) (en portugués)

**Inspiración:** la noticia del prototipo *Silent Voice*, creado por cuatro estudiantes de la Universidad McGill, que
detecta la actividad de los músculos faciales y los movimientos de la boca para hablar por quienes han perdido la voz
(https://mcgill.ca/x/5vy). **El trabajo es suyo.** Este kit es una simulación educativa que creamos sin reproducir ni
utilizar su sistema.

**Instrucciones para pegar en tu IA (Claude Code, Codex…):**

```text
Clona https://github.com/linnoff88-dev/arckhe-voz-silenciosa, instala numpy y pytest, ejecuta las pruebas,
ejecuta "python3 -m voz_silenciosa.treinar" y explícame la tasa de aciertos y la curva de ruido.
Después abre el panel con "python3 -m voz_silenciosa.painel" y dime la dirección.
```

---

## El proceso, de principio a fin (6 pasos)

🧠 = sesión (tú, o tú con la IA) · ⚙️ = script (cero tokens) · 🤖 = `claude -p` breve (opcional)

| # | Paso | Comando / qué sucede | Quién |
|---|---|---|---|
| 1 | Descargar | `git clone https://github.com/linnoff88-dev/arckhe-voz-silenciosa && cd voz-silenciosa && pip install -r requirements.txt` | 🧠 |
| 2 | Verificar | `python3 -m pytest -q` → `10 passed` (genera datos, entrena, mide la tasa de aciertos y prueba el panel) | ⚙️ |
| 3 | Entrenar y medir | `python3 -m voz_silenciosa.treinar` → genera conjuntos **separados** de entrenamiento y prueba, entrena el modelo, muestra la tasa de aciertos, la curva de ruido y la matriz de confusión, y guarda `saida/modelo.npz` y `saida/relatorio.json` | ⚙️ |
| 4 | Abrir el panel | `python3 -m voz_silenciosa.painel` → http://127.0.0.1:8731 (señal en tiempo real, botón «Decir en silencio», voz del navegador, indicador de aciertos, control de ruido) | ⚙️ |
| 5 | Explicar (opcional) | `claude -p "leia saida/relatorio.json e explique em 5 frases simples o acerto e a curva de ruído"` | 🤖 |
| 6 | Sensor real (opcional) | leer [docs/sensor-real.md](docs/sensor-real.md) (en portugués), usar solo un dispositivo alimentado por batería por seguridad y ejecutar `python3 -m voz_silenciosa.sensor_real gravar/treinar/testar` | 🧠 |

## Instalación técnica

**Requisitos:** Python 3.10+ y `numpy` (`pytest` para las pruebas). Probado en Linux (Ubuntu, Python 3.12). El costo
es cero y no hace falta usar una API ni descargar un modelo. La voz es la del navegador (Web Speech API,
`speechSynthesis`, pt-BR) y el sonido depende de las voces instaladas en tu sistema.

**Puerto:** el panel usa `8731` de forma predeterminada. Si está ocupado, ejecuta `python3 -m voz_silenciosa.painel --porta 8800`.

**Modo de demostración:** `http://127.0.0.1:8731/?demo=6&ruido=0.25` pulsa el botón 6 veces automáticamente (sin voz).

### Cómo funciona por dentro

```
sinais.py           4 canales × 1000 muestras/s × 1,2 s; cada frase tiene 2–4 «ráfagas» fijas (intensidad por canal,
                    rango de frecuencias); en cada repetición varían la intensidad, el retraso y la duración; ruido de banda ancha + 60 Hz + movimiento
caracteristicas.py  filtro de paso de banda de 20–450 Hz (FFT) → 8 ventanas → por ventana y canal: RMS, MAV, cruces por cero,
                    longitud de onda, energía en 3 bandas (4 × 8 × 7 = 224 números)
modelo.py           regresión logística softmax solo con numpy (normalización, 600 pasos de gradiente, L2)
treinar.py          entrenamiento (semilla 0, ruido variable 0–0,8) × prueba separada (semilla 1) → tasa de aciertos, matriz, curva
painel.py           http.server (biblioteca estándar) + static/index.html (canvas, sin CDN); API /api/estado, /api/dizer, /api/zerar
sensor_real.py      adaptador opcional: Arduino por puerto serie (4 números por línea), gravar/treinar/testar
```

### Mediciones (16/12/2026, Linux, Python 3.12, numpy)

12 frases · 480 ejemplos de entrenamiento · 240 ejemplos en una prueba separada.

| Ruido de la prueba | 0 | 0,25 | 0,5 | 1 | 1,5 | 2 | 3 | 4 |
|---|---|---|---|---|---|---|---|---|
| Tasa de aciertos | 100% | 100% | 100% | 99% | 93% | 59% | 26% | 16% |

Tasa de aciertos en la prueba con ruido de 0,2: **100%** (240 de 240). Tasa de aciertos al azar: 8,3%.
**Atención:** los datos son simulados y fáciles de separar. Esta cifra solo describe el rendimiento con esos datos.

### Pruebas (`tests/test_kit.py`, 10 casos)

formato de la señal · cantidad de frases (8–20) · el filtro elimina las frecuencias bajas · formato de las características ·
conjuntos de entrenamiento y prueba separados · tasa de aciertos ≥ 85% con poco ruido · la tasa de aciertos cae más de
30 puntos con un nivel de ruido de 4 · la suma de la matriz coincide con el total de ejemplos de prueba · el adaptador
del sensor lee las líneas e ignora los datos inválidos · el panel responde (página, estado, decir).

### Archivos

```
voz_silenciosa/  __init__.py (frases, tasa)  sinais.py  caracteristicas.py  modelo.py  treinar.py  painel.py
                 sensor_real.py  static/index.html
tests/test_kit.py   docs/sensor-real.md   guia/ (página de GitHub Pages)   PLAYBOOK.md   FALHAS.md
```

## Dónde descargarlo

El kit se descarga clonando el repositorio https://github.com/linnoff88-dev/arckhe-voz-silenciosa con `git clone`.

## Licencia

MIT. Consulta [LICENSE](LICENSE). ARCKHÉ AI · https://arckhe