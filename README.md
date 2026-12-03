# Acidentes de trânsito com vítimas em Belo Horizonte (2024)

Análise exploratória dos **13.266 boletins** de acidentes com vítimas registrados em BH em 2024, feita em Python (pandas + matplotlib).

É a versão em Python do nosso **Capstone de CCD210 – Fundamentos de Ciência e Visualização de Dados** (FEI, 2026).
O trabalho original foi feito em grupo (**Fernando Risseto, Bruno Vieira e Gabriel Luchesi**) com um dashboard em Power BI.
Aqui eu refiz a análise em código, conferi que os números batem com o dashboard e acrescentei três coisas que não estavam lá:

- mapa de calor **dia da semana × hora**
- **taxa** de fatalidade por horário e por tipo de acidente, com intervalo de confiança
- **mapa** dos acidentes a partir das coordenadas dos boletins

A análise completa, com o código e os comentários, está no notebook **[analise.ipynb](analise.ipynb)**.

## Principais resultados

**Em média, 36 acidentes com vítimas por dia.** 1,2% dos boletins (154) têm fatalidade.

![Registros por hora e por mês](graficos/mes_hora.png)

Os meses quase não variam. A hora varia bastante: 77% dos registros acontecem entre 7h e 19h, com pico às 18h.

![Dia da semana por hora](graficos/semana_hora.png)

Nos dias úteis aparecem os dois picos de trânsito (manhã e fim da tarde). No fim de semana a distribuição é mais espalhada, e a madrugada
responde por 11% dos registros, contra 4% nos dias úteis.

![Taxa de fatalidade por faixa horária](graficos/fatalidade_horario.png)

A madrugada tem poucos acidentes, mas **5,3% deles têm fatalidade**, mais de 4 vezes a média. O intervalo de confiança não se sobrepõe ao
das outras faixas, então não é efeito de amostra pequena.

![Taxa de fatalidade por tipo](graficos/fatalidade_tipo.png)

Abalroamento é quase metade dos registros, mas tem uma das menores taxas (0,5%). **Atropelamento** é 9,4% dos registros e tem a maior taxa (4,1%).

![Mapa dos acidentes](graficos/mapa.png)

Com as coordenadas dá pra ver que os registros acompanham as grandes avenidas da cidade.

## Limitações

- **Volume não é risco.** A base não tem população, frota nem extensão de vias, então dá pra comparar quantidade, mas não dizer que uma regional é mais perigosa que outra.
- Muitos campos vêm como "não informado": velocidade permitida (96%), condição do tempo e pavimento (53%), coordenadas (5%).
- Só o ano de 2024, e a análise é descritiva: mostra padrões, não causas.

## Como rodar

```bash
pip install -r requirements.txt
jupyter notebook analise.ipynb
```

Os gráficos são salvos na pasta `graficos/` quando o notebook roda.

## Dados

[Portal de Dados Abertos da Prefeitura de Belo Horizonte](https://dados.pbh.gov.br/) / BHTRANS, conjunto de ocorrências de acidentes
de trânsito com vítima, 01/01 a 31/12/2024. O arquivo em `dados/` é a base que usamos no trabalho, com as colunas `MES_NUM` e `HORA`
extraídas da data.

## Estrutura

```
analise.ipynb               # notebook com toda a análise
dados/acidentes_bh_2024.csv # base (13.266 linhas, separada por ;)
graficos/                   # gráficos gerados pelo notebook
requirements.txt
```
