---
name: Vídeo estilo Vox (colagem animada em código)
description: >-
  Use ao criar ou adaptar vídeos explicativos em código no estilo colagem
  editorial Vox (papel creme, tinta preta, destaque amarelo com halftone,
  recortes 2.5D em stop-motion, câmera contínua e foley) para qualquer roteiro —
  seja em quadro/diagrama editorial ou em mapa.
---
# Vídeo estilo Vox (colagem animada em código)

Transforma um roteiro e uma narração em um vídeo explicativo estilo colagem editorial Vox, desenhado 100% em código (sem After Effects, sem gerador de imagem e sem banco de vídeo). O vídeo inteiro acontece em um único grande plano contínuo de papel — seja um **quadro editorial/diagrama** (para qualquer assunto) ou um **mapa gravado** (quando o roteiro viaja por lugares) — com uma câmera 2D que desliza entre os blocos enquanto recortes, números, setas e anotações entram na batida da voz.

O motor base reutilizável fica em `scripts/`, ao lado deste `SKILL.md` (adapte uma cópia em uma pasta nova por projeto, nunca comece do zero).

## 1. Entradas e alinhamento inicial

1. Peça ao usuário:
   - **Roteiro** (texto exato, idealmente 1 frase curta por beat; 25–45 s funcionam melhor para ritmo rápido, mas pode ser maior).
   - **Áudio da narração** (`vo.mp3` ou `.wav`, gravado pelo usuário ou gerado em TTS como ElevenLabs). Se ainda não tiver o roteiro ou o áudio, ajude a escrever o roteiro em beats curtos primeiro.
   - **Formato:** `1920x1080` (16:9, horizontal — X/YouTube) ou `1080x1920` (9:16, vertical — Reels/Shorts/TikTok/X vertical).
   - **Modo de fundo:**
     - **Quadro editorial / linha do tempo / diagrama** (padrão para qualquer tema: economia, IA, negócios, sociologia, cultura, comparativos, notícias).
     - **Mapa gravado** (quando a história se move geograficamente entre cidades, estados ou países).
   - **Pack de SFX** (opcional). Se o usuário não enviar, o motor sintetiza o foley automaticamente.
2. **Antes de renderizar**, mostre uma tabela curta com os **beats**, o **texto de cada beat**, o **movimento de câmera** e os **elementos visuais** principais, e espere o OK.

## 2. Setup do projeto

Crie uma pasta dedicada para o vídeo (ex.: `videos/<slug>/`), copie os sete arquivos `scripts/*.py` deste repositório para dentro dela, salve o áudio como `vo.mp3` e garanta as 5 fontes do Google Fonts em `fonts/`:

```bash
mkdir -p fonts && cd fonts && B=https://raw.githubusercontent.com/google/fonts/main
curl -sfL -o caslon.ttf "$B/ofl/librecaslontext/LibreCaslonText%5Bwght%5D.ttf"
curl -sfL -o caslon_i.ttf "$B/ofl/librecaslontext/LibreCaslonText-Italic%5Bwght%5D.ttf"
curl -sfL -o marker.ttf "$B/apache/permanentmarker/PermanentMarker-Regular.ttf"
curl -sfL -o elite.ttf "$B/apache/specialelite/SpecialElite-Regular.ttf"
curl -sfL -o anton.ttf "$B/ofl/anton/Anton-Regular.ttf"
```

Dependências: Python 3 com `numpy`, `opencv-python`, `Pillow` e `ffmpeg`. Instale o que faltar.

## 3. Arquitetura dos arquivos

| Arquivo | Função | O que adaptar por vídeo |
|---|---|---|
| `timing.py` | Converte trechos de fala em frames por palavra (`timing.json`) | `SPANS` (via `silencedetect` ou `faster-whisper`) e `BEATS` |
| `atlas.py` | Gera e faz cache do plano de fundo em 4 níveis de mip | No modo mapa: coordenadas, costas, fronteiras, cidades e região em amarelo. No modo quadro editorial: grade pontilhada, eixos, divisões de seção, linha do tempo ou zonas temáticas no papel `#EFEBE3` |
| `figures.py` | Recortes desenhados em código (ícones, objetos, gráficos, documentos, personagens estilizados) | Criar os elementos visuais que o roteiro pede |
| `lib.py` | Textura de papel, halftone dos recortes, tinta, pincel amarelo, tipografia e letras de recorte (*ransom*) | Normalmente nada (ajustar resolução se for 9:16) |
| `scene.py` | Leitor de timing, `cue()`, cards `FIG. 0N`, etiquetas e helpers de SFX | Normalmente nada |
| `mapscene.py` | Keyframes de câmera e cada elemento de cada beat | O roteiro visual completo |
| `render.py` | 2 workers -> segmentos ffmpeg, mixagem de SFX com a voz, mux final | Ajustar resolução (`1920x1080` ou `1080x1920`) e nome do MP4 de saída |

