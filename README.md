# 🤫 Voz silenciosa

[![Voz silenciosa](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-voz-silenciosa/guia/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

> **Dados simulados — não lê músculo de verdade; não é dispositivo médico.**

## O que é

Voz silenciosa é um kit educativo que mostra, passo a passo, como um computador pode "ouvir" uma frase que a pessoa
só articula, sem som. Ele cria sinais de músculo (EMG, a eletricidade que o músculo solta quando se mexe)
**simulados** em 4 canais, limpa o sinal, mede o que importa e um classificador pequeno adivinha a frase, que o
navegador fala em voz alta. Serve para estudante, professor e curioso entender o caminho do sinal até a voz. Precisa
só de Python 3 e numpy; roda no seu computador, sem internet e sem baixar modelo de IA.

📖 **Guia de uso:** https://linnoff88-dev.github.io/arckhe-voz-silenciosa/guia/ · 🛠️ **Construir do zero:** [PLAYBOOK.md](PLAYBOOK.md)

**Inspiração:** a notícia do protótipo *Silent Voice*, de quatro estudantes da Universidade McGill, que lê músculos
do rosto e movimento da boca para falar por quem perdeu a voz (https://mcgill.ca/x/5vy). **O trabalho é deles.** Este
kit é uma simulação educativa nossa, que não reproduz nem usa o sistema deles.

**Pedido para colar na sua IA (Claude Code, Codex…):**

```text
Clone https://github.com/linnoff88-dev/arckhe-voz-silenciosa, instale numpy e pytest, rode os testes,
rode "python3 -m voz_silenciosa.treinar" e me explique o acerto e a curva de ruído.
Depois abra o painel com "python3 -m voz_silenciosa.painel" e me diga o endereço.
```

---

## O processo, do início ao fim (6 passos)

🧠 = sessão (você, ou você com a IA) · ⚙️ = script (zero token) · 🤖 = `claude -p` curto (opcional)

| # | Passo | Comando / o que acontece | Quem |
|---|---|---|---|
| 1 | Baixar | `git clone https://github.com/linnoff88-dev/arckhe-voz-silenciosa && cd voz-silenciosa && pip install -r requirements.txt` | 🧠 |
| 2 | Conferir | `python3 -m pytest -q` → `10 passed` (gera dados, treina, mede acerto, testa o painel) | ⚙️ |
| 3 | Treinar e medir | `python3 -m voz_silenciosa.treinar` → gera treino e teste **separados**, treina, mostra acerto, curva de ruído e matriz de confusão; grava `saida/modelo.npz` e `saida/relatorio.json` | ⚙️ |
| 4 | Abrir o painel | `python3 -m voz_silenciosa.painel` → http://127.0.0.1:8731 (sinal ao vivo, botão "Dizer em silêncio", voz do navegador, quadro de acerto, controle de ruído) | ⚙️ |
| 5 | Explicar (opcional) | `claude -p "leia saida/relatorio.json e explique em 5 frases simples o acerto e a curva de ruído"` | 🤖 |
| 6 | Sensor real (opcional) | ler [docs/sensor-real.md](docs/sensor-real.md) (segurança: só aparelho a bateria) e usar `python3 -m voz_silenciosa.sensor_real gravar/treinar/testar` | 🧠 |

## Instalação técnica

**Precisa:** Python 3.10+ e `numpy` (testes: `pytest`). Testado em Linux (Ubuntu, Python 3.12). Custo: zero, sem API
e sem modelo para baixar. A voz é a do navegador (Web Speech API, `speechSynthesis`, pt-BR); o som depende das vozes
instaladas no seu sistema.

**Porta:** o painel usa `8731` por padrão. Ocupada? `python3 -m voz_silenciosa.painel --porta 8800`.

**Modo demonstração:** `http://127.0.0.1:8731/?demo=6&ruido=0.25` aperta o botão 6 vezes sozinho (sem voz).

### Como funciona por dentro

```
sinais.py           4 canais × 1000 amostras/s × 1,2 s; cada frase tem 2–4 "rajadas" fixas (força por canal,
                    faixa de frequência); cada repetição varia força, atraso e duração; ruído largo + 60 Hz + mexida
caracteristicas.py  passa-faixa 20–450 Hz (FFT) → 8 janelas → por janela e canal: RMS, MAV, cruzamentos por zero,
                    comprimento de onda, energia em 3 faixas  (4 × 8 × 7 = 224 números)
modelo.py           regressão logística softmax em numpy puro (normaliza, 600 passos de gradiente, L2)
treinar.py          treino (semente 0, ruído variado 0–0,8) × teste separado (semente 1) → acerto, matriz, curva
painel.py           http.server (stdlib) + static/index.html (canvas, sem CDN); API /api/estado, /api/dizer, /api/zerar
sensor_real.py      adaptador opcional: Arduino pela serial (4 números por linha), gravar/treinar/testar
```

### Medido (16/12/2026, Linux, Python 3.12, numpy)

12 frases · treino 480 exemplos · teste separado 240 exemplos.

| Ruído do teste | 0 | 0,25 | 0,5 | 1 | 1,5 | 2 | 3 | 4 |
|---|---|---|---|---|---|---|---|---|
| Acerto | 100% | 100% | 100% | 99% | 93% | 59% | 26% | 16% |

Acerto no teste com ruído 0,2: **100%** (240 de 240). Chute ao acaso: 8,3%.
**Atenção:** os dados são simulados e fáceis de separar. O número não diz nada sobre um sensor de verdade.

### Testes (`tests/test_kit.py`, 10 casos)

formato do sinal · quantidade de frases (8–20) · filtro tira frequência baixa · formato das características · treino
e teste separados · acerto ≥ 85% com ruído baixo · acerto cai mais de 30 pontos com ruído 4 · matriz soma o teste ·
adaptador do sensor lê linhas e ignora lixo · painel responde (página, estado, dizer).

### Arquivos

```
voz_silenciosa/  __init__.py (frases, taxa)  sinais.py  caracteristicas.py  modelo.py  treinar.py  painel.py
                 sensor_real.py  static/index.html
tests/test_kit.py   docs/sensor-real.md   guia/ (página do GitHub Pages)   PLAYBOOK.md   FALHAS.md
```

## Onde baixar

Não há instalador: o kit é o repositório https://github.com/linnoff88-dev/arckhe-voz-silenciosa (clone com `git clone`).

## Licença

MIT — veja [LICENSE](LICENSE). ARCKHÉ AI · https://arckhe
