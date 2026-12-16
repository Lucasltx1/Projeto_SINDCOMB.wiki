## Testes automatizados e evidências — Atualização de 16/12/2026

Foram implementados testes automatizados para validar a preservação dos documentos anexados após a anonimização de usuários e associados no SINDCOMB.

**Testes realizados:**
- Preservação do arquivo físico e dos metadados essenciais após a anonimização de um advogado.
- Preservação dos anexos após a anonimização de um associado.

Os testes utilizaram arquivos fictícios e diretórios temporários, sem alterar arquivos reais ou dados de produção.

### Resultados

Os testes foram executados automaticamente pelo GitHub Actions, utilizando a suíte `unittest` do backend.

- **108 testes executados**
- **108 testes aprovados**
- **0 falhas**
- CI do backend e frontend aprovada.
- Verificações de segurança aprovadas no Pull Request #64.

### Situação atual

A proposta de política de retenção, os testes automatizados e o relatório de evidências estão integrados à branch `main`.

A exclusão de usuários continua preservando os documentos processuais, sem implementar descarte automático.

A Issue #57 permanece aberta até a aprovação da política de retenção pela equipe, a realização do inventário dos anexos e backups e a validação das medidas adicionais necessárias.

### Referências

- [Issue #57](https://github.com/Lucasltx1/Projeto_SINDCOMB/issues/57)
- [Pull Request #64](https://github.com/Lucasltx1/Projeto_SINDCOMB/pull/64)
- [Relatório completo de evidências](https://github.com/Lucasltx1/Projeto_SINDCOMB/blob/main/docs/evidencias-testes-issue-57.md)
- [Proposta de política de retenção](https://github.com/Lucasltx1/Projeto_SINDCOMB/blob/main/docs/proposta-retencao-anexos-issue-57.md)