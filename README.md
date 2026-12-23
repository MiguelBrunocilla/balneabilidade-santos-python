# Balneabilidade das praias de Santos e a chuva (2021–2025)

Projeto de estudo em Python (pandas, matplotlib e geopandas) com dados públicos da CETESB e do INMET.

## Pergunta

**A chuva dos dias anteriores piora a qualidade da água nas praias de Santos? E quais trechos sofrem mais?**

Em Santos, a drenagem urbana leva esgoto e lixo pelos canais até o mar. A ideia é medir, com dados abertos, o quanto a chuva se associa a coletas com muitos enterococos (bactéria indicadora de contaminação fecal).

## Principais resultados

- Entre 2021 e 2025, **29% das 1.427 coletas** nos 7 pontos da CETESB em Santos passaram de 100 UFC/100 mL.
- **Chuva forte é o que pesa.** Depois de mais de 30 mm em 3 dias, **51%** das coletas passaram de 100 UFC/100 mL, contra 22% sem chuva. Chuvas fracas e moderadas quase não mudam o resultado.
- **Aparecida é a praia mais estável** (21% a 23% de coletas acima de 100 em todos os anos). **José Menino (R. Olavo Bilac) é a pior de forma persistente** (33% a 38% todos os anos).
- **Boqueirão oscila muito entre os anos** (26% a 40%), o que combina com um problema intermitente na drenagem próxima (ver seção sobre os canais).

## Chuva × enterococos

![Coletas acima de 100 UFC conforme a chuva](img/chuva_vs_enterococos_2021_2025.png)

| Chuva nas 72 h antes da coleta | Coletas | Acima de 100 UFC/100 mL | Mediana de enterococos |
|---|---|---|---|
| Sem chuva | 140 | 22% | 18 |
| Até 10 mm | 405 | 23% | 25 |
| 10 a 30 mm | 168 | 27% | 27 |
| Mais de 30 mm | 182 | 51% | 104 |

Considera só as 895 coletas com chuva medida nos 3 dias anteriores (2023, 2024 e parte de 2025; ver Limitações). Correlação de Spearman entre chuva em 72 h e enterococos: 0,25.

A série de 2023, o ano com dados completos de chuva, mostra os picos de enterococos logo depois das chuvas fortes:

![Série temporal de 2023](img/serie_temporal_2023.png)

## Diferenças entre os pontos

![Pontos por ano](img/pontos_por_ano.png)

![Mapa dos pontos e canais](img/mapa_pontos_santos.png)

### Relação com os canais de drenagem

| Ponto (leste → oeste) | % acima de 100 (2021–2025) | Canal mais próximo | Distância |
|---|---|---|---|
| Ponta da Praia | 31% | Canal 6 | 222 m |
| Aparecida | 22% | Canal 5 | 426 m |
| Embaré | 24% | Canal 4 | 353 m |
| Boqueirão | 33% | Canal 3 | 400 m |
| Gonzaga | 30% | Canal 3 | 436 m |
| J. Menino (Olavo Bilac) | 36% | Canal 2 | 352 m |
| J. Menino (Fred. Ozanan) | 29% | Canal 1 | 301 m |

A distância até o canal mais próximo não explica a diferença entre os pontos: todos ficam entre 200 e 450 m de um canal. Os pontos do lado oeste (Boqueirão ao José Menino) tendem a ser piores que Aparecida e Embaré.

Em 2023, Gonzaga e Boqueirão, os dois pontos junto ao Canal 3, foram os piores. Isso é coerente com o que observei no estágio na Secretaria de Meio Ambiente de Santos, acompanhando os canais: o Canal 3 era o trecho com mais irregularidades de esgoto, com ramais e poços de visita (PVs) vazando para a drenagem. Com 4 anos de dados, o padrão do Canal 3 aparece em alguns anos (2023 e 2025 no Boqueirão) e não em outros, o que sugere um problema intermitente. É uma hipótese de campo, não uma conclusão estatística: confirmar exigiria dados de vazão e de qualidade da água dentro dos canais.

## Dados

| Dado | Fonte |
|---|---|
| Enterococos semanais por ponto (2021, 2023, 2024, 2025) | CETESB, Relatório de Qualidade das Praias Litorâneas, tabelas "Resultados de Enterococos – Praias da Baixada Santista e Litoral Sul" |
| Coordenadas dos pontos de coleta | CETESB, Apêndice C – Rede de amostragem |
| Saídas dos canais na orla | Marcadas por mim no Google Maps |
| Chuva horária | INMET, [dados históricos anuais](https://portal.inmet.gov.br/dadoshistoricos), estação automática A765 – Bertioga |

## Método

1. `01_extrair_cetesb.ipynb`: primeira versão, só 2023. Extrai a tabela de enterococos do PDF com `pdfplumber`.
2. `02_chuva_inmet.ipynb`: lê o CSV horário do INMET, converte de UTC para o horário de Brasília e soma a chuva por dia.
3. `03_juntar_e_analisar.ipynb`: análise de 2023, série temporal, mapa dos pontos e distância até os canais (`geopandas`, SIRGAS 2000 / UTM 23S).
4. `04_varios_anos.ipynb`: funções `ler_cetesb()` e `ler_inmet()`, que leem os arquivos de qualquer ano mesmo com mudanças de formato (nomes dos pontos, datas no cabeçalho, nomes das colunas do INMET), e a análise de 2021 a 2025.

Um dia de chuva só é considerado quando a estação tem pelo menos 20 das 24 horas medidas.

## Limitações

- **Associação não é causa.** Maré, horário da coleta, ligações clandestinas de esgoto e a operação das comportas dos canais também influenciam e não foram consideradas.
- **A chuva é de Bertioga**, a cerca de 30 km, porque não há estação automática do INMET em Santos. A estação falhou em quase todo 2021 e de junho a novembro de 2025, então esses períodos ficaram fora da análise de chuva (mas entram na comparação entre pontos).
- **Anos faltando:** 2020 ficou de fora porque as coletas foram interrompidas na pandemia e a tabela tem falhas; não encontrei a tabela de 2022 da Baixada Santista.
- Usei só as coletas semanais da CETESB. As coletas extras do convênio com a Prefeitura de Santos ficaram de fora.
- "Acima de 100 UFC/100 mL" não é a classificação oficial de praia imprópria, que considera as últimas 5 semanas.

## Próximos passos

- Trocar a chuva de Bertioga pelos pluviômetros do CEMADEN dentro de Santos.
- Incluir 2022 e as coletas do convênio com a Prefeitura.
- Considerar a maré no horário da coleta.

## Como rodar

```
python -m venv .venv
.venv\Scripts\activate
pip install pandas matplotlib pdfplumber geopandas contextily jupyter ipykernel
```

Os PDFs da CETESB e os CSVs do INMET (só a estação A765) estão em `dados/brutos/`. Abra os notebooks na ordem 01 → 04.

## Autor

Miguel Brunocilla Santos · Graduando em Ciência e Tecnologia do Mar e Engenharia Ambiental (UNIFESP Baixada Santista)
[LinkedIn](https://www.linkedin.com/in/miguelbrunocilla) · [GitHub](https://github.com/MiguelBrunocilla)
