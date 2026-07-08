# Focos de Incêndio no Brasil (Jan - Out 2022)

[![Acessar Aplicação](https://img.shields.io/badge/Acessar-Projeto_Online-success?style=for-the-badge&logo=github)](https://SEU_USUARIO.github.io/NOME_DO_REPOSITORIO/)

Este projeto apresenta uma visualização interativa de dados sobre os focos de incêndio e queimadas no Brasil durante os meses de janeiro a outubro de 2022. O objetivo central é mapear a distribuição espacial e temporal desses eventos, destacando os estados, regiões e biomas de maior risco.

## Sobre o Projeto

Um foco de incêndio (ou de calor) é uma localização registrada por sensores de satélites com temperatura acima de 47°C. A identificação rápida é crucial para a contenção eficiente de queimadas antes que se descontrolem. Esta página web consolida e ilustra essas informações geográficas e temporais por meio de painéis dinâmicos.

### Visualizações Disponíveis

* **Calendário de Focos Registrados:** Um mapa de calor diário indicando o volume de focos por dia ao longo do período.
* **Mapa Coroplético (Densidade):** Exibe o número de focos de incêndio a cada 10.000 km², permitindo a comparação proporcional entre diferentes territórios.
* **Dashboard Interativo Mensal:** Permite a contagem explícita e a filtragem de dados por mês. (Suporta clique nas barras/linhas para filtrar e clique duplo para limpar).
* **Análise de Detalhamento Diário:** Gráfico detalhado com controle deslizante de meses e suporte a zoom dinâmico via scroll do mouse.

## Tecnologias Utilizadas

* **HTML5 & CSS3:** Estruturação e estilização da página web.
* **JavaScript (ES6 Modules):** Integração e renderização dinâmica dos dados.
* **[ObservableHQ](https://observablehq.com/):** Plataforma utilizada para a criação e exportação das visualizações de dados interativas (via Runtime e Inspector).
* **GitHub Pages:** Hospedagem da aplicação estática.

## Fonte de Dados

Os dados brutos utilizados nestas visualizações foram extraídos do **Programa Queimadas**, desenvolvido e mantido pelo [Instituto Nacional de Pesquisas Espaciais (INPE)](https://queimadas.dgi.inpe.br/queimadas/portal).
