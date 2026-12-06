# Meu Metrônomo

<p align="center">
  <img alt="51%: JavaScript" src="https://img.shields.io/badge/51%25-JavaScript-F7DF1E?style=flat-square">
  <img alt="38%: HTML" src="https://img.shields.io/badge/38%25-HTML-E34F26?style=flat-square">
  <img alt="site: Hugo" src="https://img.shields.io/badge/site-Hugo-FF4088?style=flat-square">
  <img alt="áudio: Web Audio API" src="https://img.shields.io/badge/%C3%A1udio-Web%20Audio%20API-blueviolet?style=flat-square">
  <img alt="testes: jsdom" src="https://img.shields.io/badge/testes-jsdom-blueviolet?style=flat-square">
</p>
<p align="center">
  <img alt="idiomas: pt-BR · en" src="https://img.shields.io/badge/idiomas-pt--BR%20%C2%B7%20en-informational?style=flat-square">
  <img alt="execução: estático · nginx" src="https://img.shields.io/badge/execu%C3%A7%C3%A3o-est%C3%A1tico%20%C2%B7%20nginx-informational?style=flat-square">
  <img alt="licença: proprietária" src="https://img.shields.io/badge/licen%C3%A7a-propriet%C3%A1ria-blue?style=flat-square">
  <img alt="estágio: produção" src="https://img.shields.io/badge/est%C3%A1gio-produ%C3%A7%C3%A3o-green?style=flat-square">
</p>

Metrônomo e ferramentas para músicos em https://meumetronomo.com.br — site estático gerado com [Hugo](https://gohugo.io) (versão padrão, sem SASS).

- `hugo.toml` — configuração
- `content/_index.md` — home (metrônomo); `content/*.md` — artigos (`type: artigo`), ferramentas (`type: ferramenta`, `tool: <nome>`) e páginas institucionais
- `layouts/index.html` + `partials/metronome*.html` — home com o widget do metrônomo
- `layouts/ferramenta/single.html` + `partials/tools/<nome>.html` — páginas de ferramenta (uma por `tool:`)
- `assets/css/style.css` — tema claro/escuro (entra inline no HTML, minificado)
- `assets/js/app.js` — metrônomo: Web Audio com agendamento lookahead, tap BPM, subdivisões, temporizador, trainer de velocidade, compassos mudos, sons, flash, ajustes salvos e presets (localStorage)
- `assets/js/tools.js` — afinador (autocorrelação), gerador de tom, drone, transpositor de cifras, escalas, polirritmia, leitura rítmica, calculadora de delay, conversor, BPM de arquivo (envelope + autocorrelação), treino de ritmo e de ouvido
- `assets/js/figures.js` — figuras rítmicas em SVG (subdivisões do metrônomo e leitura rítmica)
- `assets/js/theme.js` — alternância de tema (em todas as páginas)

Desenvolver: `hugo server` e abrir http://localhost:1313. Publicar: `./deploy.sh` (gera em `public/` e avisa o IndexNow).

Testar: `hugo && npm i --no-save jsdom && node test/smoke.js` (teste de fumaça em jsdom do metrônomo e das ferramentas).
