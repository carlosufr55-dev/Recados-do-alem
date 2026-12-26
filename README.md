# 🔮 Recados do Além

Jogo de caça às entidades que roda direto no navegador do celular ou do
computador — sem instalar nada. São **30 entidades** (fantasmas do folclore,
vampiros, bruxos, feiticeiros, curandeiros, magos, deuses nórdicos, sereias e
outros), cada uma com imagem, história e **voz própria gravada** em
**português, español e English**.

Uma entidade fica escondida de cada vez e foge da sonda quando você chega
perto. Capture todas, ouça o recado de cada uma, consulte os **16 oráculos**
(incluindo tarô, runas, sonhos, conchas e os oráculos digitais), crie a sua
pergunta, ganhe moedas pro **Mercado do Além** e abra o **grimório com 300
simpatias, banhos, pedras, cristais e números mágicos** — 10 de cada entidade.

## Como jogar localmente

Abra o `index.html` no navegador, ou sirva a pasta:

```bash
python3 -m http.server 8000
# depois abra http://localhost:8000
```

## Como publicar no GitHub Pages (link público)

1. Crie um repositório novo no GitHub (ex.: `recados-do-alem`), público.
2. Suba **todo o conteúdo desta pasta** pra branch `main`
   (`index.html`, `assets/`, `README.md`, `.github/`).
3. No repositório, vá em **Settings → Pages** e em
   **Build and deployment → Source** escolha **GitHub Actions**.
4. A cada push na `main`, o workflow `.github/workflows/pages.yml`
   publica o jogo automaticamente.
5. O link fica no formato
   `https://SEU-USUARIO.github.io/recados-do-alem/` —
   é esse link que você posta no TikTok, Instagram e WhatsApp.

> Alternativa sem workflow: em **Settings → Pages → Source**, escolha
> **Deploy from a branch**, branch `main`, pasta `/ (root)`. Também funciona,
> porque o jogo é só `index.html` + `assets/`.

## Estrutura

- `index.html` — o jogo inteiro (telas, caçada, oráculos, mercado, grimório)
- `assets/` — imagens das entidades, textos nos 3 idiomas
  (`idiomas.js`, `respostas.js`, `simpatias.js`) e os pacotes de voz
  (`voice/pt-*.m4a`, `voice/es-*.m4a`, `voice/en-*.m4a`, com o índice
  de cada fala em `voice-index.js`)

## Monetização (quando quiser)

Com o link público no ar, dá pra cadastrar o site no Google AdSense e
colar o código de anúncio no `<head>` do `index.html`. A divulgação em
vídeos curtos (TikTok/Reels/Shorts) caçando uma entidade e ouvindo o
recado dela é o que traz visita pro link.

---

Feito com carinho. Você só se preocupa em caçar — do resto, o além cuida. 👻
