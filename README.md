# NP5 · Emulador Nord Piano 5

Emulação educacional do painel e da arquitetura sonora do **Nord Piano 5** rodando
inteiramente no navegador, em **um único arquivo `index.html`**, usando apenas a
**Web Audio API** — sem samples, sem dependências, sem build. Todos os timbres são
gerados por síntese em tempo real (aditiva, subtrativa, FM e modelagem de ruído).

> Projeto educacional sem vínculo com a Clavia. "Nord" é marca da Clavia DMI AB.
> Nenhum sample ou software da Clavia (ou da Apple/GarageBand) é utilizado.

---

## Como executar

Não há build nem servidor obrigatório:

1. **Local:** abra `index.html` em um navegador moderno (Chrome/Edge recomendados;
   Safari e Firefox funcionam, mas sem Web MIDI no Firefox).
2. **Servidor local (opcional):** `python3 -m http.server` na pasta do projeto e
   acesse `http://localhost:8000`.
3. **GitHub Pages:** publique o repositório e acesse o `index.html`.

Clique em **Ligar** na tela inicial (o áudio só pode iniciar após um gesto do
usuário) e toque no teclado da tela, no teclado do computador ou via MIDI.

---

## Arquitetura de som

Fiel à estrutura do Nord Piano 5 real: duas seções de instrumento com duas
camadas cada, somadas em um barramento que passa pela cadeia de efeitos.

```
Piano A ─┐
Piano B ─┤
Synth A ─┼─► Mod (Chorus 1/2 · Flanger · Phaser)
Synth B ─┘        │
                  ▼
             Delay (ping-pong opcional)
                  │
                  ▼
             Reverb (Booth · Room · Stage · Hall · Cathedral)
                  │
                  ▼
             EQ 3 bandas ─► Compressor ─► Master
```

### Seção Piano (2 camadas A/B)

| Categoria | Modelos | Síntese |
|---|---|---|
| Grand | Velvet Grand, Concert Grand | aditiva (7 parciais com inarmonicidade) |
| Upright | Saloon Upright, Mellow Upright | aditiva, decay curto |
| Electric | Mk I Tines, Mk V Bright, Reed 200 | FM 2 operadores + transiente de "tine" |
| Clav | Funk Clav D | saw + bandpass + damper |
| Harpsi | French Harpsi | saws desafinadas + highpass |
| Digital | FM Digital EP | FM com razão 3.58 |

Recursos: **Timbre** (Soft/Mid/Bright, ou Dyno 1/2 nos elétricos),
**Advanced String Resonance** (ressonância simpática via convolução, reforçada
com o pedal), **Soft Release**, **Pedal Noise** e **Layer Detune**.

### Seção Sample Synth (2 camadas A/B)

Attack, Decay/Release, Octave, filtro Timbre (Soft/Bright), **Unison** (até 4
vozes desafinadas por oscilador) e **Tru-Vibrato**. Instrumentos: Symph Strings,
Octave Strings, Analog Pad, Choir Aah, Soft Brass, Marimba, Vibraphone, Wood
Flute — mais os sete timbres do banco B (abaixo).

