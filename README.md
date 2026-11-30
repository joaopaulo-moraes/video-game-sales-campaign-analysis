# Análise de Vendas de Jogos Digitais — Campanhas para o Próximo Ano

Neste projeto, analisei dados históricos de vendas de jogos de videogames (16.715 registros iniciais no dataset) para identificar tendências de plataformas, gêneros, perfis regionais (NA, EU e JP) e fatores ligados ao desempenho comercial, com foco em apoiar decisões de campanha para o ano seguinte.

## Preparação e Limpeza dos Dados

Utilizando **Python**, **Pandas** e **NumPy**, realizei a preparação inicial e o tratamento do conjunto de dados:

* **Padronização de colunas e duplicatas:** Converti os nomes das colunas para letras minúsculas, verifiquei a ausência de linhas duplicadas exatas e removi 2 registros sem nome ou gênero.
* **Tipos de dados e valores ausentes:** Tratei valores `'tbd'` em `user_score` como ausentes (`NaN`) antes de converter para `float`, converti `year_of_release` para `Int64` (mantendo 269 registros sem ano sem imputação artificial, equivalentes a cerca de 1,6% da base), preenchi ausências de classificação `rating` como `'Sem Classificação'` e criei a coluna `sum_sales` somando as vendas nas quatro regiões (`na_sales`, `eu_sales`, `jp_sales` e `other_sales`).

## Análise Exploratória e Recorte Temporal

* **Evolução anual e ciclo das plataformas:** Avaliei o volume de lançamentos e vendas por ano e plataforma (medindo vida útil com corte de vendas significativas acima de 5 milhões, com mediana de cerca de 8 anos e intervalo geracional de 6 a 7 anos).
* **Janela recente (2012–2016):** Selecionei o período a partir de 2012 por capturar o encerramento da geração anterior e a ascensão do PS4 e do Xbox One (lançados em 2013), registrando também a ressalva de que os dados de 2016 podem estar incompletos.
* **Distribuição de vendas e comparações:** Comparei média, mediana e razão entre média e mediana por plataforma (evidenciando distribuições assimétricas puxadas por grandes sucessos), analisei dispersão e correlação de notas de usuários e da crítica com vendas no PS4, comparei vendas de títulos multiplataforma entre PS4 e XOne e avaliei gêneros por volume total e média por jogo.

## Perfis Regionais e Testes de Hipóteses

* **Regiões (NA, EU e JP):** Calculei participações de mercado por plataforma, principais gêneros e distribuição por classificação ESRB, observando padrões semelhantes entre NA e EU e diferenças marcantes no Japão (como maior peso de `Role-Playing` e portáteis, além de alta proporção de vendas sem classificação ESRB).
* **Testes de hipóteses estatísticas:** Com `scipy.stats` ($\alpha = 0,05$), apliquei testes t independentes sobre `user_score`:
  * **XOne vs. PC:** não rejeitei a hipótese nula de médias iguais ($p \approx 0,55$).
  * **Action vs. Sports:** rejeitei a hipótese nula, encontrando evidência de diferença entre as médias dos dois gêneros ($p \approx 3,7 \times 10^{-26}$).

## Ferramentas e Bibliotecas

* **Python**, **Pandas**, **NumPy**, **Matplotlib** e **SciPy** (`scipy.stats`).
