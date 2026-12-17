# PLAYBOOK — Voz silenciosa, da pasta vazia ao painel falando

> Dados simulados — não lê músculo de verdade; não é dispositivo médico.

## 1. O que você vai construir

Um kit que gera sinais de músculo (EMG) **simulados** de 4 canais, reconhece qual de 12 frases curtas a pessoa
"disse em silêncio" e fala o resultado pela voz do navegador. Tudo em Python puro + numpy, no seu computador.
No fim você tem: um comando que treina e mede (`treinar`), um painel local (`painel`) e 10 testes passando.

```mermaid
flowchart LR
  A[sinais.py<br>EMG simulado 4×1000/s] --> B[passa-faixa 20–450 Hz]
  B --> C[8 janelas]
  C --> D[RMS · MAV · ZC · WL · 3 energias]
  D --> E[softmax numpy]
  E --> F[frase + confiança]
  F --> G[painel: canvas + speechSynthesis pt-BR]
```

## 2. Antes de começar

- Python 3.10+ (testado com 3.12 no Linux Ubuntu, 16/12/2026), `numpy`, `pytest`.
- Um navegador moderno (Chrome, Edge, Firefox) para o painel e a voz.
- Custo: zero. Sem API, sem GPU, sem modelo para baixar, sem internet depois do `pip install`.

## 3. A árvore final

```
voz-silenciosa/
├── voz_silenciosa/
│   ├── __init__.py          frases, taxa (1000/s), canais (4), duração (1,2 s)
│   ├── sinais.py            gera o EMG simulado (assinatura por frase + variação + ruído)
│   ├── caracteristicas.py   filtro passa-faixa, janelas e as 7 medidas por janela
│   ├── modelo.py            regressão logística softmax, acerto, matriz de confusão
│   ├── treinar.py           treino × teste separados, curva de ruído, grava saida/
│   ├── painel.py            servidor http.server + API /api/estado /api/dizer /api/zerar
│   ├── sensor_real.py       adaptador opcional para Arduino + módulo EMG (serial)
│   └── static/index.html    painel (canvas, sem CDN, voz do navegador)
├── tests/test_kit.py        10 testes
├── conftest.py              vazio: deixa o pytest achar o pacote
├── docs/sensor-real.md      peças e segurança do sensor real
├── requirements.txt         numpy, pytest
└── saida/                   (gerada) modelo.npz, relatorio.json
```

## 4. Passos

### Passo 1 — Pasta e dependências · 🧠 você

```bash
mkdir -p ~/projetos/arckhe-voz-silenciosa/{voz_silenciosa/static,tests,docs} && cd ~/projetos/voz-silenciosa
printf 'numpy>=1.22\npytest>=7\n' > requirements.txt && pip install -r requirements.txt
touch conftest.py
```
Conferência: `python3 -c "import numpy; print(numpy.__version__)"` → um número de versão.

### Passo 2 — Constantes e frases · 🧠 você

`voz_silenciosa/__init__.py` (arquivo completo):

```python
__version__ = "0.1.0"
TAXA = 1000        # amostras por segundo
CANAIS = 4         # sensores
DURACAO = 1.2      # segundos por exemplo
FRASES = ["sim", "não", "água", "ajuda", "estou bem", "obrigado",
          "dor", "banheiro", "frio", "calor", "chama alguém", "quero dormir"]
```
Conferência: `python3 -c "from voz_silenciosa import FRASES; print(len(FRASES))"` → `12`.

### Passo 3 — Gerador de EMG simulado · 🤖 Claude Code/Codex

Arquivo: `voz_silenciosa/sinais.py` (no repo). O trecho que importa:

```python
def assinatura(indice):                      # fixa por frase (semente 1000+indice)
    rng = np.random.default_rng(1000 + indice)
    nseg = int(rng.integers(2, 5))           # 2 a 4 rajadas, como sílabas
    ...                                      # cada rajada: início, duração, força por canal, faixa de Hz
def gerar_exemplo(indice, ruido=0.2, rng=None):
    escala = rng.lognormal(0.0, 0.25)        # dia mais forte ou mais fraco
    ganho = rng.lognormal(0.0, 0.15, CANAIS) # eletrodo fora do lugar
    atraso = rng.uniform(-0.06, 0.06)        # começou antes ou depois
    ...                                      # rajada = ruído filtrado na faixa × envelope sin²
    sinal += ruido * 0.3 * ruído_branco + ruido * 0.2 * 60Hz + ruido * 0.25 * mexida_lenta
```

Prompt:
```text
Crie voz_silenciosa/sinais.py em numpy puro. Cada frase de FRASES tem uma assinatura fixa (semente 1000+índice):
2 a 4 rajadas com início, duração 0,12–0,30 s, força por canal (4 canais, um sempre 1.0) e uma faixa de frequência
(30–110, 80–200 ou 150–350 Hz). gerar_exemplo(indice, ruido, rng) devolve (4, 1200): cada rajada é ruído branco
filtrado na faixa pela FFT × envelope sin²; cada repetição varia força (lognormal 0,25), ganho por canal (0,15),
atraso ±60 ms e duração ±15%. Some chiado 0,03 e, com ruido>0: ruido*0,3 branco + ruido*0,2 senoide de 60 Hz +
ruido*0,25 senoide lenta 0,5–3 Hz. gerar_conjunto(repeticoes, ruido, semente) aceita ruido número ou faixa (min,max).
```
Conferência: `python3 -c "from voz_silenciosa.sinais import gerar_exemplo; print(gerar_exemplo(0).shape)"` → `(4, 1200)`.

### Passo 4 — Filtro e características · 🤖 Claude Code/Codex

