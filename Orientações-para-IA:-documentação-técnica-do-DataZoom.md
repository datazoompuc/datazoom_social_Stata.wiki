---
name: datazoom-wiki
description: Registra ou revisa problemas técnicos do DataZoom em formato curto de wiki, verificando o código, os diálogos, a ajuda do Stata e as fontes externas.
---

# Wiki técnica do DataZoom

Use esta skill ao documentar bugs, testes, limitações ou correções do DataZoom.

## Fluxo

1. Localize a wiki existente e leia entradas próximas para preservar idioma, estrutura e nível de detalhe. Se ela não estiver disponível, não presuma sua localização; prepare um rascunho claramente identificado.
2. Inspecione os arquivos relevantes do repositório antes de escrever. Para comandos do Stata, verifique o arquivo .ado, o diálogo .dlg e o arquivo de ajuda .sthlp (ou .shlp, se esse for o nome existente). Não infira o comportamento da interface apenas pelo relato.
3. Use a terminologia correta do Stata: quando o elemento descrito for uma macro, chame-o de “macro”, nunca de “parâmetro”. Preserve os nomes literais do código e diferencie macro local, macro global e opção de sintaxe quando isso for relevante.
4. Separe fatos reproduzidos localmente de confirmações do fornecedor e de hipóteses. Dê data e ambiente somente quando conhecidos.
5. Prefira um registro breve: sintoma e ambiente; causa confirmada ou status da investigação; solução/contorno; evidência e link direto. Corte contexto que não ajude a reproduzir ou resolver.
6. Verifique links e datas em fontes primárias ou diretamente envolvidas. Não transforme uma observação de fórum em afirmação mais ampla do que a fonte sustenta.
7. Edite a wiki/repositório somente depois de identificar o arquivo e o fluxo de contribuição. Preserve arquivos sincronizados ou marcados como referência somente leitura.

## Vocabulário

- Em português, use “botões de opção” para radio buttons; pode incluir o termo inglês na primeira ocorrência.
- Use “caixa de seleção” para checkbox.
- Em texto técnico sobre Stata, use “macro” quando o objeto for uma macro; não substitua por “parâmetro”.