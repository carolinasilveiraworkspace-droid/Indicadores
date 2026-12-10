# Dashboard · Trabalho doméstico e de cuidados no Brasil

Projeto final da disciplina ACH3616 - Indicadores de Políticas Públicas (Gestão de Políticas Públicas, EACH-USP).

O dashboard é um único arquivo, `index.html`, com os dados do IBGE, o mapa e a biblioteca de gráficos (Chart.js 4.4.1) já embutidos. Não há etapa de build nem dependências para instalar. A única coisa carregada da internet são as fontes (Google Fonts); sem conexão, o navegador usa fontes do sistema.

## Como publicar

Qualquer hospedagem de site estático serve. Três caminhos simples:

**Netlify Drop (sem conta de Git)**
1. Acesse https://app.netlify.com/drop
2. Arraste a pasta `dashboard-cuidados` para a página.

**Vercel**
1. Suba a pasta para um repositório no GitHub.
2. Na Vercel, importe o repositório como novo projeto.
3. Em Framework, escolha "Other". Deixe o comando de build vazio e o diretório de saída como a raiz.

**GitHub Pages**
1. Suba `index.html` para a raiz de um repositório.
2. Em Settings → Pages, escolha "Deploy from a branch", branch `main`, pasta `/ (root)`.

## Para testar no computador

Basta abrir `index.html` no navegador (duplo clique).

## Créditos

- Dados: IBGE, PNAD Contínua Anual (5ª visita), tabelas 6998, 7020, 7032, 7039 e 7040.
- Mapa: @svg-maps/brazil (CC BY 4.0).
- Gráficos: Chart.js (licença MIT).
