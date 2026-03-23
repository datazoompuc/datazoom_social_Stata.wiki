Os Censos Demográficos são feitos a cada 10 anos no Brasil, e a função datazoom_censo se propõe a fazer a leitura dos arquivos de microdados da amostra de maneira facilitada.

Nesse contexto, um dos grandes desafios para usar o Censo são as variações entre cada pesquisa, o que dificulta a análise de variáveis ao longo do tempo. Entre tais variações, estão: mudanças de perguntas, mudanças de possibilidades de respostas, **criação e extinção de municípios e unidades da federação**.

Para isso, a função do datazoom oferece a opção de compatibilização, que gera ou utiliza ferramentas para lidar com essas questões. Para lidar com a variação das perguntas e possibilidades de respostas, foi elaborado um dicionário compatibilizado para os Censos de 1970 a 2010. Esse dicionário está disponível no GitHub em: docs/pt/Censo/compatibilizacao.pdf e docs/pt/Censo/dicionario_compatibilizado.xlsx. Além de poder ser encontrado em nosso site, com versões em [inglês](https://raw.githubusercontent.com/datazoompuc/datazoom_social_Stata/main/docs/en/Censo/compatibilizacao_en.pdf) e em [português](https://raw.githubusercontent.com/datazoompuc/datazoom_social_Stata/main/docs/pt/Censo/compatibilizacao.pdf).

Na questão geográfica, em que municípios e unidades da federação são criados e extintos, um desafio é que um município ou unidade de federação que apresenta o mesmo nome em diferentes anos pode não representar exatamente o mesmo local se houver uma emancipação, pois a área referente a este município ou UF será diferente nos dois anos. Por exemplo: a partir do momento em que Mato Grosso do Sul (MS) é criado, o estado do Mato Grosso (MT) passou a não representar mais o que era antes, pois grande parte de sua área deixou de pertencer a ele.

Para lidar com essa questão, a compatibilização é feita utilizando **AMCs (Áreas Mínimas Comparáveis)**, e cada município recebe é identificado a uma AMC. Assim, para cada codmun/munic (códigos municipais) há uma AMC. Por outro lado, a mesma AMC pode ser identificada com vários municípios ao mesmo tempo, como quando um município se divide em 2 ou mais.

Existem diferentes propostas para fazer a divisão de áreas mínimas comparáveis, e cada uma recebe um código diferente no datazoom. As letras representam o método, e os números ao seu lado indicam para quais anos a compatibilização está sendo feita. Por exemplo: "AMC7000" é uma proposta feita para compatibilização desde o Censo de 1970 até o Censo de 2000, conforme descrito na sua label. Todas as AMCs e municípios estão disponíveis no arquivo [amcs.dta](https://github.com/datazoompuc/datazoom_social_Stata/blob/main/Censo/data/amcs.dta).

Especificamente para o censo de 1970, existe a mudança de códigos municipais, o que dificulta essa tarefa. Para isso, usamos o arquivo [cod1970.dta](https://github.com/datazoompuc/datazoom_social_Stata/blob/main/Censo/data/cod1970.dta), que guarda informações dos códigos municipais de 1970, e os códigos atuais dos municípios. Nesse caso, a identificação é feita em 2 etapas: primeiro um merge dos dados do censo com cod1970.dta para identificar o código atual do município, e depois um merge com amcs.dta, para a identificação das AMC referentes a cada município.

Seguem em anexo documentos e links úteis para entender melhor a criação das AMCs e divisão do território nacional.

[REIS_EUSTAQUIO_JOSE_R_ET_AL (1).pdf](https://github.com/user-attachments/files/26186433/REIS_EUSTAQUIO_JOSE_R_ET_AL.1.pdf)

[Philipp_Ehrl.pdf](https://github.com/user-attachments/files/26186477/Philipp_Ehrl.pdf)

https://geoftp.ibge.gov.br/organizacao_do_territorio/estrutura_territorial/divisao_territorial/