Esta página descreve os principais procedimentos de **manutenção e atualização** de dicionários para a PNADC Anual do pacote `datazoom_social` no **Stata**. 

O objetivo é **facilitar a continuidade do projeto**, documentando os processos técnicos que envolvem a criação e atualização de **dicionários de variáveis**, bem como suas particularidades para diferentes **anos, suplementos e visitas**.

---

## 🗂️ 1. Criação, atualização, leitura e testes de dicionários

Os **dicionários** mapeiam a posição, tipo e rótulo das variáveis nos microdados originais do IBGE, permitindo a importação e leitura automatizada no Stata. A criação (e atualização) dos dicionários em Stata é feita de maneira automatizada pela função `auto_dict.R` a partir dos dicionários divulgados pelo IBGE. Com os dicionários individuais de cada pesquisa atualizados, deve ser usada a função `atualizacao_dict.do`, em Stata, para atualizar automaticamente o arquivo `dict.dta`, que armazena todas as informações de dicionários e é usado diretamente pelo Stata para extrair os microdados das pesquisas.

Os dicionários devem ser criados ou atualizados sempre que saírem atualizações dos microdados do IBGE, que são divulgados no [site do órgão](https://www.ibge.gov.br/estatisticas/sociais/populacao/9173-pesquisa-nacional-por-amostra-de-domicilios-continua-trimestral.html?=&t=microdados) e podem ser acompanhadas pelo [Calendário de Divlugações do IBGE](https://www.ibge.gov.br/calendario-de-divulgacoes-novoportal.html)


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


## 2. Atualização de arquivos auxiliares

### 2.1 Guia de Suplementos da PNAD Contínua

O documento do IBGE que informa sobre os suplementos disponíveis em cada visita e trimestre na PNADC Anual é o [Guia de Suplementos da PNADC](https://ftp.ibge.gov.br/Trabalho_e_Rendimento/Pesquisa_Nacional_por_Amostra_de_Domicilios_continua/Anual/Microdados/PNADC_Pesquisas_Suplementares_Anuais_20251119.pdf). Esse arquivo é atualizado regularmente pelo IBGE conforme novas atualizações de dados são lançadas.

No Readme e na caixa de diálogo da função que lê a PNADC Anual (em inglês e português) temos um link direcionando para uma versão do Guia de Suplementos compatível com os suplementos que nossa função permite ler. Essa versão do guia de suplementos compatível com o nosso código é guardada no GitHub e deve ser atualizada quando se adicionam novos suplementos.

Exemplo: Hoje a versão que guardamos é a mesma disponibilizada no site do IBGE. Quando o IBGE atualizar os suplementos disponíveis, o guia disponível na página deles também será atualizado. No entanto, a versão do guia que está disponível em nossa página não deverá ser atualizado enquanto os novos suplementos não puderem ser lidos pelo nosso pacote. Quando a função for atualizada e os novos suplementos estiverem disponíveis para os usuários, então as versões do guia de suplementos (em português e em inglês) no nosso github também deverão ser atualizadas.

#### 2.1.1 Atualização da versão em inglês do guia de suplementos

Baseado no guia de suplementos em português do IBGE, elaboramos uma tradução não oficial para o inglês, também armazenada no nosso GitHub, que tem um respectivo link de direcionamento na versão em inglês da caixa de diálogo da função PNADC Anual no Stata. Essa versão do guia de suplementos em inglês deve ser atualizada juntamente com a versão em português. Sua edição é feita em LaTeX, a partir de um documento base que também está no GitHub.