# TPC6 — Gestão e Análise Meteorológica

## Autor
* **Nome:** José Duarte de Oliveira Pinto
* **Número de Aluno:** A110647

## Resumo
Desenvolvimento de uma aplicação interativa em Python (`TPC6.py`) orientada por menu para gerir, analisar e visualizar registos meteorológicos diários estruturados numa lista de tuplos `[(Data, TempMin, TempMax, Precipitacao)]`.

### Funcionalidades Implementadas
* **Gestão e Persistência de Dados:** Inserção de novos registos diários, listagem da tabela, reposição de dados de exemplo, gravação (`guardaTabMeteo`) e carregamento (`carregaTabMeteo`) em ficheiros de texto delimitados por `;`, com resolução automática de caminhos via `os.path`.
* **Análise Estatística:** Cálculo da temperatura média diária (`medias`), temperatura mínima absoluta (`minMin`), amplitude térmica diária (`amplTerm`), dia com maior precipitação (`maxChuva`), filtragem de dias chuvosos acima de um limiar `p` (`diasChuvosos`) e contagem da maior sequência consecutiva de dias secos abaixo de `p` (`maxPeriodoCalor`).
* **Visualização Gráfica:** Geração de gráficos combinados de evolução das temperaturas mínima e máxima e de pluviosidade diária utilizando a biblioteca `matplotlib` (`grafTabMeteo`).

## Resultados

* [TPC6.py](./TPC6.py)
* [meteorologia.txt](./meteorologia.txt)
