Esta página descreve os principais procedimentos de **manutenção e atualização** de dicionários para a PNADC Anual do pacote `datazoom_social` no **Stata**. 

O objetivo é **facilitar a continuidade do projeto**, documentando os processos técnicos que envolvem a criação e atualização de **dicionários de variáveis**, bem como suas particularidades para diferentes **anos, suplementos e visitas**.

---

## 🗂️ 1. Criação, atualização, leitura e testes de dicionários

Os **dicionários** mapeiam a posição, tipo e rótulo das variáveis nos microdados originais do IBGE, permitindo a importação e leitura automatizada no Stata. A criação dos dicionários em Stata é feita de maneira automatizada pela função `auto_dict.R` a partir dos dicionários divulgados pelo IBGE. Com os dicionários individuais de cada pesquisa atualizados, deve ser usada a função `atualizacao_dict.do`, em Stata, para atualizar automaticamente o arquivo `dict.dta`, que armazena todas as informações de dicionários e é usado diretamente pelo Stata para extrair os microdados das pesquisas.



### 1.1 Criação de dicionários via `auto_dict.R`

Os dicionários são disponibilizados na [página oficial do IBGE](https://www.ibge.gov.br/estatisticas/downloads-estatisticas.html?caminho=Trabalho_e_Rendimento/Pesquisa_Nacional_por_Amostra_de_Domicilios_continua/Anual/Microdados/), normalmente em xlsx e txt. A partir do dicionário em txt, podemos usar a função [`auto_dict`](https://github.com/datazoompuc/datazoom_social_Stata/blob/main/auto_dict.R) para gerar o dicionário em Stata.

Na execução da função, são dadas as opções de fornecer o arquivo txt diretamente ou o link de download. Por questões de codificação (encoding), recomenda-se fornecer o link de download.

Após a geração do dicionário, ele deve ser salvo em duas pasta dct: a geral e a da própria função, substituindo o dicionário antigo, se for o caso.


#### 1.1.1 Criação de dicionários em inglês

Para a atualização da versão em inglês, a função auto_dict usa uma ferramenta chamada DeepL. No momento em que esse manual é escrito, é necessário criar uma conta no site para ter direito a gerar uma API, que deve ser passada como parâmetro da função (há planos gratuitos disponíveis).

Essa ferramenta usa uma IA LLM para fazer a tradução, e por isso ela pode apresentar erros ou inconsistências na versão final. Uma inconsistência comum é alternar a tradução de "Peso REPLICADO" para "Weight REPLICATED" e "REPLICATED weight" no mesmo dct, ficando com dois nomes em inglês para a mesma coisa em português. Para manter a uniformidade, "Weight REPLICATED" ficou como padrão, e é necessário substituir os "REPLICATED weight" por "Weight REPLICATED" nos arquivos gerados ou atualizados. É relativamente fácil fazer essa substituição com a ferramenta de busca do RStudio ou usando um código em R, caso precise fazer com muitos arquivos de uma vez.

Além disso, é importante verificar se não há outras inconsistências ou erros na tradução.

Informações mais detalhadas sobre o uso da função são encontradas no próprio script `auto_dict.R`.



### 1.2 Leitura de dicionários no Stata via `dict.dta` e sua atualização

O arquivo `dict.dta` consolida todas as informações de cada dicionário. Ele é o arquivo de referência usado pelo pacote `datazoom_social` no Stata para a leitura dos microdados. Ou seja, o Stata não usa os dicionários individuais diretamente para ler os microdados, usa esse arquivo unificado.

Abrindo o arquivo no Stata ou no R é possível visualizar seu conteúdo, que é basicamente um data frame com 2 colunas, uma referente ao dicionário, e outra referente a uma variável daquele dicionário, para todos os dicionários do pacote.

Esse arquivo é atualizado automaticamente pela função [atualizacao_dict.do](https://github.com/datazoompuc/datazoom_social_Stata/blob/main/atualizacao_dict.do), no Stata. Essa função deve ser executada quando os dicionários individuais já estiverem atualizados e nas suas respectivas pastas. Quando a função for chamada, ela vai pedir o caminho local até o diretório do pacote `datazoom_social`, que deve ser colocado sem aspas e com barras duplas ou invertidas. Depois, vai ter uma tela azul com pedido de confirmação, que deve ser aceito com um S



### 1.3 Teste dos dicionários recém-criados no Stata

Para testar os novos dicionários em sua branch antes de fazer o merge para a main, envie uma cópia do novo arquivo dict.dta para a pasta do aplicativo do Stata no seu próprio computador no caminho ado\base\d (o Stata organiza os arquivos por pastas em ordem alfabética).

Para outras alterações, como na caixa de diálogo ou em arquivos de ajuda (help) faça o mesmo procedimento, identificando a pasta correta a ser usada pela ordem alfabética.


<!-- Possibilidade de incremento da página: explicação sobre dicionários de visitas e trimestrais das divulgações anuais -->