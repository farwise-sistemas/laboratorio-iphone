# CLAUDE.md — Laboratório de iPhone do FarWise

Repositório **público** da organização `farwise-sistemas`: só os testes de iPhone (Simulador)
dos apps do FarWise. A regra de teste em celular é a do repositório do FarWise
(`docs/teste-em-celular.md` de `farwise-sistemas/farwise-sistemas`); este arquivo traz só o
que é deste repositório.

## A fronteira (decisão do Marcelo, 17/12/2026)

> **Repositório público** só serve a app **sem login, sem segredo e sem chave no endereço**:
> tudo o que o teste devolve (foto, registro, endereço) fica público. **Nunca** Farol, FPL ou
> SIS.

- O roteiro (`.github/workflows/iphone.yml`) **não recebe segredo nem variável de conta** e só
  aceita os endereços públicos dos apps do FarWise (lista fechada). Não acrescentar nenhum.
- Só `workflow_dispatch`; `permissions: contents: read`; ações presas por SHA completo.

## Regras mínimas

1. **Linguagem acessível**: quem lê não é técnico; o relatório segue o formato do `CLAUDE.md`
   do FarWise.
2. **GitHub é do Claude.** Mudança por branch `tarefa/<nº>-<assunto>` e pull request — a `main`
   é protegida (sem push direto, sem força, sem apagar). Merge do Claude, depois de ler o diff.
3. **Segredos jamais aqui** — nem no repositório, nem em *Settings → Secrets*. `.env*` e
   `.claude/settings.local.json` estão no `.gitignore`.
4. **Prova, não impressão**: «rodou» não é verificação; a prova é a foto e o relatório do
   artefato. Antes de escrever, conferir conta e repositório (`gh api user --jq .login`,
   `git remote -v`) no mesmo comando.
5. **Fluxos nascem no FarWise** (`testes-celular/`) e são copiados para cá; o que se acertar
   aqui volta para lá por pull request no repositório do FarWise.
