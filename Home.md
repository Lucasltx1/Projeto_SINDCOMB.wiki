# SINDCOMB — Sistema de Acompanhamento Processual

Sistema web para o setor jurídico do SINDCOMB acompanhar e organizar seus processos em um único ambiente. O uso é restrito à administração e aos advogados; os associados não têm acesso.

## O que o sistema faz

- Cadastra processos a partir do número CNJ, com dados do DataJud e do DJEN.
- Atualiza as movimentações automaticamente e resume cada uma com IA (Qwen).
- Avisa advogados e associados por notificação interna e e-mail.
- Organiza documentos, petições (com modelos e versões) e prazos.
- Controla o acesso por perfil e por processo e registra as ações em auditoria.

## Perfis

| Perfil | Pode |
|---|---|
| Administrador | Gerenciar advogados e associados. Não acessa processos |
| Advogado | Acompanhar os processos em que tem permissão (leitura ou edição) |

## Tecnologias

Next.js, React, TypeScript, FastAPI, PostgreSQL, Redis e Docker Compose.

## Entregas do MVP (3 releases, 4 sprints, 5 semanas)

| Release | Sprint | Duração | Foco |
|---|---|---|---|
| Release 1 | R1 | 2 semanas | Banco de dados, permissões, login, confirmação de e-mail e recuperação de senha |
| Release 2 | 1R2 | 1 semana | Frontend inicial, processos, movimentações, DataJud, DJEN e IA |
| Release 2 | 2R2 | 1 semana | Painel administrativo, notificações, comentários, documentos, petições e prazos |
| Release 3 | 1R3 | 1 semana | Arquivamento, auditoria, segurança, testes, correções e versão final |

## Documentação

1. [[SISTEMA DE ACOMPANHAMENTO PROCESSUAL — SINDCOMB]]: funcionamento e funcionalidades.
2. [[Releases_MVP]]: planejamento das releases e das histórias de usuário.
3. [[Autenticação e acompanhamento processual]]: regras de acesso, integrações e endpoints.
4. [[Auditoria e recuperação de senha]]: recuperação de acesso e auditoria.
5. [[Configuração segura do backend]]: ambiente e segurança.
6. [[TESTES E VALIDAÇÃO DO SISTEMA SINDCOMB]]: testes e checklist de liberação.
7. [[Dívidas técnicas]]: evidências, prioridades e ações de tratamento.

## Equipe

Lucas Mandeta, Jorge Felipe, Felipe Nascimento e Pedro Arthur.

O sistema está em desenvolvimento e a documentação é atualizada conforme o projeto avança.
