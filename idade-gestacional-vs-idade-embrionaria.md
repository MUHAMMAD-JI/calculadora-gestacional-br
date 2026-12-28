# Idade gestacional vs. idade embrionária (idade da concepção)

> Parte do projeto **calculadora-gestacional-br** — referências abertas (CC BY 4.0) em português para cálculos obstétricos.

Muita gente se confunde ao comparar a "semana de gravidez" dita pelo obstetra com a idade real do bebê. São duas contagens diferentes:

| Contagem | Começa em | Uso |
|---|---|---|
| **Idade gestacional (IG)** | 1º dia da última menstruação (DUM) | padrão clínico no pré-natal, DPP, trimestres |
| **Idade embrionária / conceptual** | dia da fecundação | embriologia, FIV, alguns laudos |

Num ciclo regular de 28 dias, a ovulação ocorre por volta do 14º dia, então:

```
idade embrionária ≈ idade gestacional − 14 dias
```

Exemplo: com **10 semanas de gestação**, o embrião tem cerca de **8 semanas desde a concepção**.

## Fórmulas úteis

| Ponto de partida | Data provável do parto (DPP) |
|---|---|
| DUM (ciclo de 28 dias) | DUM + 280 dias (regra de Naegele) |
| Data da concepção / ovulação | concepção + 266 dias |
| FIV – transferência de embrião D3 | transferência + 263 dias |
| FIV – transferência de blastocisto D5 | transferência + 261 dias |

Para fazer a conta automaticamente a partir da fecundação, há a [calculadora gestacional pela data da concepção](https://micalculadoragestacional.com.br/calculadora-gestacional/pela-data-da-concepcao/). Para traduzir o resultado em meses (por exemplo, "22 semanas = 5º mês"), veja a [tabela de semanas em meses de gravidez](https://micalculadoragestacional.com.br/semanas-em-meses-de-gravidez/).

## Código (JavaScript)

```js
const DAY = 86400000;
function igPelaConcepcao(dataConcepcao, hoje = new Date()) {
  const diasDesdeConcepcao = Math.floor((hoje - dataConcepcao) / DAY);
  const diasIG = diasDesdeConcepcao + 14;           // converte para contagem pela DUM
  return { semanas: Math.floor(diasIG / 7), dias: diasIG % 7,
           dpp: new Date(dataConcepcao.getTime() + 266 * DAY) };
}
console.log(igPelaConcepcao(new Date(2026, 7, 15), new Date(2026, 11, 28)));
// { semanas: 21, dias: 2, dpp: 2027-05-08 }
```

## Cuidados

- Ultrassom do 1º trimestre (CCN) é a referência mais precisa quando a DUM é incerta.
- Em FIV, a data da transferência e o dia do embrião (D3/D5) definem a IG com exatidão.
- Conteúdo informativo; não substitui o acompanhamento pré-natal.

Quer colocar uma calculadora gestacional gratuita no seu blog ou site? Veja o [widget da Mi Calculadora Gestacional para blogs](https://micalculadoragestacional.com.br/para-blogs/).
