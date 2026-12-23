# Balneabilidade das praias de Santos e a chuva (2021 a 2025)

Projeto que fiz pra estudar Python (pandas, matplotlib e geopandas) usando dados abertos da CETESB e do INMET.

A pergunta era: depois de chover, a água das praias de Santos piora mesmo? E quais trechos ficam piores?

Escolhi esse tema porque no estágio na Secretaria de Meio Ambiente de Santos eu acompanhava os canais de drenagem, que levam esgoto e lixo da cidade até o mar quando chove.

## O que encontrei

Juntei 1.427 coletas semanais de enterococos (bactéria que indica contaminação por esgoto) dos 7 pontos da CETESB em Santos. Em 29% delas o resultado passou de 100 UFC/100 mL.

![Coletas acima de 100 UFC conforme a chuva](img/chuva_vs_enterococos_2021_2025.png)

| Chuva nos 3 dias antes da coleta | Coletas | Acima de 100 UFC/100 mL | Mediana |
|---|---|---|---|
| Sem chuva | 140 | 22% | 18 |
| Até 10 mm | 405 | 23% | 25 |
| 10 a 30 mm | 168 | 27% | 27 |
| Mais de 30 mm | 182 | 51% | 104 |

Chuva fraca quase não muda nada. A diferença aparece com chuva forte: depois de mais de 30 mm em 3 dias, metade das coletas passou do limite, contra 22% sem chuva. A tabela usa só as 895 coletas em que a estação mediu a chuva dos 3 dias anteriores. A correlação de Spearman entre a chuva de 72 h e os enterococos deu 0,25.

2023 e 2024 são os dois anos em que a estação mediu a chuva o ano todo, então fiz o gráfico ao longo do ano só pra eles. Em 2023 dá pra ver vários picos logo depois das chuvas fortes:

![Série de 2023](img/serie_temporal_2023.png)

Em 2024 o padrão aparece no fim de janeiro, logo depois de uma chuva de mais de 150 mm, mas também teve picos sem chuva forte em Bertioga, como no fim de maio e entre o fim de junho e julho. Isso mostra que a chuva não é a única causa e que a estação fica em outra cidade, então pode ter chovido em Santos e não lá.

![Série de 2024](img/serie_temporal_2024.png)

## Diferença entre os pontos

![Pontos por ano](img/pontos_por_ano.png)

A Aparecida foi a mais estável (21% a 23% todo ano) e o José Menino na R. Olavo Bilac foi ruim em todos os anos (33% a 38%). O Boqueirão varia muito de um ano pro outro.

![Mapa dos pontos e canais](img/mapa_pontos_santos.png)

| Ponto (de leste pra oeste) | Acima de 100 (2021 a 2025) | Canal mais perto | Distância |
|---|---|---|---|
| Ponta da Praia | 31% | Canal 6 | 222 m |
| Aparecida | 22% | Canal 5 | 426 m |
| Embaré | 24% | Canal 4 | 353 m |
| Boqueirão | 33% | Canal 3 | 400 m |
| Gonzaga | 30% | Canal 3 | 436 m |
| J. Menino (Olavo Bilac) | 36% | Canal 2 | 352 m |
| J. Menino (Fred. Ozanan) | 29% | Canal 1 | 301 m |

A distância até o canal não explica a diferença, porque todos os pontos ficam entre 200 e 450 m de algum canal. O lado oeste (do Boqueirão ao José Menino) tende a ser pior que Aparecida e Embaré.

Em 2023, Gonzaga e Boqueirão, que ficam perto do canal 3, foram os piores pontos. Isso bate com o que eu via no estágio: o canal 3 era o que mais tinha irregularidade de esgoto, com ramal e PV vazando pra drenagem. Nos outros anos esse padrão aparece menos (só no Boqueirão em 2025), então pode ser um problema que vai e volta. Isso é uma hipótese, não dá pra provar com esses dados. Pra confirmar precisaria medir a água dentro dos canais.

## Dados

