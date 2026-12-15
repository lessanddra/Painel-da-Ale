# Painel da Ale

Painel de estudos pessoal para Medicina Veterinária (UNINASSAU, 7º período), em tons de roxo e lilás. É um único arquivo (`index.html`) feito com React e Tailwind CSS, sem instalação e sem servidor.

## Como usar

1. Descompacte o zip.
2. Abra o `index.html` no navegador (Chrome, Safari, Edge ou Firefox).
3. É necessário estar conectado à internet: React, Tailwind e as fontes (Playfair Display, Inter e Lora) são carregados de CDNs.

## Abas

| Aba | O que faz |
|---|---|
| **Cronograma** | Plano de estudos com filtro por matéria e as visões Dia, Provas e Domínio. Seletor horizontal de dias (‹ Hoje ›) para adicionar, concluir e excluir tarefas e provas. Barra de progresso geral. Em Domínio: autoavaliação por matéria, carga horária e cadastro de matérias. |
| **Calendário** | Visão mensal com marcação dos dias que têm tarefas (ponto rosa = prova). Clicar em um dia abre esse dia no Cronograma. |
| **Notas** | Lançamento de notas por matéria, com média automática. |
| **Faltas** | Contador de faltas por matéria, com limite de 25% da carga horária. |
| **Aulas** | Grade semanal (segunda a sábado) com horário, matéria e sala. |
| **Cadernos** | Editor de texto rico por matéria: fonte, tamanho, negrito, itálico, sublinhado, cor da fonte e marca-texto. Salva em HTML automaticamente. |
| **Biblioteca** | Lista de livros, artigos e materiais com link opcional e marcação de concluído. |

## Imagens personalizáveis

- **Banner:** botão "Adicionar banner" no canto inferior esquerdo do cabeçalho. A imagem fica alinhada à direita.
- **Barra lateral:** espaço "Adicionar imagem" no canto inferior esquerdo (aparece em telas médias ou maiores). Usa `mix-blend-mode: lighten`, então fundos pretos ou escuros desaparecem no roxo. Fundos claros continuam visíveis.
- As imagens são reduzidas automaticamente e salvas em Base64 no navegador.

## Onde ficam os dados

Tudo é salvo no `localStorage` do navegador, neste dispositivo. Nada é enviado para servidor algum.

- Os dados ficam no navegador e no local de onde o arquivo foi aberto. Trocar de navegador, de computador ou de endereço faz o painel começar vazio.
- Limpar os dados do site apaga tudo.
- O espaço do navegador é limitado (cerca de 5 MB). Imagens muito grandes podem não caber; o painel avisa quando isso acontece.

Chaves usadas: `ale:subs2`, `ale:tasks`, `ale:notas`, `ale:abs`, `ale:aulas`, `ale:cadh`, `ale:bib`, `ale:banner` e `ale:sideimg`. A chave `ale:cad` é lida apenas para migrar anotações antigas em texto simples.

## Personalização rápida

Abra o `index.html` em um editor de texto e procure por:

- `NAME` e `START`: nome e data de início do período (`new Date(2027,1,1)` = 01/02/2027; o mês começa em 0, então 1 é fevereiro). O contador regressivo usa essa data.
- `SUBJ0`: lista padrão de matérias, com nome completo e sigla. Ela só vale para quem ainda não tem matérias salvas no navegador. Depois disso, as matérias podem ser editadas direto no painel, em Cronograma › Domínio.
- Cores: `tailwind.config`, perto do início do arquivo (`forest` e `ink` = #341539, `lilac` = #927596, `mint` = lilás claro, `cream` = #FBFBF9).
- Os textos "7º período" aparecem no código em alguns lugares; use localizar e substituir se precisar mudar.

## Tecnologias

React 18, Tailwind CSS 3 (CDN), Babel Standalone (para o JSX rodar no navegador), Google Fonts e `localStorage`.
