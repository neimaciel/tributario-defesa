# Workflow — Execução Fiscal (triagem dos 5 dias)

## Passo 0 — Autópsia da CDA
Requisitos (CTN 202/LEF 2º §5º): origem, fundamento, período, valor, forma de cálculo. Vício não sanável = nulidade. **Linha do tempo do crédito** → rodar `prescricao-decadencia` ANTES de qualquer outra coisa.

## Passo 1 — Árvore dos 5 dias
```
Débito devido e sem tese?
├─ SIM → Transação/parcelamento aberto? → aderir (suspende + CND) | pagar
└─ NÃO/TALVEZ →
    Tese é de ordem pública, provável de plano (prescrição, pagamento provado, ilegitimidade)?
    ├─ SIM → EPE (sem garantia!) — Súm. 393 STJ
    └─ NÃO (precisa de prova/perícia) → GARANTIR + EMBARGOS em 30 dias
```

## Passo 2 — Garantia (se embargos)
Ordem de preferência prática do executado: **seguro garantia/fiança bancária** (LEF 9º; aceitos e não travam caixa) > penhora de bem imóvel > dinheiro (trava caixa; para a Fazenda, é o preferido — art. 11).
Efeito suspensivo dos embargos NÃO é automático: requerer com fumus + periculum (STJ, REsp 1.272.827 — Tema 526).

## Passo 3 — Comparativo em R$ (entregável ao cliente)
```
| Caminho | Desembolso agora | Custo total estimado | Prazo | CND? |
|---|---|---|---|---|
| Pagar | 1.200k | 1.200k | imediato | sim |
| Transação (edital X) | entrada 5% | ~420k (65% desc.) | 60 meses | sim |
| EPE (prescrição) | 0 | honorários | 6-18m | não (CPEN se suspenso) |
| Garantir + embargos | prêmio seguro ~2%/ano | honorários + prêmio | anos | CPEN (206 CTN) |
```

## Certidões
CND (negativa) · **CPEN** (positiva com efeito de negativa — CTN 206): sai com exigibilidade suspensa (151) OU penhora suficiente. Execução ajuizada sem garantia e sem suspensão → **antecipação de garantia** (caução pré-embargos, jurisprudência pacífica) ou tutela.
