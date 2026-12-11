# Vídeo estilo Vox (colagem animada em código)

Skill para gerar vídeos explicativos no estilo colagem editorial da Vox, renderizados **100% em Python** — sem After Effects, sem gerador de imagem e sem banco de vídeo.

O vídeo inteiro acontece em um único plano contínuo de papel creme (tinta preta, um único destaque amarelo mostarda, recortes 2.5D em stop-motion). Uma câmera 2D desliza entre os blocos no ritmo da narração, com foley sintetizado.

Dois modos de fundo:

- **Quadro editorial / diagrama** — padrão para qualquer tema (economia, IA, negócios, sociologia, cultura, comparativos, notícias): grade pontilhada, eixos, linha do tempo e zonas temáticas no papel.
- **Mapa gravado** — quando o roteiro viaja por cidades, estados ou países: costa, fronteiras, hachura e rótulos.

Formatos: **16:9** (`1920×1080`, YouTube/X) ou **9:16** (`1080×1920`, Reels/Shorts/TikTok).

O passo a passo completo (entradas, timing, identidade visual, ritmo e render) está em [`SKILL.md`](SKILL.md).

## Estrutura

```
SKILL.md          especificação da skill (frontmatter name/description + instruções)
scripts/
  atlas.py        plano de fundo em 4 níveis de mip (mapa ou quadro editorial)
  figures.py      recortes desenhados em código (ícones, gráficos, documentos)
  lib.py          papel, halftone, tinta, pincel amarelo e tipografia
  mapscene.py     keyframes de câmera e elementos de cada beat
  render.py       2 workers, segmentos ffmpeg, foley e mux final
  scene.py        leitor de timing, cards FIG. 0N, etiquetas e SFX
  timing.py       trechos de fala → frames por palavra (timing.json)
```

Cada vídeo novo copia `scripts/*.py` para uma pasta própria e adapta `timing.py`, `atlas.py`, `figures.py` e `mapscene.py`. Os outros arquivos costumam ficar como estão (ajuste a resolução em `lib.py` e `render.py` no formato 9:16).

## Requisitos

- Python 3
- `numpy`
- `opencv-python`
- `Pillow`
- `ffmpeg` no `PATH`

```bash
pip install numpy opencv-python Pillow
```

### Fontes

Na pasta do vídeo (a cópia de trabalho, não este repositório), baixe as cinco fontes do Google Fonts para `fonts/`:

```bash
mkdir -p fonts && cd fonts && B=https://raw.githubusercontent.com/google/fonts/main
curl -sfL -o caslon.ttf "$B/ofl/librecaslontext/LibreCaslonText%5Bwght%5D.ttf"
curl -sfL -o caslon_i.ttf "$B/ofl/librecaslontext/LibreCaslonText-Italic%5Bwght%5D.ttf"
curl -sfL -o marker.ttf "$B/apache/permanentmarker/PermanentMarker-Regular.ttf"
curl -sfL -o elite.ttf "$B/apache/specialelite/SpecialElite-Regular.ttf"
curl -sfL -o anton.ttf "$B/ofl/anton/Anton-Regular.ttf"
```

`fonts/`, `atlas_cache/`, `out/`, `vo.mp3`, `vo.wav` e `timing.json` ficam fora do git (veja `.gitignore`).

## Como instalar e usar

A skill é portátil: só `SKILL.md` e `scripts/`, com caminhos relativos a este repositório. Não há pastas locais de máquina.

**Claude (Skills)** — compacte `SKILL.md` e a pasta `scripts/` na raiz de um `.zip` (os dois no mesmo nível) e importe como skill personalizada. O frontmatter `name` e `description` já está no `SKILL.md`.

**Cursor** — copie este repositório, ou apenas `SKILL.md` + `scripts/`, para `.cursor/skills/vox-collage/` do projeto (ou para a pasta de skills do usuário). O `SKILL.md` precisa ficar na raiz da skill, com `scripts/` ao lado.

**Grok Bot** — adicione `SKILL.md` e `scripts/` ao pacote de skills, mantendo `scripts/` ao lado de `SKILL.md`.

Para produzir um vídeo:

1. Copie `scripts/*.py` para uma pasta nova (ex.: `videos/meu-tema/`).
2. Coloque a narração como `vo.mp3` e as fontes em `fonts/`.
3. Siga o `SKILL.md`: tabela de beats, `timing.json`, fundo, recortes, câmera e `python3 render.py`.

`scene.py` lê `timing.json` na mesma pasta. Gere esse arquivo com `timing.py` antes de renderizar.