O motor subtrativo do Sample Synth suporta, por instrumento: múltiplos
osciladores com detune, oscilador extra (mistura saw+square), **ruído no mixer**,
filtro lowpass com **envelope de filtro** (attack lento tipo pad ou decay tipo
pluck), **drive** (waveshaper tanh), **formantes** (bandpass paralelos),
**glide/portamento** e **LFOs** por instrumento (sine/triangle/**sample & hold**)
com destinos pitch, cutoff e amplitude.

### Split e Layer

Cada seção tem zona **Full / Above / Below** com ponto de split em **C4**
(marcado no teclado). Qualquer combinação das 4 camadas pode soar em layer ou
split.

---

## Programas de fábrica

### Banco A — timbres clássicos do NP5

| Nº | Nome | Conteúdo |
|---|---|---|
| A:11 | White Velvet Grand | grand solo + Hall |
| A:12 | Grand + Symph Strings | layer piano/cordas |
| A:13 | Saloon Upright | upright brilhante + comp |
| A:14 | Mk I Tines Dyno | EP com chorus |
| A:15 | Reed 200 Phased | Wurli + phaser |
| A:16 | Funk Clav | clav + phaser + comp |
| A:21 | Tines & Choir | EP + coro |
| A:22 | Pad Below · Grand Above | split pad/piano |
| A:23 | Vibraphone Dream | vibrafone + delay + pad |
| A:24 | French Harpsi | cravo em oitavas |

### Banco B — presets inspirados na biblioteca GarageBand/Logic Pro

| Nº | Nome | Gesto de performance |
|---|---|---|
| B:11 | Digital Errors | textura glitch: S&H rápido no cutoff, ruído audível, delay curto com feedback alto. Camada de cor, não melódica. |
| B:12 | Orbiting Jupiter | pad Jupiter-8: 2 saws ~12 cents, filtro abrindo em ~1,2 s, chorus profundo, Hall. |
| B:13 | Dusty Strings | string machine Solina: saw+square, ensemble sempre ligado, drive sutil, ruído de fundo. |
| B:14 | Oak Piano Dream | híbrido: piano FM percussivo (camada Piano) + pad em nível baixo (camada Synth), reverb Cathedral. |
| B:15 | 70s Analog Lead | lead Minimoog: 3 saws, resonance alta, pluck de filtro, glide 60 ms, drive; vibrato via CC1/aftertouch. |
| B:16 | Epic Syn Strings | cordas cinematográficas: attack 600 ms, release 2,5 s, Unison 3, Cathedral 40%. Dinâmica via CC11. |
| B:21 | Jitter Strings | cordas com S&H em pitch (±7 cents) e amplitude (±20%) — tremolo assimétrico; attack 200 ms. |
| B:22 | Airways | pad de formantes: 2 picos BP (~780/1150 Hz), sopro de ruído, LFO 0,15 Hz varrendo o filtro, reverb muito longo. |

Os parâmetros completos de referência dos 8 presets do banco B — em formato de
engine genérico (OSC1/OSC2, mixer, filtro, ENV1/ENV2, LFO1, vozes, FX), com
valores numéricos concretos, campo `notes` e `midiMap` — estão em
[`presets/garageband-factory-bank.json`](presets/garageband-factory-bank.json).

#### Filtro 12 dB vs 24 dB

O `BiquadFilterNode` lowpass do Web Audio tem slope de **12 dB/oct**. O JSON de
referência assume **LP24** em *Orbiting Jupiter*, *70s Analog Lead* e *Epic Syn
Strings*; no engine os cutoffs desses timbres já foram compensados (~30–40% mais
baixos, Q ~15–20% maior, excursão de envelope maior). Se o seu filtro for de
24 dB reais, use os valores do JSON sem compensação. O comentário técnico
correspondente está no código, junto à definição dos instrumentos do banco B em
`index.html` (array `SYNTH_INSTS`).

#### Limitações e aproximações declaradas

- **Hard sync de osciladores** não existe no Web Audio → *Digital Errors*
  aproxima com detune alto (35 cents) + S&H no pitch + resonance alta.
- **PWM** não é nativo → pulse é aproximado por square fixo (*Dusty Strings*).
- **Mono legato / last-note priority** não implementado → o glide do *70s Analog
  Lead* é portamento por camada, mas o preset continua polifônico; toque em
  estilo monofônico.
- **Ensemble de 3 fases** aproximado pelo Chorus 1 (2 linhas moduladas) em
  amount alto.
- **Stereo width dedicado** não existe → aproximado com Unison + Chorus.
- Onde a arquitetura pede 2 LFOs ou 2 filtros (jitter assimétrico, 2 formantes),
  o engine usa nós extras internamente e o JSON documenta isso em `limitations`.

---

## Controles e atalhos

| Ação | Como |
|---|---|
| Tocar | toque/mouse no teclado (mais perto da borda inferior = mais forte); deslize = glissando; multitoque = acordes |
| Notas no teclado do computador | <kbd>A</kbd>–<kbd>;</kbd> (linha de baixo = brancas, linha de cima = pretas) |
| Oitava do teclado | <kbd>Z</kbd> / <kbd>X</kbd> ou botões ◀ ▶ |
| Sustain | <kbd>Espaço</kbd>, botão **Sustain** ou pedal MIDI (CC64) |
| Programas | ▲/▼ Prog |
| Demo | ▶ Demo (progressão I–vi–IV–V no programa atual) |
| Gravação | ● Rec — grava a saída master e baixa `.webm`/`.m4a` ao parar |
| Tela cheia | ⛶ |
| Ajuda | ? |

**KB Touch** alterna 3 curvas de dinâmica. As configurações ficam salvas em
`localStorage`.

## MIDI

Conecte um teclado MIDI (Chrome/Edge; requer HTTPS ou `localhost`/arquivo local):

| Mensagem | Destino |
|---|---|
| Note On/Off + velocity | notas (com curva KB Touch) |
| CC64 (sustain) | pedal, incluindo reforço da String Resonance |
| CC1 (mod wheel) | profundidade de vibrato (0 → ±14 cents) |
| CC11 (expression) | volume de expressão (25%–100% do master) |
| Channel aftertouch | vibrato (mesmo destino do CC1; vence o maior valor) |

Os `midiMap` do JSON descrevem o destino *pretendido* de cada preset; o engine
implementa o mapeamento global acima (vibrato/expressão), que cobre os casos de
uso principais (vibrato do lead B:15, dinâmica das cordas B:16/B:21).

## Estrutura do projeto

```
├── index.html                            # app completo (UI + engine Web Audio)
├── presets/
│   └── garageband-factory-bank.json      # referência dos 8 presets do banco B
└── README.md
```

## Tecnologias

- **Web Audio API** — OscillatorNode, BiquadFilterNode, ConvolverNode (reverbs e
  ressonância de cordas por impulso sintético), WaveShaperNode (drive),
  AudioBufferSourceNode (ruído e LFO sample & hold), DynamicsCompressorNode,
  StereoPannerNode (delay ping-pong).
- **Web MIDI API** — entrada de notas, pedal e controladores.
- **MediaRecorder** — gravação da saída master.
- HTML/CSS/JS puros, sem dependências.
