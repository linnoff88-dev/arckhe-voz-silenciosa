# 🤫 Silent Speech (voz-silenciosa)

[![Silent Speech](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-voz-silenciosa/guia/en/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

> **Simulated data only. No actual muscle readings. This kit is not a medical device.**

## What it is

Silent Speech (voz-silenciosa) is an educational kit that shows, step by step, how a computer can "hear" a phrase someone mouths
without making a sound. It generates **simulated** muscle signals (EMG, the electrical activity produced when
muscles move) across 4 channels, cleans up the signal, and measures its key features. A small classifier guesses
the phrase, and the browser says it out loud. Students, teachers, and anyone curious can follow the process from
signal to speech. The kit needs only Python 3 and numpy and runs on your computer without internet access or an AI
model download.

📖 **User guide** https://linnoff88-dev.github.io/arckhe-voz-silenciosa/guia/en/ · 🛠️ **Build from scratch** [PLAYBOOK.md](PLAYBOOK.md) (in Portuguese)

**Inspiration** came from a news story about *Silent Voice*, a prototype by four McGill University students that
reads facial muscle activity and mouth movements to speak for people who have lost their voice
(https://mcgill.ca/x/5vy). **The prototype is their work.** We built this educational simulation independently,
without reproducing or using their system.

**Prompt to paste into your AI assistant (Claude Code, Codex…):**

```text
Clone https://github.com/linnoff88-dev/arckhe-voz-silenciosa, install numpy and pytest, run the tests,
run "python3 -m voz_silenciosa.treinar", and explain the accuracy and noise curve to me.
Then open the dashboard with "python3 -m voz_silenciosa.painel" and tell me its address.
```

---

## The process, from start to finish (6 steps)

🧠 = session (you, or you with an AI assistant) · ⚙️ = script (zero tokens) · 🤖 = short `claude -p` call (optional)

| # | Step | Command / what happens | Who |
|---|---|---|---|
| 1 | Download | `git clone https://github.com/linnoff88-dev/arckhe-voz-silenciosa && cd voz-silenciosa && pip install -r requirements.txt` | 🧠 |
| 2 | Verify | `python3 -m pytest -q` → `10 passed` (generates data, trains the model, measures accuracy, tests the dashboard) | ⚙️ |
| 3 | Train and measure | `python3 -m voz_silenciosa.treinar` → generates **separate** training and test sets, trains the model, displays accuracy, the noise curve, and the confusion matrix, and saves `saida/modelo.npz` and `saida/relatorio.json` | ⚙️ |
| 4 | Open the dashboard | `python3 -m voz_silenciosa.painel` → http://127.0.0.1:8731 (live signal, "Say silently" button, browser speech, accuracy display, noise control) | ⚙️ |
| 5 | Explain (optional) | `claude -p "leia saida/relatorio.json e explique em 5 frases simples o acerto e a curva de ruído"` | 🤖 |
| 6 | Use a real sensor (optional) | Read [docs/sensor-real.md](docs/sensor-real.md) (in Portuguese), use only battery-powered equipment for safety, and run `python3 -m voz_silenciosa.sensor_real gravar/treinar/testar` | 🧠 |

## Technical setup

**Requirements** are Python 3.10+ and `numpy`, plus `pytest` for tests. Tested on Linux (Ubuntu, Python 3.12).
The kit is free to run and requires neither an external API nor a model download. It uses the browser's speech
synthesis (Web Speech API, `speechSynthesis`, pt-BR). The sound depends on the voices installed on your system.

**Port** defaults to `8731`. If it is in use, run `python3 -m voz_silenciosa.painel --porta 8800`.

**Demo mode** at `http://127.0.0.1:8731/?demo=6&ruido=0.25` presses the button 6 times automatically, with speech muted.

### How it works under the hood

```
sinais.py           4 channels × 1000 samples/s × 1,2 s. Each phrase has 2–4 fixed "bursts" (strength per channel
                    and frequency band). Strength, delay, and duration vary with each repetition. Adds broadband
                    noise, 60 Hz interference, and motion artifacts.
caracteristicas.py  20–450 Hz band-pass filter (FFT) → 8 windows → per window and channel: RMS, MAV, zero crossings,
                    waveform length, energy in 3 bands  (4 × 8 × 7 = 224 values)
modelo.py           softmax logistic regression in pure numpy (normalization, 600 gradient steps, L2)
treinar.py          training (seed 0, varying noise 0–0,8) × separate test set (seed 1) → accuracy, matrix, curve
painel.py           http.server (stdlib) + static/index.html (canvas, no CDN). API: /api/estado, /api/dizer, /api/zerar
sensor_real.py      optional adapter: Arduino over serial (4 values per line), record/train/test
```

### Measured results (16/12/2026, Linux, Python 3.12, numpy)

12 phrases · 480 training examples · 240 separate test examples.

| Test noise | 0 | 0,25 | 0,5 | 1 | 1,5 | 2 | 3 | 4 |
|---|---|---|---|---|---|---|---|---|
| Accuracy | 100% | 100% | 100% | 99% | 93% | 59% | 26% | 16% |

Test accuracy at a noise level of 0,2 was **100%** (240 out of 240). Random guessing yields 8,3%.
**Note** that the simulated data are easy to separate. These results apply only to the simulation.

### Tests (`tests/test_kit.py`, 10 cases)

signal shape · phrase count (8–20) · filter removes low frequencies · feature shape · separate training and test
sets · accuracy ≥ 85% at low noise · accuracy drops by more than 30 percentage points at noise level 4 · confusion
matrix totals match the test set size · sensor adapter reads lines and ignores malformed input · dashboard responds
to page, state, and speak requests.

### Files

```
voz_silenciosa/  __init__.py (phrases, sample rate)  sinais.py  caracteristicas.py  modelo.py  treinar.py  painel.py
                 sensor_real.py  static/index.html
tests/test_kit.py   docs/sensor-real.md   guia/ (GitHub Pages site)   PLAYBOOK.md   FALHAS.md
```

## Where to download

Get the kit by cloning the repository at https://github.com/linnoff88-dev/arckhe-voz-silenciosa with `git clone`.

## License

MIT. See [LICENSE](LICENSE). ARCKHÉ AI · https://arckhe