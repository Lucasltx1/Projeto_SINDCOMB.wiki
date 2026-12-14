# SINDCOMB — Sistema de Acompanhamento Processual

Bem-vindo à Wiki do **Projeto SINDCOMB**.

## Apresentação

O projeto tem como objetivo desenvolver um sistema para auxiliar o setor jurídico do SINDCOMB no acompanhamento e na organização dos processos relacionados aos associados.

A proposta é centralizar as informações processuais em um único ambiente, facilitando o trabalho dos advogados, reduzindo atividades manuais e proporcionando maior organização e segurança.

O sistema é destinado à administração do SINDCOMB e aos profissionais do setor jurídico. Os associados não terão acesso direto ao sistema.

## Documentação do Projeto

Esta Wiki reúne a documentação funcional e técnica do SINDCOMB, incluindo o funcionamento do sistema, as regras de segurança, os procedimentos de teste e as principais funcionalidades.

### Documentos disponíveis

1. **[[SISTEMA DE ACOMPANHAMENTO PROCESSUAL — SINDCOMB]]** — Apresentação do projeto, funcionamento, funcionalidades e benefícios esperados.

2. **[[TESTES E VALIDAÇÃO DO SISTEMA SINDCOMB]]** — Ambiente de desenvolvimento, estratégias de teste, procedimentos de validação e checklist de liberação.

3. **[[Configuração segura do backend]]** — Configuração do ambiente, variáveis de segurança, autenticação e proteção dos serviços.

4. **[[Autenticação e acompanhamento processual]]** — Regras de acesso, autenticação, integrações, acompanhamento dos processos e endpoints da API.

5. **[[Auditoria e recuperação de senha]]** — Recuperação de acesso, registro de operações, auditoria e testes automatizados.

6. **[[Dívidas técnicas]]** — Evidências, prioridades e ações em acompanhamento.

## Desenvolvimento e Validação

O sistema está em desenvolvimento, e suas funcionalidades são implementadas e validadas pela equipe responsável pelo projeto.

Os testes também são executados no CI. A suíte Playwright usa Chromium, dados fictícios e, nos cenários integrados, Docker, PostgreSQL, Redis e MailDev; consulte a página de testes para o escopo e as limitações.

A documentação poderá ser atualizada conforme o desenvolvimento do sistema avançar.

## Objetivo Final

Disponibilizar uma ferramenta que concentre as principais atividades de acompanhamento processual do SINDCOMB, tornando o trabalho do setor jurídico mais organizado, rápido e seguro.
