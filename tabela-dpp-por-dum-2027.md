# Tabela de DPP por DUM — 2027 (pt-BR)

Tabela de referência aberta com a **data provável do parto (DPP)** e outras datas-marco da gestação para **cada dia de 2027** como data da última menstruação (DUM). Arquivo completo (365 linhas): [`tabela-dpp-por-dum-2027.csv`](tabela-dpp-por-dum-2027.csv).

> Uso educativo. Datas calculadas apenas pela DUM, assumindo ciclo de ~28 dias. O ultrassom do primeiro trimestre e a equipe de pré-natal têm a palavra final sobre a idade gestacional.

## Como as colunas foram calculadas

| Coluna | Regra |
|---|---|
| `fim_1_trimestre_13s6d` | DUM + 97 dias |
| `inicio_3_trimestre_28s0d` | DUM + 196 dias |
| `termo_37s0d` | DUM + 259 dias (início do termo) |
| `dpp_40s0d` | DUM + 280 dias |
| `41s6d` | DUM + 293 dias (último dia do termo) |

Todas as somas são feitas em **dias corridos** (não em meses), por isso anos bissextos são tratados corretamente: DUM em 25/05/2027 → DPP em **29/02/2028**.

## Amostra (dias 1 e 15 de cada mês)

| DUM | Fim do 1º tri | Início do 3º tri | 37s0d | DPP (40s0d) | 41s6d |
|---|---|---|---|---|---|
| 01/01/2027 | 08/04/2027 | 16/07/2027 | 17/09/2027 | 08/10/2027 | 21/10/2027 |
| 15/01/2027 | 22/04/2027 | 30/07/2027 | 01/10/2027 | 22/10/2027 | 04/11/2027 |
| 01/02/2027 | 09/05/2027 | 16/08/2027 | 18/10/2027 | 08/11/2027 | 21/11/2027 |
| 15/02/2027 | 23/05/2027 | 30/08/2027 | 01/11/2027 | 22/11/2027 | 05/12/2027 |
| 01/03/2027 | 06/06/2027 | 13/09/2027 | 15/11/2027 | 06/12/2027 | 19/12/2027 |
| 15/03/2027 | 20/06/2027 | 27/09/2027 | 29/11/2027 | 20/12/2027 | 02/01/2028 |
| 01/04/2027 | 07/07/2027 | 14/10/2027 | 16/12/2027 | 06/01/2028 | 19/01/2028 |
| 15/04/2027 | 21/07/2027 | 28/10/2027 | 30/12/2027 | 20/01/2028 | 02/02/2028 |
| 01/05/2027 | 06/08/2027 | 13/11/2027 | 15/01/2028 | 05/02/2028 | 18/02/2028 |
| 15/05/2027 | 20/08/2027 | 27/11/2027 | 29/01/2028 | 19/02/2028 | 03/03/2028 |
| 01/06/2027 | 06/09/2027 | 14/12/2027 | 15/02/2028 | 07/03/2028 | 20/03/2028 |
| 15/06/2027 | 20/09/2027 | 28/12/2027 | 29/02/2028 | 21/03/2028 | 03/04/2028 |
| 01/07/2027 | 06/10/2027 | 13/01/2028 | 16/03/2028 | 06/04/2028 | 19/04/2028 |
| 15/07/2027 | 20/10/2027 | 27/01/2028 | 30/03/2028 | 20/04/2028 | 03/05/2028 |
| 01/08/2027 | 06/11/2027 | 13/02/2028 | 16/04/2028 | 07/05/2028 | 20/05/2028 |
| 15/08/2027 | 20/11/2027 | 27/02/2028 | 30/04/2028 | 21/05/2028 | 03/06/2028 |
| 01/09/2027 | 07/12/2027 | 15/03/2028 | 17/05/2028 | 07/06/2028 | 20/06/2028 |
| 15/09/2027 | 21/12/2027 | 29/03/2028 | 31/05/2028 | 21/06/2028 | 04/07/2028 |
| 01/10/2027 | 06/01/2028 | 14/04/2028 | 16/06/2028 | 07/07/2028 | 20/07/2028 |
| 15/10/2027 | 20/01/2028 | 28/04/2028 | 30/06/2028 | 21/07/2028 | 03/08/2028 |
| 01/11/2027 | 06/02/2028 | 15/05/2028 | 17/07/2028 | 07/08/2028 | 20/08/2028 |
| 15/11/2027 | 20/02/2028 | 29/05/2028 | 31/07/2028 | 21/08/2028 | 03/09/2028 |
| 01/12/2027 | 07/03/2028 | 14/06/2028 | 16/08/2028 | 06/09/2028 | 19/09/2028 |
| 15/12/2027 | 21/03/2028 | 28/06/2028 | 30/08/2028 | 20/09/2028 | 03/10/2028 |

Para uma data que não está na amostra, use o CSV ou a [calculadora gestacional online](https://micalculadoragestacional.com.br/calculadora-gestacional/). Para ajustar pelo ciclo ou pelo exame, veja o [cálculo pela DUM](https://micalculadoragestacional.com.br/calculadora-gestacional/pela-data-da-ultima-menstruacao/) e a [calculadora de semanas de gravidez](https://micalculadoragestacional.com.br/calculadora-de-semanas-de-gravidez/).

## Gerar de novo

```python
from datetime import date, timedelta
for i in range(365):
    dum = date(2027, 1, 1) + timedelta(days=i)
    print(dum, *(dum + timedelta(days=n) for n in (97, 196, 259, 280, 293)), sep=",")
```

Licença: CC BY 4.0 (mesma do repositório). Fonte das regras: ACOG Committee Opinion 700; Ministério da Saúde (Caderneta da Gestante).
