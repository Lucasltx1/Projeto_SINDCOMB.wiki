# Inventário e política de retenção de anexos — Issue #57

## Objetivo

Documentar o comportamento de preservação dos anexos processuais após a exclusão ou anonimização de usuários, bem como os mecanismos desenvolvidos para identificar possíveis inconsistências no armazenamento.

## Implementações realizadas

- **PR #63:** proposta de política de retenção de anexos, incluindo responsabilidades, revisão humana, tratamento de backups e critérios de aceite.
- **PR #64:** testes automatizados de preservação de anexos durante a anonimização de advogados e associados.
- **PR #67:** desenvolvimento de ferramenta de inventário não destrutivo, testes automatizados com dados fictícios e documentação operacional.

As alterações foram integradas à branch `main`, com verificações automatizadas aprovadas no GitHub Actions.

## Funcionamento do inventário

A ferramenta compara os registros da tabela `documento` com os arquivos existentes no diretório de armazenamento e identifica:

- Referências a arquivos inexistentes.
- Arquivos sem correspondência no banco de dados.
- Caminhos de armazenamento inseguros.
- Referências duplicadas.
- Documentos sem autoria associada.

O procedimento é executado em modo somente leitura, sem excluir arquivos ou modificar registros.

## Validação

Foram criados testes automatizados utilizando arquivos fictícios e diretórios temporários. As verificações do Pull Request #67 foram aprovadas.

Esses testes não substituem a execução do inventário em um ambiente autorizado e representativo, nem comprovam uma política definitiva de retenção.

## Pendências

A Issue #57 permanece aberta até que a equipe e o responsável pelos dados:

1. Aprovem a política de retenção, os prazos e as responsabilidades.
2. Realizem o levantamento autorizado de anexos e backups.
3. Implementem e validem o procedimento definitivo, caso necessário.
4. Registrem as evidências operacionais e o aceite final.

**Observação:** nenhuma exclusão automática de arquivos foi implementada ou autorizada.

## Referências

- [Issue #57](https://github.com/Lucasltx1/Projeto_SINDCOMB/issues/57)
- [PR #63](https://github.com/Lucasltx1/Projeto_SINDCOMB/pull/63)
- [PR #64](https://github.com/Lucasltx1/Projeto_SINDCOMB/pull/64)
- [PR #67](https://github.com/Lucasltx1/Projeto_SINDCOMB/pull/67)
- [Documentação do inventário](https://github.com/Lucasltx1/Projeto_SINDCOMB/blob/main/docs/inventario-anexos-issue-57.md)
- [Proposta de política de retenção](https://github.com/Lucasltx1/Projeto_SINDCOMB/blob/main/docs/proposta-retencao-anexos-issue-57.md)