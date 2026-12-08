# Solvere Energia — site demonstrativo

Site estático (HTML, CSS e JavaScript puros). Não precisa instalar nada nem rodar build.

## Estrutura
- `index.html` — a página completa
- `video/abertura.mp4` — vídeo da abertura em 1920x1080 (computadores e telas horizontais)
- `video/abertura-vertical.mp4` — o mesmo vídeo recortado na vertical (tablets em pé)
- `video/abertura-mobile.mp4` — recorte 3:4 em 810x1080 para celulares (telas com menos de 700px de largura); ocupa só a parte de cima da tela
- `img/abertura-mobile-inicio.jpg` e `img/abertura-mobile-final.jpg` — primeiro e último quadro do vídeo do celular (capa enquanto carrega e imagem fixa para quem pede menos movimento)
- `img/` — imagens das seções e quadros de espera da abertura
- `vercel.json` — cache do vídeo na Vercel

## Como a abertura funciona
O vídeo começa sozinho ao abrir a página (sem som, como exigem os navegadores para tocar automaticamente)
e roda em loop contínuo: os textos aparecem sincronizados com ele e, no fim, a tela escurece suavemente e volta
do amanhecer para a madrugada, sem corte seco. Não há botão de reiniciar. O botão "Assistir abertura" só aparece
se o navegador bloquear a reprodução automática (por exemplo, iPhone em modo de economia de energia).

## Visualizar no computador
Use a extensão **Live Server** do VS Code (botão direito em `index.html` > Open with Live Server).

## Publicar na Vercel
Framework Preset: **Other**, sem Build Command nem Output Directory.

## Trocar o vídeo de abertura (vídeo 1920x1080)
    ffmpeg -i novo.mp4 -an -c:v libx264 -preset slow -crf 24 -pix_fmt yuv420p -movflags +faststart video/abertura.mp4
    ffmpeg -i novo.mp4 -an -vf "crop=760:1080:810:0" -c:v libx264 -preset slow -crf 22 -pix_fmt yuv420p -movflags +faststart video/abertura-vertical.mp4

Vídeo e quadros do celular (recorte 810x1080 a partir de x=785):

    ffmpeg -y -i video/abertura.mp4 -an -vf "crop=810:1080:785:0" -c:v libx264 -preset slow -crf 24 -pix_fmt yuv420p -movflags +faststart video/abertura-mobile.mp4
    ffmpeg -y -i video/abertura.mp4 -frames:v 1 -vf "crop=810:1080:785:0" -q:v 3 img/abertura-mobile-inicio.jpg
    ffmpeg -y -sseof -0.1 -i video/abertura.mp4 -frames:v 1 -vf "crop=810:1080:785:0" -q:v 3 img/abertura-mobile-final.jpg

(A versão atual foi gerada a partir do original 1080p de maior qualidade em vez de `video/abertura.mp4`; troque a entrada se tiver um original melhor.)

Empresa fictícia. Site demonstrativo.
