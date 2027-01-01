# Calculadora Gestacional BR 🤰

**Calculadora gestacional open-source em português do Brasil**: regra de Naegele, idade gestacional pela DUM, ultrassom, FIV e tabela de semanas em meses.

Site oficial: **[Mi Calculadora Gestacional](https://micalculadoragestacional.com.br)**
Demo interativa (GitHub Pages): https://muhammad-ji.github.io/calculadora-gestacional-br/

> ⚠️ Todo cálculo de idade gestacional é uma **estimativa**. Os resultados servem para orientação e não substituem a avaliação do pré-natal.

---

## O que tem neste repositório

| Arquivo | Conteúdo |
|---|---|
| [`index.html`](index.html) | Calculadora gestacional em página única (HTML + JavaScript, sem dependências): idade gestacional pela DUM, DPP, trimestre, mês aproximado e DPP na FIV |
| [`tabela-semanas-meses-gravidez.csv`](tabela-semanas-meses-gravidez.csv) | Tabela de referência de 1 a 42 semanas: dias desde a DUM, mês aproximado, trimestre e marcos obstétricos |
| [`tabela-semanas-meses-gravidez.json`](tabela-semanas-meses-gravidez.json) | A mesma tabela em JSON, com metadados e fonte |
| [`LICENSE`](LICENSE) | Conteúdo sob CC BY 4.0; código sob MIT |

- [Tabela de DPP por DUM — 2027](tabela-dpp-por-dum-2027.md): data provável do parto e datas-marco para cada DUM de 2027

---

## 1. Idade gestacional pela DUM

Por convenção médica, a **idade gestacional (IG)** começa no **primeiro dia da última menstruação (DUM)**, e não no dia da concepção. Ela é contada em semanas e dias completos.

```
dias = data_de_referência − DUM
semanas = dias ÷ 7 (parte inteira)
dias_restantes = dias mod 7
```

### Exemplo resolvido

- DUM: **1º de agosto de 2026**
- Data de referência: **22 de dezembro de 2026**
- Dias entre as datas: **143**
- 143 ÷ 7 = 20 semanas, resto 3 → **20 semanas e 3 dias** de gestação, no 2º trimestre.

Para calcular com a data de hoje, use a [calculadora de idade gestacional pela DUM](https://micalculadoragestacional.com.br/calculadora-gestacional/pela-data-da-ultima-menstruacao/).

---

## 2. Data provável do parto (DPP): regra de Naegele

A gestação dura, em média, **40 semanas (280 dias)** contadas a partir da DUM. A regra de Naegele pode ser aplicada de duas formas equivalentes:

1. **DPP = DUM + 280 dias**
2. Some **7 dias** ao primeiro dia da DUM, volte **3 meses** e some **1 ano**.

### Exemplo resolvido

- DUM: 1º de agosto de 2026
- 1º de agosto + 280 dias = **8 de maio de 2027**
- Pelo outro método: 1º de agosto + 7 dias = 8 de agosto → menos 3 meses = 8 de maio → mesmo resultado.

### Ciclos diferentes de 28 dias

A regra pressupõe ciclos regulares de 28 dias. Uma correção simples é somar à DPP a diferença entre a duração do ciclo e 28:

```
DPP ajustada = DUM + 280 + (duração_do_ciclo − 28)
```

Exemplo: com ciclos de 32 dias, a DPP fica cerca de 4 dias depois. Em ciclos muito irregulares, o ultrassom do primeiro trimestre é a melhor referência.

Saiba mais na [calculadora de data provável do parto](https://micalculadoragestacional.com.br/data-provavel-do-parto/).

---

## 3. Idade gestacional pelo ultrassom

Quando a DUM é desconhecida ou os ciclos são irregulares, o **ultrassom do primeiro trimestre** é a referência preferida. A medida do **comprimento cabeça-nádega (CCN)** entre aproximadamente 8 e 14 semanas estima a idade gestacional com margem de poucos dias. Depois do primeiro trimestre, as medidas fetais ficam menos precisas para datar a gravidez.

Se você tem a idade gestacional informada no laudo e a data do exame:

```
IG hoje = IG no exame + (data de hoje − data do exame)
DPP = data do exame + (280 − IG no exame em dias)
```

Exemplo: ultrassom em 10 de outubro de 2026 com 12 semanas e 2 dias (86 dias). Em 22 de dezembro de 2026 passaram-se 73 dias, então IG = 86 + 73 = 159 dias = **22 semanas e 5 dias**. DPP = 10/10/2026 + (280 − 86) dias = 10/10/2026 + 194 dias = **22 de abril de 2027**.

Ferramenta: [idade gestacional pelo ultrassom](https://micalculadoragestacional.com.br/calculadora-gestacional/idade-gestacional-pelo-ultrassom/).

---

## 4. DPP na fertilização in vitro (FIV) e pela concepção

Na FIV o dia da fecundação é conhecido, o que permite um cálculo mais exato:

| Situação | Cálculo da DPP |
|---|---|
| Concepção / fecundação conhecida | data da fecundação + **266 dias** |
| Transferência de embrião no 3º dia (D3) | data da transferência + **263 dias** |
| Transferência de blastocisto no 5º dia (D5) | data da transferência + **261 dias** |

Exemplo: transferência de blastocisto em 5 de setembro de 2026 → DPP = 5/9/2026 + 261 dias = **24 de maio de 2027**.

Ferramenta: [calculadora gestacional pela data da concepção](https://micalculadoragestacional.com.br/calculadora-gestacional/pela-data-da-concepcao/).

---

## 5. Semanas em meses de gravidez

A conversão de semanas em meses é **aproximada**, porque um mês do calendário tem cerca de 4,3 semanas. A divisão abaixo é uma das mais usadas em guias de gestação no Brasil:

| Mês de gravidez | Semanas | Trimestre |
|---|---|---|
| 1º mês | 1 a 4 semanas | 1º trimestre |
| 2º mês | 5 a 8 semanas | 1º trimestre |
| 3º mês | 9 a 13 semanas | 1º trimestre |
| 4º mês | 14 a 17 semanas | 2º trimestre |
| 5º mês | 18 a 22 semanas | 2º trimestre |
| 6º mês | 23 a 27 semanas | 2º trimestre |
| 7º mês | 28 a 31 semanas | 3º trimestre |
| 8º mês | 32 a 35 semanas | 3º trimestre |
| 9º mês | 36 a 40 semanas (até 42) | 3º trimestre |

**Trimestres:** 1º até 13 semanas e 6 dias; 2º de 14 a 27 semanas e 6 dias; 3º a partir de 28 semanas.

**Termo (ACOG):** termo precoce de 37 a 38 semanas e 6 dias; termo completo de 39 a 40 semanas e 6 dias; termo tardio de 41 a 41 semanas e 6 dias. A partir de 42 semanas, pós-termo.

Tabela completa, semana a semana: veja [`tabela-semanas-meses-gravidez.csv`](tabela-semanas-meses-gravidez.csv) ou a página [semanas em meses de gravidez](https://micalculadoragestacional.com.br/semanas-em-meses-de-gravidez/).

---

## 6. Uso em JavaScript

```js
const DIA = 86400000;
function idadeGestacionalDUM(dum, referencia = new Date(), ciclo = 28) {
  const ajuste = ciclo - 28;
  const dias = Math.floor((referencia - dum) / DIA) - ajuste;
  const dpp = new Date(dum.getTime() + (280 + ajuste) * DIA);
  return { semanas: Math.floor(dias / 7), dias: dias % 7, dpp };
}
```

---

## Para blogs e sites: widget gratuito

Blogs de maternidade, sites de saúde, doulas e cursos de enfermagem podem incorporar gratuitamente a calculadora gestacional com o código disponível em **[Calculadora gestacional para blogs e sites](https://micalculadoragestacional.com.br/para-blogs/)**. A calculadora funciona no navegador do leitor, sem cookies e sem coletar dados.

Outras ferramentas: [calculadora gestacional](https://micalculadoragestacional.com.br/calculadora-gestacional/) · [calculadora de semanas de gravidez](https://micalculadoragestacional.com.br/calculadora-de-semanas-de-gravidez/) · [início](https://micalculadoragestacional.com.br/).

---

## Fontes

- Ministério da Saúde. *Caderneta da Gestante*. https://www.gov.br/saude
- ACOG, AIUM e SMFM. Committee Opinion nº 700: Methods for Estimating the Due Date.
- ACOG e SMFM. Committee Opinion nº 579: Definition of Term Pregnancy (2013).

## Licença

Conteúdo e dados: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.pt-br). Ao reutilizar, cite **Mi Calculadora Gestacional** com link para https://micalculadoragestacional.com.br. Código: MIT.
