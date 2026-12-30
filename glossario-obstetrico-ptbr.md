# Glossário obstétrico pt-BR para desenvolvedores: DUM, DPP, IG, CCN e outros termos

Este glossário reúne as siglas e os termos mais usados em calculadoras gestacionais e em cartões de pré-natal no Brasil. Ele serve de referência para quem cria apps, planilhas ou conteúdos sobre gravidez em português.

> Conteúdo educativo. Não substitui orientação médica.

| Termo / sigla | Significado | Observação para implementação |
|---|---|---|
| **DUM** | Data da última menstruação (primeiro dia) | Ponto de partida padrão da contagem da idade gestacional |
| **IG** | Idade gestacional | Expressa em semanas completas + dias (ex.: 24s3d) |
| **DPP** | Data provável do parto | DUM + 280 dias (regra de Naegele: DUM + 7 dias − 3 meses + 1 ano) |
| **CCN** | Comprimento cabeça-nádega | Medida do ultrassom usada para datar a gestação no 1º trimestre |
| **DBP** | Diâmetro biparietal | Medida da cabeça fetal, usada na biometria do 2º/3º trimestre |
| **CF** | Comprimento do fêmur | Componente da biometria fetal |
| **CA** | Circunferência abdominal | Usada na estimativa de peso fetal |
| **BCF** | Batimentos cardíacos fetais | Registrados nas consultas de pré-natal |
| **AU** | Altura uterina | Medida em cm; a partir de ~20 semanas costuma acompanhar a IG |
| **G P A** | Gestações, partos e abortos | Histórico obstétrico (ex.: G2P1A0) |
| **Idade embrionária** | Tempo desde a concepção | Cerca de 2 semanas a menos que a IG em ciclos de 28 dias |
| **A termo** | 37s0d a 41s6d | Pré-termo: antes de 37s0d; pós-termo: a partir de 42s0d |
| **Trimestres** | 1º: até 13s6d · 2º: 14s0d–27s6d · 3º: 28s0d em diante | Use limites em dias para evitar ambiguidade |

## Como os termos se conectam

1. A partir da **DUM** calcula-se a **IG** e a **DPP**. Para testar casos, a [Mi Calculadora Gestacional](https://micalculadoragestacional.com.br/) faz esse cálculo online, e há um guia específico para [calcular a DPP](https://micalculadoragestacional.com.br/data-provavel-do-parto/).
2. Se o ultrassom do 1º trimestre (pelo **CCN**) divergir da DUM além do limite clínico aceito, a datação passa a seguir o ultrassom. Veja como funciona a [idade gestacional pelo ultrassom](https://micalculadoragestacional.com.br/calculadora-gestacional/idade-gestacional-pelo-ultrassom/).
3. A **idade embrionária** só deve ser exibida quando a data da concepção é conhecida (por exemplo, em FIV).

## Licença

CC BY 4.0 — parte do repositório [calculadora-gestacional-br](https://github.com/MUHAMMAD-JI/calculadora-gestacional-br).
