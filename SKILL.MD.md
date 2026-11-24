---
name: datazoom-cli
description: Orienta a leitura das pesquisas do Data Zoom pela linha de comando no Stata, consultando o arquivo de ajuda da pesquisa para conferir as macros necessárias.
---

# Leitura das pesquisas do Data Zoom pela linha de comando no Stata

## Orientações para assistentes de IA

- Identifique primeiro qual pesquisa a pessoa deseja usar.
- Consulte as instruções e os comandos próprios dessa pesquisa.
- Consulte o arquivo de ajuda `.sthlp` para entender quais macros cada função precisa receber.
- Confira a qual pesquisa cada exemplo se aplica. Os comandos e macros variam entre pesquisas; consulte o `.sthlp` correspondente antes de adaptar um exemplo.

## Leitura pela linha de comando

As caixas de diálogo podem apresentar problemas no macOS. Também é possível executar as funções do pacote diretamente na janela **Command** do Stata.

Os comandos abaixo são próprios de cada pesquisa. Consulte o `.sthlp` correspondente para conferir as opções e os dados necessários.

Antes de executar os comandos, baixe e descompacte os microdados. A pasta indicada em `original()` deve conter os arquivos esperados pela rotina. Para o Censo 2022, use os arquivos CSV extraídos; para as demais pesquisas, confira no `.sthlp` o formato e os nomes dos arquivos.

O exemplo abaixo lê os dados públicos de pessoas da UF AC:

~~~stata
datazoom_censo, years(2022) ufs(AC) original("/caminho/microdados/12_AC") saving("/caminho/resultados") pes pub22 english
~~~

Substitua os caminhos pelos locais das suas pastas. `original()` indica onde estão os microdados e `saving()` indica onde serão salvas as bases. Mantenha os caminhos entre aspas, especialmente quando contiverem espaços.

## Teste pela linha de comando

No Stata, digite cada comando na janela **Command** e pressione Enter. Use em `original()` a pasta com os arquivos extraídos da pesquisa.

### Censo 2022

#### Pessoas

~~~stata
datazoom_censo, years(2022) ufs(AC) original("/caminho/microdados/12_AC") saving("/caminho/resultados") pes pub22 english
~~~

#### Famílias

~~~stata
datazoom_censo, years(2022) ufs(AC) original("/caminho/microdados/12_AC") saving("/caminho/resultados") fam pub22 english
~~~

#### Domicílios

~~~stata
datazoom_censo, years(2022) ufs(AC) original("/caminho/microdados/12_AC") saving("/caminho/resultados") dom pub22 english
~~~

Para o Censo 2022, a rotina lê arquivos CSV separados por tipo de registro, como `Pessoas_12_publico.csv`, `Familia_12_publico.csv` e `Domicilios_12_publico.csv`. Use `pes`, `fam` ou `dom` para ler um tipo por execução. As opções `both` e `all` não juntam os registros de 2022 em uma única base.

### PNAD Contínua trimestral

~~~stata
datazoom_pnadcontinua, years(2012 2013 2014) original("~/microdados/PNAD_Continua") saving("~/resultados") nid
~~~

### PME

~~~stata
datazoom_pmeantiga, years(1991 1992) original("~/microdados/PME") saving("~/resultados") nid
~~~

### POF

~~~stata
datazoom_pof2017, trs(tr1 tr6 tr7) original("~/microdados/POF/2017") saving("~/resultados")
~~~