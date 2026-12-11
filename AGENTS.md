# AGENTS.md — contexto do projeto (leia antes de qualquer tarefa)

> Todo agente desta cadeia lê este arquivo antes de trabalhar.
> Preencha os campos entre colchetes com os dados do seu projeto.

## Projeto
- **Nome:** [ex.: e-PDFF — Canalização]
- **Objetivo:** [ex.: implementar a jornada do cadastro de uma canalização]
- **Repositório:** [ex.: agentesIA-WA/cadeia-agentes]
- **Quadro:** GitHub Projects — colunas Backlog → Em andamento → Em revisão → Pronto

## Stack
- **Linguagem/framework:** [ex.: OutSystems Reactive Web / Node.js v20 / Python]
- **Banco de dados:** [ex.: PostgreSQL / Supabase]
- **Testes:** [ex.: Cypress / Playwright / Jest]
- **Deploy:** [ex.: Vercel]

## Como rodar
```bash
[ex.: npm install && npm run dev]
```

## Como testar
```bash
[ex.: npm test]
```

## Padrões obrigatórios
- Uma branch por story: `feature/<id-da-story>` (ex.: `feature/canalizacao-cadastro`).
- Commits pequenos, em português, no formato: `tipo: descrição` (ex.: `feat: adiciona validação de faixa duplicada`).
- Nenhum segredo (senha, chave, token) em código — só em variáveis de ambiente ou GitHub Secrets.
- Todo Pull Request precisa de testes verdes e revisão antes do merge.
- Código e comentários em português; nomes de variáveis e funções em inglês.

## A cadeia de agentes
1. Requisitos (`.agents/01-requisitos.md`)
2. Arquitetura (`.agents/02-arquitetura.md`)
3. Código (`.agents/03-codigo.md`)
4. Testes (`.agents/04-testes.md`)
5. Revisão (`.agents/05-revisao.md`)
6. Status (`.agents/06-status.md`)

**Regra da cadeia:** cada agente faz só a sua parte e devolve o resultado para revisão humana antes de passar adiante. Nenhum agente faz merge, deploy ou envio externo sozinho.
