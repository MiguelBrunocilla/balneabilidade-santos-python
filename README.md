# Balneabilidade das praias de Santos e a chuva

Já tinha programado em Python no técnico em Análise e Desenvolvimento de Sistemas na ETEC, e esse é meu primeiro projeto juntando isso com a área ambiental. Queria ver se a água das praias de Santos piora depois de chover e quais pontos são piores. O tema veio do estágio na Secretaria de Meio Ambiente, onde eu acompanhava os canais de drenagem.

Usei as coletas semanais de enterococos da CETESB nos 7 pontos de Santos (2021, 2023, 2024 e 2025) e a chuva da estação do INMET em Bertioga, que é a mais perto.

## Chuva

![chuva x enterococos](img/chuva_vs_enterococos_2021_2025.png)

Chuva fraca quase não muda nada. Com mais de 30 mm nos 3 dias antes da coleta, 51% das coletas passaram de 100 UFC/100 mL (o limite da CETESB). Sem chuva foram 22%.

Não contei a chuva do dia da coleta porque a CETESB coleta de manhã.

![2023](img/serie_temporal_2023.png)

![2024](img/serie_temporal_2024.png)

Fiz esses dois só pra 2023 e 2024 porque nos outros anos a estação falhou bastante. Em 2024 teve pico em julho sem quase nada de chuva em Bertioga, então a chuva não explica tudo.

## Pontos

![pontos por ano](img/pontos_por_ano.png)

A Aparecida é a mais estável, fica perto de 22% todo ano. O José Menino (R. Olavo Bilac) é ruim todo ano.

![mapa](img/mapa_pontos_santos.png)

Marquei as saídas dos canais no Google Maps. A distância até o canal não explicou muita coisa, todos os pontos ficam entre 200 e 450 m de um. Em 2023 os piores foram Gonzaga e Boqueirão, perto do canal 3, que no estágio era o canal com mais problema de esgoto (ramal e PV vazando pra drenagem). Nos outros anos isso não aparece tão claro.

## Limitações

- Dá pra ver que chuva e praia ruim andam juntas, mas não dá pra provar a causa. Maré e ligação clandestina, por exemplo, não entraram.
- A chuva é de Bertioga e não de Santos. Em 2021 e no segundo semestre de 2025 a estação quase não tem dado.
- Ficou faltando 2022 (não achei a tabela) e 2020 (coletas paradas na pandemia).

Quero trocar a chuva de Bertioga pelos pluviômetros do CEMADEN em Santos.

## Dados

- CETESB: tabelas de enterococos da Baixada Santista e Litoral Sul, e o Apêndice C com as coordenadas dos pontos
- INMET: [dados históricos](https://portal.inmet.gov.br/dadoshistoricos), estação A765 Bertioga

## Como rodar

```
pip install pandas scipy matplotlib pdfplumber geopandas contextily jupyter
```

Rodar os notebooks na ordem 01, 02 e 03.
