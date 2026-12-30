---
title: Sobre o Meu Metrônomo
date: 2026-10-05T15:23:45-03:00
description: "O que é o Meu Metrônomo, por que ele existe, como funciona por dentro e como entrar em contato para tirar dúvidas, relatar um erro ou sugerir melhorias."
sitemap:
  priority: 0.4
  changefreq: monthly
---

O **Meu Metrônomo** é um metrônomo online gratuito, em português, feito para ser aberto e usado em segundos: sem cadastro, sem instalação, sem anúncios que cobrem a tela. Funciona em qualquer navegador moderno, no computador ou no celular.

## Por que ele existe

Quem estuda um instrumento precisa de um metrônomo todos os dias. Os aplicativos para celular costumam pedir instalação, permissões e assinatura para liberar funções básicas. Muitos metrônomos de sites são lentos, cheios de propaganda ou têm cliques imprecisos. O Meu Metrônomo nasceu para resolver isso com uma página leve, que carrega rápido, marca o tempo com precisão e tem só o que um músico usa de verdade: BPM, batidas por compasso, acento, subdivisões, Tap BPM, temporizador, trainer de velocidade e compassos mudos. Com o tempo, o site ganhou outras [ferramentas](/ferramentas/) que o músico precisa na mesma sessão: afinador, diapasão, calculadora de delay, conversor de compassos, treino de ritmo e treino de ouvido.

## Como ele funciona

O metrônomo roda inteiramente no seu navegador. Os cliques são gerados pela **Web Audio API**, agendados pelo relógio de áudio do próprio navegador, que é muito mais preciso do que os temporizadores comuns de JavaScript. Por isso o pulso não oscila mesmo quando a página fica aberta por muito tempo. Nenhum dado sai do seu dispositivo: as únicas informações guardadas, no armazenamento local do navegador, são a preferência de tema e os ajustes e presets do metrônomo. O afinador analisa o som do microfone no próprio aparelho, sem gravar nem enviar nada.

O site é gerado com o [Hugo](https://gohugo.io/) e o código-fonte é aberto, disponível em [github.com/fgbona/meumetronomo.com.br](https://github.com/fgbona/meumetronomo.com.br). Sugestões, correções e relatos de problemas são bem-vindos por lá.

## Os artigos

Além da ferramenta, o site reúne artigos práticos sobre estudo com metrônomo, escritos para quem toca violão, bateria, piano ou qualquer outro instrumento. O objetivo é responder às dúvidas que aparecem na sala de estudo: por que começar devagar, como subir o andamento, o que são as subdivisões, qual BPM usar em cada estilo. Comece pelo artigo [Como estudar com metrônomo](/como-estudar-com-metronomo/) ou pelo [guia de andamentos](/andamentos/).

## Como o site se mantém

O Meu Metrônomo é um projeto independente, mantido no tempo livre. Para cobrir os custos de servidor e domínio, o site exibe anúncios do Google AdSense em posições que não atrapalham o uso do metrônomo. Veja a [Política de Privacidade](/privacidade/) para saber como os anúncios e as estatísticas de acesso funcionam.

## Contato

Encontrou um erro, tem uma sugestão ou quer propor um artigo? Escreva para **contato@meumetronomo.com.br** ou abra uma *issue* no repositório do GitHub.