Arquivo: `voz_silenciosa/caracteristicas.py` (no repo, ~40 linhas). Passa-faixa 20–450 Hz zerando a FFT; 8 janelas;
por janela e canal: `log1p(RMS)`, `log1p(MAV)`, cruzamentos por zero (com limiar 0,05), `log1p(comprimento de onda)`
e `log1p` da energia em 20–80, 80–180 e 180–450 Hz → 4 × 8 × 7 = 224 números.

Prompt:
```text
Crie voz_silenciosa/caracteristicas.py em numpy puro: passa_faixa(sinal, 20, 450) pela FFT no último eixo;
janelas(sinal, 8); caracteristicas(sinal) que aceita (4, n) ou (exemplos, 4, n) e devolve RMS, MAV, ZC, WL e
energia em 3 faixas por janela e canal, achatado (224 números por exemplo).
```
Conferência: `python3 -c "from voz_silenciosa.sinais import gerar_conjunto as g; from voz_silenciosa.caracteristicas import caracteristicas as c; print(c(g(1)[0]).shape)"` → `(12, 224)`.

### Passo 5 — Classificador · 🤖 Claude Code/Codex

Arquivo: `voz_silenciosa/modelo.py` (no repo, 60 linhas): classe `Softmax` (normaliza pela média/desvio do treino,
600 passos de gradiente, taxa 0,5, L2 0,001), `probabilidades`, `prever`, `salvar`/`carregar` em `.npz`, e as funções
`acerto` e `matriz_confusao`.

Prompt:
```text
Crie voz_silenciosa/modelo.py: regressão logística multiclasse (softmax) em numpy puro, sem torch. treinar(X, y)
normaliza pelas médias do treino e faz 600 passos de gradiente com L2 1e-3; probabilidades, prever, salvar/carregar
(.npz). Funções acerto(y, p) e matriz_confusao(y, p, classes).
```

### Passo 6 — Treinar e medir · ⚙️ script

Arquivo: `voz_silenciosa/treinar.py` (no repo). Treino com semente 0 e ruído **sorteado de 0 a 0,8** (para o modelo
aprender a frase, não um nível de ruído); teste com semente 1 (dados que o modelo nunca viu); curva em 8 níveis.

```bash
python3 -m voz_silenciosa.treinar
```
Conferência → `Acerto no teste: 100.0%` e a curva caindo (ruído 4 perto de 16%); arquivos `saida/modelo.npz` e
`saida/relatorio.json`.

### Passo 7 — Painel · 🤖 Claude Code/Codex

Arquivos: `voz_silenciosa/painel.py` e `voz_silenciosa/static/index.html` (no repo). Servidor `ThreadingHTTPServer`
em 127.0.0.1:8731; `/api/dizer?ruido=x[&frase=i]` sorteia, gera o sinal, reconhece e devolve frase, confiança, top 3
e o sinal reduzido a 400 pontos por canal. A página desenha os 4 canais no canvas, fala com
`speechSynthesis` (`lang="pt-BR"`) e mostra a faixa "Dados simulados…" no topo.

Prompt:
```text
Crie voz_silenciosa/painel.py só com a biblioteca padrão (http.server) + numpy, porta 8731, que carrega
saida/modelo.npz (ou treina se não existir) e serve static/index.html e a API /api/estado, /api/dizer, /api/zerar.
A página (HTML+JS sem CDN): faixa fixa "Dados simulados — não lê músculo de verdade; não é dispositivo médico.",
canvas com os 4 canais, botão "Dizer em silêncio", frase dita × reconhecida com confiança, voz do navegador pt-BR,
quadro de acerto (teste e sessão), controle de ruído 0–4, curva acerto × ruído e matriz de confusão.
```
```bash
python3 -m voz_silenciosa.painel
```
Conferência → abrir http://127.0.0.1:8731, clicar "Dizer em silêncio": aparece o sinal, a frase e a voz fala.

### Passo 8 — Testes · ⚙️ script

Arquivo: `tests/test_kit.py` (no repo, 10 testes).
```bash
python3 -m pytest -q
```
Conferência → `10 passed`.

### Passo 9 (opcional) — Sensor real · 🧠 você

Leia `docs/sensor-real.md` inteiro antes. Só aparelho a bateria. Depois:
`python3 -m voz_silenciosa.sensor_real gravar --porta /dev/ttyACM0 --frase "água" --vezes 20`, `treinar`, `testar`.

## 5. Agendamento e monitoramento

Não há timer: o kit roda quando você chama. O painel mostra no terminal o endereço; `Ctrl+C` para. O relatório
de cada treino fica em `saida/relatorio.json`.

## 6. Quando der errado

| Sintoma | Causa | Correção |
|---|---|---|
| `OSError: [Errno 98] Address already in use` | outra coisa usa a porta | `python3 -m voz_silenciosa.painel --porta 8800` |
| acerto 100% num ruído e ~35% logo acima | treino feito num só nível de ruído | treinar com ruído sorteado (0 a 0,8), como no passo 6 |
| painel mudo | navegador sem voz pt-BR instalada, ou caixa "falar o resultado" desmarcada | instalar voz pt-BR no sistema; marcar a caixa |
| `ModuleNotFoundError: voz_silenciosa` no pytest | pytest fora da raiz | rodar da raiz com `python3 -m pytest` (o `conftest.py` vazio ajuda) |

## 7. Próximos passos

- Troque `FRASES` (8 a 20) e treine de novo.
- Troque o `Softmax` por um MLP de 1 camada escondida em numpy e compare a curva de ruído.
- Ligue um sensor real (passo 9) e grave os seus próprios exemplos — o modelo simulado não serve para o seu músculo.
