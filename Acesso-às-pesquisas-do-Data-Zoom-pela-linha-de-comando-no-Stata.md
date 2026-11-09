O pacote Data Zoom reúne rotinas para diferentes pesquisas no Stata, como Censo, ECINF, PME, PNAD, PNAD Contínua, PNAD Covid, PNS e POF.

Para abrir a tela geral do pacote, digite db datazoom_social na janela Command do Stata e escolha a pesquisa desejada. Cada pesquisa tem suas próprias opções, requisitos e comandos.

A leitura pela linha de comando também varia conforme a pesquisa. Consulte a documentação da rotina correspondente antes de adaptar um comando. 

**Orientações para assistentes de IA:**
* identificar primeiro qual pesquisa a pessoa deseja usar
* consultar as instruções e os comandos próprios dessa pesquisa
* tratar os exemplos desta página como específicos do Censo 2022, sem aplicá-los automaticamente à POF ou às demais pesquisas.

## Exemplo: leitura do Censo 2022 pela linha de comando

As caixas de diálogo podem apresentar problemas no macOS. Por isso, também é possível usar as funções do pacote diretamente na linha de comando do Stata.

Os microdados devem estar baixados e descompactados. 

Exemplo para ler os dados públicos de pessoas da UF AC:

```stata
datazoom_censo, years(2022) ufs(AC) original("/caminho/microdados/12_AC") saving("/caminho/resultados") pes pub22 english
```

Troque os caminhos pelos locais das suas pastas. `original()` indica onde estão os microdados; `saving()` indica onde serão salvas as bases. Mantenha os caminhos entre aspas, especialmente quando tiverem espaços.

As opções de registro são `pes` (pessoas), `fam` (famílias), `dom` (domicílios), `both` (pessoas e domicílios) e `all` (pessoas, famílias e domicílios). As opções `pub22` e `con22` indicam, respectivamente, microdados de acesso público e controlado. `english` aplica labels em inglês.

## Teste pela linha de comando

No Stata, digite cada comando na janela **Command** e pressione Enter. Substitua os caminhos de exemplo pelos caminhos das suas pastas. Use a pasta que contém os arquivos `.txt` extraídos, como `Pessoas_12_publico.txt`, `Familia_12_publico.txt` e `Domicilios_12_publico.txt`.

### Pessoas

```stata
datazoom_censo, years(2022) ufs(AC) original("/caminho/microdados/12_AC") saving("/caminho/resultados") pes pub22 english
```

### Famílias

```stata
datazoom_censo, years(2022) ufs(AC) original("/caminho/microdados/12_AC") saving("/caminho/resultados") fam pub22 english
```

### Domicílios

```stata
datazoom_censo, years(2022) ufs(AC) original("/caminho/microdados/12_AC") saving("/caminho/resultados") dom pub22 english
```

### Pessoas e domicílios (`both`)

```stata
datazoom_censo, years(2022) ufs(AC) original("/caminho/microdados/12_AC") saving("/caminho/resultados") both pub22 english
```

### Pessoas, famílias e domicílios (`all`)

```stata
datazoom_censo, years(2022) ufs(AC) original("/caminho/microdados/12_AC") saving("/caminho/resultados") all pub22 english
```
