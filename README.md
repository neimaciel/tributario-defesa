# 🏦 Defesa Fiscal e Transação Tributária

> Empresa citada em execução fiscal tem 5 dias e três caminhos — embargos, exceção de pré-executividade ou transação. Esta skill compara o custo total de cada um, caça a prescrição (a tese que mais extingue execução) e destrava a certidão que a empresa precisa para operar.

**No dia a dia:** *A execução fiscal de R$ 1,2 mi chegou e o financeiro entrou em pânico: garantir o juízo travaria o caixa. A skill roda a triagem — a CDA cobra períodos com mais de 5 anos entre a constituição e o despacho citatório: prescrição arguível por exceção de pré-executividade, sem garantir um centavo. E para o saldo que sobreviver, o edital de transação aberto dá 65% de desconto. O caixa respira, a CND sai, e a empresa segue vendendo.*

## Por que usar

- 🌳 **Árvore de decisão dos 5 dias** — pagar × garantir+embargar × EPE × transacionar, com custo total de cada caminho
- ⏱️ **Caça à prescrição** — decadência (CTN 173/150) × prescrição (174) × intercorrente (Tema 566 STJ): os marcos que extinguem
- 🏛️ **Defesa administrativa** — impugnação com efeito suspensivo (CTN 151, III), CARF/conselhos estaduais
- 🤝 **Transação tributária** — modalidades da Lei 13.988, rating do crédito e comparativo com parcelamento
- 📜 **CND destravada** — garantia antecipada, tutela: a certidão que mantém a empresa licitando e financiando

## Instalação por modelo de IA

| Plataforma | Como instalar |
|---|---|
| **Claude Code** (recomendado) | `git clone https://github.com/neimaciel/tributario-defesa ~/.claude/skills/tributario-defesa` → invocar com `/tributario-defesa` |
| **Claude.ai / Claude Desktop** | Criar Projeto "Defesa Fiscal e Transação Tributária" → colar `SKILL.md` nas instruções → subir `workflows/`, `templates/` e `lib/` como conhecimento |
| **ChatGPT (GPT personalizado)** | Criar GPT → `SKILL.md` em *Instructions* → `workflows/`, `templates/`, `lib/` em *Knowledge* → ativar *Code Interpreter* para cálculos |
| **Gemini (Gem)** | Criar Gem "Defesa Fiscal e Transação Tributária" com `SKILL.md` nas instruções + arquivos anexados |
| **Gemini CLI** | Clonar o repo e referenciar o caminho no `GEMINI.md` do projeto |
| **Cursor / Windsurf / Codex CLI** | Clonar no repo do escritório e apontar `.cursor/rules` / `AGENTS.md` para `SKILL.md` |

> Regra de ouro: `SKILL.md` é sempre a **instrução de sistema**; `workflows/`, `templates/` e `lib/`
> são a **base de conhecimento**; `scripts/` (quando houver) só executa em plataformas com runtime.


## Comandos

```
/tributario-defesa citado            # triagem dos 5 dias (LEF art. 8º)
/tributario-defesa prescricao        # decadência, prescrição e intercorrente
/tributario-defesa defesa-adm        # impugnação e recursos administrativos
/tributario-defesa transacao         # modalidades e simulação de descontos
/tributario-defesa certidao          # destravar CND/CPEN
```

## Aviso — ferramenta de apoio, não substituto

Esta skill instrumenta o advogado; **não** substitui julgamento profissional.
Estratégia processual, decisão de acordo e casos sensíveis são decisão humana —
artefatos que exigem essa decisão saem marcados `STATUS: AGUARDANDO DECISÃO DO ADVOGADO`.
Toda citação legal deve ser conferida na fonte antes do protocolo.

---
**Mantenedor:** [@neimaciel](https://github.com/neimaciel) · Suíte skills-advocacia · MIT