- Enterococos: CETESB, tabelas "Resultados de Enterococos, Praias da Baixada Santista e Litoral Sul" de 2021, 2023, 2024 e 2025
- Coordenadas dos pontos: CETESB, Apêndice C (Rede de amostragem)
- Saídas dos canais: marquei no Google Maps
- Chuva: [INMET, dados históricos](https://portal.inmet.gov.br/dadoshistoricos), estação A765 Bertioga

## Como fiz

1. `01_extrair_cetesb.ipynb`: leio os PDFs da CETESB com pdfplumber e separo os 7 pontos de Santos. Fiz uma função que funciona pra todos os anos, porque cada ano o PDF vem um pouco diferente (nome dos pontos, datas).
2. `02_chuva_inmet.ipynb`: leio a chuva de hora em hora do INMET, passo de UTC pro horário de Brasília e somo por dia. O dia só conta se tiver pelo menos 20 das 24 horas medidas.
3. `03_juntar_e_analisar.ipynb`: calculo a chuva de 24, 48 e 72 h antes de cada coleta, comparo as faixas de chuva, faço os gráficos e o mapa e meço a distância até os canais com geopandas.

## Por que fiz assim

- **Limite de 100 UFC/100 mL:** é o valor que a CETESB usa pra enterococos em água do mar. Pra simplificar, olho se cada coleta passou ou não desse valor.
- **Chuva dos dias antes da coleta, sem contar o próprio dia:** a CETESB coleta de manhã, então a chuva daquele dia ainda não chegou na praia. Testei 24, 48 e 72 h e usei 72 h nas faixas porque o esgoto dos canais pode levar mais de um dia pra chegar e sair do mar.
- **Faixas de chuva em vez de só uma correlação:** a relação não é uma linha reta. Chuva fraca quase não muda nada, e o efeito só aparece com chuva forte. Nas faixas isso fica fácil de ver.
- **Mediana em vez de média:** os valores vão de 1 a mais de 1.000. Uma coleta muito alta puxa a média pra cima, mas não mexe muito na mediana. Pelo mesmo motivo usei escala log nos gráficos ao longo do ano e correlação de Spearman.
- **Dia de chuva só com 20 das 24 horas medidas:** a estação teve muitas falhas. Sem essa regra, um dia com só 2 horas medidas ia aparecer como se quase não tivesse chovido.
- **Comparação por ponto com todos os anos:** pra comparar os pontos não preciso da chuva, então aqui entram também 2021 e o fim de 2025.
- **Distância medida em SIRGAS 2000 / UTM 23S:** é a projeção usada em Santos e mede em metros. Em graus (latitude e longitude) não dá pra medir distância direito.

## Limitações

- Mostra associação, não causa. Maré, horário da coleta, ligação clandestina de esgoto e as comportas dos canais também influenciam e não entraram na análise.
- A chuva é de Bertioga, a uns 30 km, porque o INMET não tem estação automática em Santos. Essa estação falhou em quase todo 2021 e de junho a novembro de 2025, então esses períodos ficaram fora da parte da chuva.
- Não usei 2020 (coletas paradas na pandemia) e não achei a tabela de 2022.
- Usei só as coletas da CETESB. As coletas extras da Prefeitura de Santos ficaram de fora.
- "Acima de 100 UFC/100 mL" não é a mesma coisa que a classificação oficial de praia imprópria, que olha as últimas 5 semanas.

## Próximos passos

- Usar os pluviômetros do CEMADEN dentro de Santos no lugar da estação de Bertioga
- Incluir 2022 e as coletas da Prefeitura
- Ver se a maré na hora da coleta muda o resultado

## Como rodar

```
python -m venv .venv
.venv\Scripts\activate
pip install pandas scipy matplotlib pdfplumber geopandas contextily jupyter ipykernel
```

Depois é só rodar os notebooks na ordem: 01, 02 e 03.

Miguel Brunocilla Santos, estudante de Ciência e Tecnologia do Mar e Engenharia Ambiental na UNIFESP Baixada Santista.
[LinkedIn](https://www.linkedin.com/in/miguelbrunocilla) · [GitHub](https://github.com/MiguelBrunocilla)
