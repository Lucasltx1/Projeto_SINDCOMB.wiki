
# TESTES E VALIDAÇÃO DO SISTEMA SINDCOMB

## Estado da automação Playwright — 15/12/2026

Há doze testes em Chromium: sete cenários de interface usam API simulada, três cobrem o cliente HTTP e dois exercitam API, PostgreSQL, Redis e MailDev em ambiente Docker isolado. Eles abrangem autenticação (US-03), recuperação de senha (US-05), consulta de processo (US-08), uma verificação de permissão (US-02), respostas JSON, carregamento de processos e edição de modelos de petição. Em 14/12/2026, os dez testes então existentes passaram no [CI da main](https://github.com/Lucasltx1/Projeto_SINDCOMB/actions/runs/49321764083), na revisão `68c3fd9`; esse resultado não comprova a execução dos dois testes adicionados posteriormente.

Os casos, pré-condições, comandos e resultados esperados estão em [`docs/testes-playwright.md`](https://github.com/Lucasltx1/Projeto_SINDCOMB/blob/main/docs/testes-playwright.md). `yarn test:e2e`, na pasta `frontend`, executa os dez testes locais; `./scripts/run-playwright-integration.sh`, na raiz, executa os doze. O CI publica o relatório HTML e os traces como artefato. Use apenas dados fictícios.

Essa cobertura é **parcial**: não comprova todos os fluxos, navegadores, integrações judiciais, segurança, desempenho ou critérios de liberação abaixo. As seções seguintes são um plano e checklist da equipe, não um registro de que tudo foi executado.

## 1. PRINCÍPIO

A equipe de desenvolvimento não possui um servidor separado para testes e homologação.

Por esse motivo, todo o desenvolvimento, validação e correção do sistema serão realizados localmente pela própria equipe.

O servidor do SINDCOMB somente será utilizado na etapa de implantação da versão final.

A versão entregue deverá, portanto, ser previamente testada e considerada pronta para produção antes de ser encaminhada ao responsável pelo servidor.

## 2. AMBIENTE DE DESENVOLVIMENTO

Cada integrante da equipe deverá possuir um ambiente local capaz de executar o sistema.

Sempre que possível, a estrutura local deverá reproduzir a arquitetura final utilizando Docker.

O ambiente poderá conter:

- Frontend
- Backend
- PostgreSQL
- Redis
- Workers
- Object Storage
- Serviço de e-mail para testes
- Simuladores ou mocks das integrações externas

O objetivo é garantir que a aplicação seja executada de maneira semelhante ao ambiente de produção.

## 3. PADRONIZAÇÃO DO AMBIENTE

Para evitar que o sistema funcione em apenas um computador, a equipe deverá padronizar o ambiente utilizando containers e arquivos de configuração versionados.

O projeto deverá conter os arquivos necessários para que qualquer membro da equipe consiga iniciar o ambiente local.

Exemplo:

```bash
docker compose up -d
```

O ambiente deverá iniciar automaticamente os serviços necessários.

## 4. TESTES REALIZADOS LOCALMENTE

Toda funcionalidade deverá ser testada pela própria equipe antes de ser considerada concluída.

Os testes deverão incluir:

- Testes unitários
- Testes de integração
- Testes funcionais
- Testes de segurança
- Testes de permissões
- Testes de desempenho
- Testes de sincronização
- Testes de notificações
- Testes de documentos
- Testes de petições
- Testes de recuperação de senha
- Testes de auditoria

## 5. TESTES FUNCIONAIS

A equipe deverá simular o uso real do sistema.

Exemplo:

```text
Administrador cria advogado
↓
Advogado recebe acesso
↓
Advogado realiza primeiro login
↓
Sistema exige alteração da senha
↓
Advogado acessa o sistema
↓
Administrador vincula advogado ao processo
↓
Advogado acessa o processo
↓
Advogado registra andamento
↓
Sistema registra auditoria
↓
Sistema cria notificação
↓
Sistema envia e-mail
↓
Advogado consulta a notificação
```

Os fluxos não cobertos pela automação deverão ser executados manualmente pela equipe.

## 6. SIMULAÇÃO DOS PROCESSOS JUDICIAIS

Como o ambiente local não estará conectado ao servidor de produção do SINDCOMB, deverão ser utilizados dados simulados e, quando necessário, mocks das integrações externas.

Deverão ser simulados eventos como:

- Novo andamento
- Intimação
- Despacho
- Sentença
- Petição protocolada
- Alteração de situação
- Novo documento
- Prazo processual

O objetivo é verificar se o sistema reage corretamente aos eventos recebidos.

## 7. TESTES DE SINCRONIZAÇÃO

A equipe deverá simular a chegada de dados externos.

Exemplo:

```text
Fonte judicial simulada
↓
Conector
↓
Sistema de normalização
↓
Processo SINDCOMB
↓
Novo andamento
↓
Auditoria
↓
Notificação
↓
E-mail
```

Também deverão ser simulados:

- Evento duplicado
- Resposta inválida
- Timeout
- Serviço indisponível
- Erro de autenticação
- Dados incompletos
- Grande quantidade de eventos

## 8. TESTES DE DUPLICIDADE

O mesmo evento processual deverá ser enviado diversas vezes durante os testes.

**Resultado esperado:**

O sistema deverá registrar o evento somente uma vez.

Exemplo:

```text
Evento recebido 5 vezes
↓
1 registro criado
↓
4 eventos ignorados como duplicados
```

## 9. TESTES DE PERMISSÃO

A equipe deverá criar usuários fictícios para testar diferentes níveis de acesso.

Exemplo:

- Administrador
- Advogado A
- Advogado B

**Processo 001:**

- Advogado A possui acesso.
- Advogado B não possui acesso.

A equipe deverá tentar acessar o processo utilizando a conta do Advogado B.

**Resultado esperado:**

Acesso negado.

Também deverá ser testado acesso direto à API para garantir que a proteção não dependa apenas do frontend.

## 10. TESTES DE SEGURANÇA

A equipe deverá tentar executar ações não autorizadas.

Exemplos:

- Acessar processo sem permissão.
- Alterar processo sem permissão.
- Baixar documento sem permissão.
- Alterar permissões.
- Manipular identificadores enviados pela API.
- Utilizar endpoints sem autenticação.
- Utilizar token inválido.
- Utilizar token expirado.
- Recuperar senha com token inválido.

Todos deverão resultar em bloqueio adequado.

## 11. TESTES DE NOTIFICAÇÕES

A equipe deverá verificar:

- Criação da notificação.
- Contador de notificações não lidas.
- Marcação como lida.
- Filtros.
- Redirecionamento para o processo.
- Identificação dos advogados envolvidos.
- Identificação dos associados vinculados.
- Envio de e-mail.
- Falha no envio.
- Nova tentativa automática.

## 12. TESTES DE PETIÇÕES

Deverão ser testados:

- Criação.
- Edição.
- Salvamento automático.
- Utilização de modelos.
- Preenchimento das variáveis.
- Versionamento.
- Revisão.
- Aprovação.
- Geração de DOCX.
- Geração de PDF.

## 13. TESTES DE DOCUMENTOS

Deverão ser testados:

- Upload.
- Download.
- Visualização.
- Permissões.
- Tipos de arquivo permitidos.
- Limite de tamanho.
- Integridade.
- Armazenamento.
- Exclusão quando autorizada.

## 14. TESTES DE AUDITORIA

A equipe deverá confirmar que as operações relevantes estão sendo registradas corretamente.

Exemplo:

```text
Advogado A
↓
Alterou status do processo
↓
Auditoria registra:
```

| Campo | Valor |
|---|---|
| Usuário | Advogado A |
| Ação | ALTERAÇÃO |
| Processo | 001 |
| Campo | status |
| Valor anterior | EM ANDAMENTO |
| Novo valor | ENCERRADO |
| Data e hora | registro automático |

## 15. TESTES DE DESEMPENHO LOCAL

Mesmo sem um servidor de produção disponível, a equipe deverá realizar testes de carga no ambiente local.

Deverão ser simulados:

- Vários usuários simultâneos.
- Várias consultas.
- Vários processos.
- Grande quantidade de movimentações.
- Upload de documentos.
- Geração de petições.
- Envio de notificações.
- Sincronização de muitos processos.

O objetivo não será reproduzir exatamente o desempenho do servidor de produção, mas identificar gargalos de software antes da implantação.

## 16. TESTES DE REGRESSÃO

Sempre que uma funcionalidade for alterada, as funcionalidades relacionadas deverão ser testadas novamente.

Exemplo:

Alteração no módulo de processos.

Testar novamente:

- Processos
- Permissões
- Andamentos
- Notificações
- Auditoria
- Petições

## 17. TESTE DE INSTALAÇÃO

Como a equipe não terá acesso ao servidor do SINDCOMB, o processo de implantação deverá ser testado localmente.

A equipe deverá simular uma instalação limpa.

**Procedimento:**

```text
Ambiente limpo
↓
Receber versão final
↓
Executar instalação
↓
Iniciar containers
↓
Inicializar banco
↓
Executar migrations
↓
Configurar sistema
↓
Health checks
↓
Criar administrador
↓
Executar testes funcionais
```

O objetivo é garantir que a versão entregue seja realmente implantável.

## 18. TESTE POR MEMBRO DIFERENTE DA EQUIPE

Sempre que possível, o processo de instalação deverá ser executado por um integrante que não participou diretamente da preparação da implantação.

Isso permite identificar instruções incompletas, dependências ocultas ou configurações que somente o desenvolvedor original conhece.

## 19. CHECKLIST DE LIBERAÇÃO

Antes da entrega, a equipe deverá utilizar um checklist.

**Sistema:**

- [ ] Login funcionando
- [ ] Primeiro acesso funcionando
- [ ] Alteração obrigatória de senha funcionando
- [ ] Recuperação de senha funcionando
- [ ] Permissões funcionando
- [ ] Processos funcionando
- [ ] Andamentos funcionando
- [ ] Documentos funcionando
- [ ] Petições funcionando
- [ ] Prazos funcionando
- [ ] Notificações funcionando
- [ ] E-mails funcionando
- [ ] Auditoria funcionando
- [ ] Sincronização funcionando
- [ ] Arquivamento funcionando
- [ ] Backup testado
- [ ] Health checks funcionando

## 20. CRITÉRIO DE ENTREGA

A versão somente poderá ser encaminhada ao SINDCOMB quando a equipe considerar todos os fluxos críticos validados.

Não deverão existir falhas críticas conhecidas na versão final.

A versão enviada ao responsável pelo servidor deverá ser a mesma versão utilizada nos testes finais da equipe.

## 21. VERSÃO FINAL

Após a conclusão dos testes, deverá ser criada uma versão final identificada.

Exemplo:

```text
SINDCOMB v1.0.0
```

Essa versão será congelada para implantação.

Não deverão ser feitas alterações no código depois da validação final sem que uma nova rodada de testes seja realizada.

## 22. RESPONSABILIDADE DA EQUIPE

A equipe de desenvolvimento será responsável por garantir que a versão entregue:

- esteja funcional;
- esteja testada;
- esteja documentada;
- esteja preparada para implantação;
- contenha todos os componentes necessários;
- possua configuração padronizada;
- tenha passado pelos testes definidos neste documento.

## 23. RESPONSABILIDADE DO RESPONSÁVEL PELO SERVIDOR

O responsável pelo servidor deverá ter participação mínima.

Sua responsabilidade será essencialmente:

- disponibilizar o ambiente;
- receber a versão final;
- executar o procedimento de implantação.

Não será responsabilidade dele realizar testes funcionais do sistema ou corrigir problemas da aplicação.

## 24. PRINCÍPIO FINAL

O servidor do SINDCOMB será considerado o ambiente de produção definitivo.

Como a equipe não possui acesso prévio a esse servidor, toda a qualidade do software deverá ser assegurada através de desenvolvimento padronizado, testes locais, simulações, automação e validação completa antes da entrega.

A versão entregue deverá estar pronta para implantação e não depender de ajustes improvisados no servidor.