## 4. Sincronização de tempo (Timing)

1. Tente extrair timestamps por palavra com `faster-whisper` primeiro.
2. Se não estiver disponível, rode `ffmpeg -i vo.mp3 -af silencedetect=n=-35dB:d=0.15 -f null -`, mapeie cada trecho de fala às palavras exatas do roteiro e deixe o `timing.py` distribuir as palavras por sílabas.
3. A voz começa no frame 4 (a 30 fps). Cada entrada usa `cue(beat, "palavra", ±frames)` (com `nth=` para palavras repetidas). Cada beat começa 6 frames antes da primeira palavra.

## 5. Identidade visual (manter fiel)

- **Paleta rígida:** papel `#EFEBE3`, tinta `#1D1C20`, **um único destaque** amarelo mostarda `#EDBD2E`, folhas/cards bege `#F1EDE4`. Nada de outras cores e nunca fundo escuro.
- **Plano de fundo contínuo:**
  - *Modo Quadro Editorial:* papel `#EFEBE3` com granulação sutil, grade pontilhada leve, divisórias ou linhas de tempo tracejadas, e áreas destacadas pintadas de amarelo (multiplicado a 90% com varredura animada na palavra-chave).
  - *Modo Mapa:* oceano com 4 linhas paralelas à costa (8/19/32/48 px) + linhas onduladas a cada 22 px; terra com hachura a cada 22 px; região principal com hachura cruzada a cada 13 px; costa 6 px; fronteiras tracejadas; grade pontilhada de 10°; rosa dos ventos; rótulos em Caslon itálico.
- **Animação *on twos*:** cada peça tem leve *boil* (±1.5 px / ±0.4° a cada 8 frames) e entra com **tapa/slap** (`1.1 -> 0.98 -> 1.0`), nunca *fade*.
- **Tipografia com papéis fixos:**
  - Card de título no canto superior esquerdo (folha bege, etiqueta `FIG. 0N`, Caslon digitada 1 letra/frame, anotação opcional em marcador).
  - Etiquetas em papel amarelo: `Special Elite`.
  - Comentários/piadas/setas à mão: `Permanent Marker`.
  - Números fortes e palavras de impacto: *ransom letters* (`Anton`, entrando a cada 3–4 frames).
- **Traços de tinta:** desenhados no espaço da tela a partir dos pontos projetados (espessura constante de 5–6 px), revelados ao longo do caminho em 8–15 frames, com 3 variações de *jitter* alternando a cada 8 frames.
- **Recortes 2.5D:** formas em tons de cinza -> halftone 45° (5 px a 34%) -> borda branca de tesoura (7 px) -> sombra suave. Elementos em movimento seguem o spline da seta.
- **Proibido:** outras cores fora da paleta, fotos ou rostos de pessoas reais, logos de marcas, legendas queimadas estilo TikTok, fatos inventados e qualquer trecho parado onde nada se move.

## 6. Ritmo e estrutura visual

- **1 frase = 1 movimento de câmera** (pan ou zoom com *easing* suave, sem cortes secos).
- Alterne planos abertos (visão geral do quadro/tema/mapa) com closes nos detalhes (números, gráficos, objetos ou cidades) para manter energia.
- Use o destaque amarelo, os números em *ransom letters* e as notas manuscritas para enfatizar a virada, o dado principal ou o humor do roteiro.
- Segure ~1,3 s após a última palavra antes de encerrar.

## 7. Loop de construção e revisão

1. Edite `timing.py` e gere `timing.json`.
2. Adapte `atlas.py` (fundo), `figures.py` (recortes) e `mapscene.py` (câmera e beats). Sempre apague `atlas_cache/` quando mudar o fundo.
3. Renderize 10–12 quadros-chave em uma **folha de contato (contact sheet)** e olhe a imagem com atenção: corrija sobreposições, texto cortado, áreas vazias e bordas em branco.
4. Rode `python3 render.py` para gerar o MP4 e mixar o áudio (foley sintetizado `slap` / `marker` / `type` / `scribble` / `slide` ou pack do usuário a ~0,32x do pico da voz).
5. Faça uma revisão visual do MP4 final (ou contact sheet do MP4) antes de enviar o arquivo pronto ao usuário.

## 8. Cuidados técnicos (gotchas)

- Sempre desenhe margem extra no fundo (no mapa, pelo menos 25° além de qualquer enquadramento; no quadro editorial, margem ampla em todos os lados) para nunca vazar borda vazia no zoom ou pan.
- Dê um `until` para todo elemento, senão etiquetas de um beat colidem com o próximo.
- Verifique notas fixadas nas duas posições de câmera quando a câmera se move durante o mesmo beat.
- O passe de giz/crayon precisa mesclar com `max()`, senão tinta e pincel ficam translúcidos.
- Calcule a altura do card de título pela quantidade de linhas do texto.
- Todo número, data ou fato colocado na tela precisa ser real.
