
# Issue #57 — Política de Retenção e Inventário de Anexos

**Projeto:** Sistema de Acompanhamento Processual — SINDCOMB  
**Área:** Backend, Banco de Dados e Segurança  
**Situação:** Etapa técnica desenvolvida e testada; aguardando aprovação da política de retenção.

---

## 1. Objetivo

A Issue #57 trata da preservação e do descarte de anexos processuais após a exclusão ou anonimização de usuários no SINDCOMB.

Atualmente, a exclusão de um usuário pode anonimizar suas informações e desvincular sua autoria, mas não remove automaticamente os documentos armazenados.

O objetivo é estabelecer mecanismos seguros para identificar, preservar e, quando autorizado, tratar esses arquivos conforme uma política de retenção aprovada pela equipe.

## 2. Implementações realizadas

- **PR #63 — Política de retenção:** elaboração de uma proposta documental contendo regras de conservação, responsabilidades, exceções e tratamento de backups.
- **PR #64 — Preservação de anexos:** testes automatizados para verificar que a anonimização de advogados e associados não remove automaticamente arquivos vinculados aos processos.
- **PR #67 — Inventário não destrutivo:** desenvolvimento de uma ferramenta que compara os metadados dos documentos com os arquivos armazenados.
- **PR #68 — Validação integrada:** ampliação dos testes de segurança e integração com PostgreSQL 17 em ambiente temporário.

Os PRs #63, #64, #67 e #68 foram integrados à branch `main`.

## 3. Funcionamento do inventário

A ferramenta permite identificar:

- Arquivos físicos sem correspondência no banco de dados.
- Registros que apontam para arquivos inexistentes.
- Referências duplicadas.
- Caminhos inseguros e links simbólicos.
- Documentos sem autoria associada.
- Problemas durante a leitura dos diretórios.

O inventário funciona em **modo somente leitura**, sem excluir arquivos, alterar registros ou modificar backups.

Os arquivos físicos ficam no diretório definido por `SINDCOMB_STORAGE_DIR`, enquanto os metadados são armazenados na tabela `documento` do PostgreSQL.

A identificação de um arquivo órfão ou de um documento sem autoria não autoriza sua exclusão.

## 4. Testes e resultados

Os testes foram desenvolvidos em Python, utilizando `unittest`, SQLAlchemy, diretórios temporários e PostgreSQL 17 no GitHub Actions.

Foram verificados cenários envolvendo preservação de anexos, caminhos inválidos, arquivos ausentes, links simbólicos e proteção das informações apresentadas no relatório.

O teste integrado também confirmou que a consulta ao PostgreSQL ocorreu em uma transação somente leitura.

### Resultados do PR #68

| Verificação | Resultado |
|---|---|
| Backend | 116 testes aprovados |
| Integração PostgreSQL | Aprovada |
| Frontend | Aprovada |
| Playwright | Aprovado |
| GitGuardian | Nenhum segredo detectado |

**Evidência:** [Execução dos testes no GitHub Actions](https://github.com/Lucasltx1/Projeto_SINDCOMB/actions/runs/49950502875).

Os testes utilizaram dados fictícios e ambientes temporários, sem modificar anexos reais.

## 5. Pendências

Ainda são necessárias as seguintes atividades:

- [ ] Aprovar a política de retenção, incluindo prazos, responsabilidades e exceções.
- [ ] Realizar o levantamento dos anexos e backups afetados em ambiente autorizado.
- [ ] Implementar e testar o tratamento definitivo, caso necessário.
- [ ] Registrar as evidências operacionais e obter o aceite final da equipe.

Nenhum procedimento automático de descarte foi implementado.

**A Issue #57 permanece aberta até a conclusão dessas etapas.**

## 6. Documentação e referências

### Pull Requests

- [PR #63 — Proposta de política de retenção](https://github.com/Lucasltx1/Projeto_SINDCOMB/pull/63)
- [PR #64 — Testes de preservação](https://github.com/Lucasltx1/Projeto_SINDCOMB/pull/64)
- [PR #67 — Ferramenta de inventário](https://github.com/Lucasltx1/Projeto_SINDCOMB/pull/67)
- [PR #68 — Validação integrada](https://github.com/Lucasltx1/Projeto_SINDCOMB/pull/68)
- [PR #69 — Documentação complementar](https://github.com/Lucasltx1/Projeto_SINDCOMB/pull/69)

### Documentação técnica

- [Proposta de política de retenção](https://github.com/Lucasltx1/Projeto_SINDCOMB/blob/main/docs/proposta-retencao-anexos-issue-57.md)
- [Inventário não destrutivo](https://github.com/Lucasltx1/Projeto_SINDCOMB/blob/main/docs/inventario-anexos-issue-57.md)
- [Evidências dos testes](https://github.com/Lucasltx1/Projeto_SINDCOMB/blob/main/docs/evidencias-testes-issue-57.md)
- [Issue #57](https://github.com/Lucasltx1/Projeto_SINDCOMB/issues/57)

---


## 7. Atualização — PR #70

O PR #70 foi integrado à branch `main`, complementando a preparação técnica da Issue #57.

### Atividades realizadas

- Elaboração de uma matriz de decisão para aprovação da política de retenção, incluindo prazos, responsabilidades, exceções e procedimentos de descarte.
- Criação de testes com anexos fictícios para identificar arquivos órfãos, referências ausentes e duplicidades.
- Simulação de backup em arquivo ZIP e restauração em diretório temporário.
- Verificação da integridade dos arquivos por SHA-256.
- Preparação de documentação técnica e checklist de revisão e aceite para a equipe.

### Resultados

O GitHub Actions executou **117 testes de backend**, todos aprovados, incluindo o novo teste de backup e restauração de anexos fictícios.

As verificações do frontend, Playwright e GitGuardian também foram aprovadas.

Nenhum arquivo, banco de dados ou backup real foi alterado durante os testes.

### Situação atual

A preparação técnica foi ampliada e validada por testes automatizados.

A Issue #57 permanece aberta, aguardando:

- Aprovação da política de retenção pela equipe.
- Inventário operacional autorizado de anexos e backups.
- Implementação do tratamento definitivo, caso necessário.
- Registro das evidências operacionais e aceite final.

**Referências:**

- [PR #70](https://github.com/Lucasltx1/Projeto_SINDCOMB/pull/70)
- [Issue #57](https://github.com/Lucasltx1/Projeto_SINDCOMB/issues/57)


## Conclusão

A preparação técnica da Issue #57 avançou com a elaboração da proposta de retenção, a implementação do inventário não destrutivo e a ampliação dos testes automatizados.

Os testes foram aprovados no GitHub Actions. Entretanto, a conclusão integral da issue ainda depende da aprovação da política de retenção, da execução do inventário operacional autorizado e do aceite final da equipe.
