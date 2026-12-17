# Inventário e retenção de anexos — Issue #57

## Objetivo

Documentar o tratamento dos anexos processuais após a exclusão ou anonimização de usuários, garantindo sua preservação até que a equipe aprove uma política definitiva de retenção e descarte.

## Desenvolvimento realizado

Foram implementadas e documentadas as seguintes melhorias:

- **PR #63:** proposta de política de retenção de anexos.
- **PR #64:** testes de preservação dos arquivos durante a anonimização de usuários.
- **PR #67:** ferramenta de inventário não destrutivo para identificar arquivos ausentes, órfãos, referências duplicadas e caminhos inseguros.
- **PR #68:** ampliação dos testes automatizados e validação da leitura de metadados em PostgreSQL 17 temporário.

## Resultados dos testes

A execução do GitHub Actions referente ao PR #68 foi concluída com sucesso.

- 116 testes de backend aprovados.
- Teste integrado com PostgreSQL executado e aprovado.
- Verificações do frontend e Playwright aprovadas.
- GitGuardian sem detecção de segredos.

Os testes utilizaram ambientes temporários e dados fictícios, sem alterar documentos reais.

## Situação atual

A preparação técnica e os testes automatizados foram ampliados e integrados ao projeto.

Entretanto, a política de retenção ainda necessita de aprovação da equipe. Também estão pendentes o inventário autorizado dos anexos e backups, a definição do tratamento definitivo e seu aceite operacional.

A Issue #57 permanece aberta até a conclusão dessas etapas.

## Documentação e referências

- [Issue #57](https://github.com/Lucasltx1/Projeto_SINDCOMB/issues/57)
- [PR #67 — Inventário não destrutivo](https://github.com/Lucasltx1/Projeto_SINDCOMB/pull/67)
- [PR #68 — Validação integrada](https://github.com/Lucasltx1/Projeto_SINDCOMB/pull/68)
- [PR #69 — Documentação das evidências](https://github.com/Lucasltx1/Projeto_SINDCOMB/pull/69)
- [Execução dos testes no GitHub Actions](https://github.com/Lucasltx1/Projeto_SINDCOMB/actions/runs/49950502875)