# MCP do sistema interno

O Claude consulta e preenche o sistema da empresa numa conversa, com o login e as permissões de quem está usando.

![Em uso](https://img.shields.io/badge/status-em%20uso-3c873a) ![Código fechado](https://img.shields.io/badge/c%C3%B3digo-fechado-2b3a55) ![MCP](https://img.shields.io/badge/MCP-servidor%20remoto-d97757) ![Laravel](https://img.shields.io/badge/Laravel-ff2d20?logo=laravel&logoColor=white) ![OAuth 2.1](https://img.shields.io/badge/OAuth-2.1-3b82f6)

![O Claude responde quais contratos vencem no mês com os números da tela e abre um ticket em nome de quem pediu](docs/demo.gif)

<sub>Demonstração com empresas e dados de exemplo.</sub>

## O problema

A informação de que o time precisa está no sistema interno, espalhada em dezenas de telas. Para responder "quais contratos vencem este mês?", alguém abre tela por tela, filtra e copia para uma planilha. E o Claude, que faria isso em segundos, não enxerga nada do que está lá dentro.

## O que eu construí

Um servidor MCP dentro do sistema. A pessoa conecta o Claude uma vez, com o próprio login, e a partir daí pergunta e pede em português:

- **Consultar:** ferramentas para as telas mais usadas e uma que abre qualquer outra tela do sistema, com os mesmos filtros.
- **Preencher:** abrir e responder tickets, registrar andamento e preencher qualquer formulário do sistema, em nome de quem pediu.
- **Em qualquer lugar:** funciona no claude.ai, no celular, no Claude Code e em tarefas agendadas.

## Como funciona

![O Claude conversa com o servidor MCP, que fica dentro do sistema e usa as mesmas consultas e permissões das telas](docs/como-funciona.svg)

As decisões que guiaram o projeto:

- **O número é o da tela.** As ferramentas não copiam a regra da tela: chamam a mesma consulta. Testes automáticos comparam a resposta do MCP com a tela de verdade, para cada perfil de acesso.
- **O Claude vê o que a pessoa vê.** O login é o da própria pessoa (OAuth 2.1). O que ela não acessa na tela, o Claude também não acessa.
- **Gravar com cuidado.** Toda gravação sai em nome de quem conectou e fica no histórico do sistema. Apagar, só depois de a pessoa confirmar.
- **Uma ferramenta para todas as telas.** Em vez de escrever uma ferramenta para cada tela, uma ferramenta genérica lê qualquer tela passando pelas mesmas travas de acesso. O MCP acompanha o sistema sem trabalho extra.

## Tecnologias

Laravel (PHP) · Laravel MCP · OAuth 2.1 com Laravel Passport · PHPUnit

## Resultado

- **9 pessoas** já usaram o Claude ligado ao sistema.
- **Mais de 76 mil chamadas** entre outubro e dezembro de 2026, somando as pessoas e as rotinas automáticas. **99%** responderam sem erro.
- Com **18 ferramentas**, o Claude alcança mais de 200 telas do sistema e mais de 350 ações.

## Como foi feito

Desenhei a solução, as regras de acesso e as ferramentas, e construí com o Claude Code. Está em uso no dia a dia de uma equipe.

## Sobre este repositório

Este repositório é uma vitrine do projeto. O código não é público.

© 2026 maycongomess. Todos os direitos reservados.
