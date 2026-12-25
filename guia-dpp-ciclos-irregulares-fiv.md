# Guia Técnico: Cálculo da Data Provável do Parto (DPP) em Ciclos Irregulares e FIV

Este guia documenta as fórmulas obstétricas utilizadas para estimar a **Data Provável do Parto (DPP)** e a idade gestacional em cenários fora do ciclo padrão de 28 dias, incluindo ciclos curtos/longos, data da concepção conhecida e fertilização in vitro (FIV).

## 1. Fórmulas de Referência

| Cenário | Fórmula da DPP | Observação clínica |
| :--- | :--- | :--- |
| DUM (ciclo padrão 28 dias) | `DUM + 280 dias` | Regra de Naegele clássica (40 semanas). |
| DUM (ciclo regular ≠ 28 dias) | `DUM + 280 + (ciclo - 28) dias` | Ajusta a variação da fase folicular mantendo fase lútea ~14 dias. |
| Data da concepção / ovulação | `Concepção + 266 dias` | Equivale a 38 semanas embrionárias (40 semanas gestacionais). |
| FIV — Transferência D3 | `Transferência + 263 dias` | Não redatar pelo ultrassom (data embrionária conhecida). |
| FIV — Blastocisto D5 | `Transferência + 261 dias` | Não redatar pelo ultrassom (data embrionária conhecida). |

## 2. Casos de Teste de Validação (ISO 8601)

| Entrada | Parâmetro | DPP Esperada |
| :--- | :--- | :--- |
| DUM `2026-06-01` | Ciclo `28` dias | `2027-03-08` |
| DUM `2026-06-01` | Ciclo `35` dias | `2027-03-15` |
| DUM `2026-06-01` | Ciclo `24` dias | `2027-03-04` |
| Concepção `2026-06-15` | Ovulação confirmada | `2027-03-08` |
| FIV D5 `2026-06-20` | Blastocisto | `2027-03-08` |

## 3. Ferramentas Interativas de Referência (pt-BR)

- [Calculadora de Data Provável do Parto (DPP)](https://micalculadoragestacional.com.br/data-provavel-do-parto/) — cálculo rápido da DPP com suporte a diferentes durações de ciclo.
- [Cálculo gestacional pela data da concepção](https://micalculadoragestacional.com.br/calculadora-gestacional/pela-data-da-concepcao/) — ideal para ciclos irregulares, teste de ovulação positivo ou FIV.
- [Calculadora de semanas de gravidez](https://micalculadoragestacional.com.br/calculadora-de-semanas-de-gravidez/) — acompanhamento semanal e trimestral da gestação.
- [Calculadora Gestacional online](https://micalculadoragestacional.com.br/calculadora-gestacional/) — painel completo de idade gestacional em português.

---
*Conteúdo educativo de referência técnica. Não substitui o acompanhamento médico no pré-natal.*
