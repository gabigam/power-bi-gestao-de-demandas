# Painel de Gestão de Demandas | Power BI

Desenvolvi este painel para facilitar o acompanhamento de demandas de relacionamento comunitário, reunindo informações que ajudam a entender o volume de solicitações, os prazos de atendimento e a distribuição das demandas por território.

O projeto reúne minha experiência em Responsabilidade Social e meu interesse por análise de dados, tecnologia e gestão de indicadores. Para o portfólio, utilizei uma base com 420 registros fictícios, preservando a lógica de análise sem expor informações corporativas.

## Visão geral

A página inicial apresenta os principais indicadores de acompanhamento, a evolução mensal, a distribuição por status, os motivos mais recorrentes e o volume por regional.

![Visão geral do painel no Power BI](imagens/visao_geral.webp)

## Detalhamento das demandas

Nesta página, é possível consultar os registros individualmente e aplicar filtros por período, regional, município, analista responsável, prioridade, área, motivo e status.

![Detalhamento das demandas no Power BI](imagens/detalhamento.webp)

## Análise territorial

O mapa de Sergipe permite visualizar a distribuição das demandas por município. Os gráficos complementam a análise, mostrando o volume por município e analista responsável.

![Análise territorial no Power BI](imagens/analise_territorial.webp)

As três imagens são capturas reais do relatório aberto no Power BI Desktop, utilizando a base demonstrativa.

## Desenvolvimento

- Organização da base de dados em Excel.
- Tratamento e transformação dos dados com Power Query (M).
- Criação de medidas e indicadores com DAX.
- Desenvolvimento dos visuais, filtros e navegação entre as páginas no Power BI.
- Análise geográfica das demandas por município.

## Indicadores

Na base de demonstração, em 30/12/2026, há 420 demandas: 291 executadas, 108 pendentes e 21 canceladas. A taxa de execução é de 69,29%. Das pendentes, 101 estão em atraso nessa data.

O atraso é um subconjunto das pendências e pode variar conforme a data de consulta.

## Tecnologias utilizadas

Power BI Desktop, Power Query, DAX, Excel e Power BI Project (PBIP/PBIR).

## Como abrir o projeto

1. Baixe ou clone este repositório.
2. Abra o arquivo `GestaoDemandas.pbip` no Power BI Desktop atualizado, no Windows.
3. Clique em **Atualizar**. A base fictícia já está incorporada ao projeto.
4. Para utilizar o Excel editável, acesse **Transformar dados > Gerenciar parâmetros** e informe o caminho local de `dados/Demandas_Ficticias.xlsx` no parâmetro `CaminhoExcel`. Mantenha o nome da tabela `tblDemandas`.
5. Caso necessário, habilite o formato de projeto PBIP/PBIR e o Mapa de Formas nas opções do Power BI Desktop.

## Arquivos do projeto

- `GestaoDemandas.pbip`: arquivo de entrada do projeto.
- `GestaoDemandas.Report/`: páginas e visualizações.
- `GestaoDemandas.SemanticModel/`: modelo de dados.
- [Base Excel fictícia](dados/Demandas_Ficticias.xlsx)
- [Medidas DAX](documentacao/Medidas_DAX.md)
- [Consulta Power Query](documentacao/Power_Query.m)
- [Conferência dos indicadores](documentacao/validacao_base.json)

## Privacidade

Todos os registros, pessoas, protocolos e resultados são fictícios. Os nomes dos municípios são referências geográficas reais de Sergipe. O painel não representa o desempenho de nenhuma organização e não possui conexões com fontes corporativas.

A versão demonstrativa não inclui o modelo original nem informações internas. A geometria do mapa foi reaproveitada como referência geográfica; sua procedência e licença precisam ser confirmadas antes de publicação pública.
