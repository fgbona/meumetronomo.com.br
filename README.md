# Meu Metrônomo

[![Site](https://img.shields.io/badge/Site-meumetronomo.com.br-FF8A00?logo=googlechrome&logoColor=white)](https://meumetronomo.com.br) [![CI](https://github.com/fgbona/meumetronomo.com.br/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/fgbona/meumetronomo.com.br/actions/workflows/ci.yml) ![Estágio](https://img.shields.io/badge/est%C3%A1gio-produ%C3%A7%C3%A3o-2EA44F) ![Licença](https://img.shields.io/badge/licen%C3%A7a-propriet%C3%A1ria-blue)

![Hugo](https://img.shields.io/badge/Hugo-FF4088?logo=hugo&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white) ![CSS](https://img.shields.io/badge/CSS-663399?logo=css&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-5FA04E?logo=nodedotjs&logoColor=white)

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
