# Solvere Energia — site demonstrativo

Site estático (HTML, CSS e JavaScript puros). Não precisa instalar nada nem rodar build.

## Estrutura
- `index.html` — a página completa
- `frames/` — 95 quadros do vídeo de abertura (animação controlada pela rolagem)
- `img/` — imagens das seções

## Visualizar no computador
No VS Code, instale a extensão **Live Server**, clique com o botão direito em `index.html` e escolha **Open with Live Server**.
(Abrir o arquivo com duplo clique também funciona.)

## Publicar na Vercel
1. Crie um repositório no GitHub e envie esta pasta.
2. Na Vercel: **Add New → Project**, importe o repositório.
3. Framework Preset: **Other**. Deixe Build Command e Output Directory em branco.
4. Clique em **Deploy**.

## Trocar o vídeo de abertura
Para usar outro vídeo, gere os quadros com o ffmpeg:
`ffmpeg -i video.mp4 -vf "select='not(mod(n\,2))',scale=1280:-2" -vsync vfr -c:v libwebp -quality 58 frames/f%03d.webp`
Se a quantidade de quadros mudar, ajuste `const N = 95;` no `index.html`.

Empresa fictícia. Site demonstrativo.
