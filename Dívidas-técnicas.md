# Dívidas técnicas

Registro revisado em 15/12/2026 a partir do código, da Wiki e das tarefas existentes. O levantamento não é exaustivo. A intenção original não está documentada nas evidências consultadas: as dívidas abaixo são classificadas como **intencionalidade não determinada**, sem presumir decisão prévia da equipe.

O acompanhamento geral está na [#42](https://github.com/Lucasltx1/Projeto_SINDCOMB/issues/42) e no [quadro GitHub do projeto](https://github.com/users/Lucasltx1/projects/1). Não foi identificada uma referência ao Trello nos artefatos consultados; os links abaixo apontam para as tarefas GitHub existentes, não para cartões Trello.

## Dívidas identificadas

| Dívida e classificação | Evidência e impacto | Situação / tratamento | Tarefa |
| --- | --- | --- | --- |
| Cobertura inicial de interface — testes | A CI não executava testes de navegador; cinco cenários simulados foram adicionados. | **Tratada** para o escopo original; a cobertura restante continua pendente. | [#41](https://github.com/Lucasltx1/Projeto_SINDCOMB/issues/41), no Kanban em Done |
| Ambiente e cenários integrados iniciais — testes | Autorização e recuperação de senha passaram a ter cenários com serviços reais de teste. | **Tratada** para o escopo original; outros fluxos ainda não estão cobertos. | [#44](https://github.com/Lucasltx1/Projeto_SINDCOMB/issues/44), no Kanban em Done |
| JSON inválido no cliente HTTP — código e testes | Respostas malformadas precisavam de diagnóstico; a correção e os testes estão no PR #50. | **Tratada**; a tarefa está encerrada. | [#45](https://github.com/Lucasltx1/Projeto_SINDCOMB/issues/45), no Kanban em Done |
| Cobertura e validação de liberação incompletas — testes | Faltam, entre outros, cenários integrados de documentos, petições, prazos, notificações e backup/restauração, conforme o checklist da tarefa. | **Tratamento em andamento**; o cartão está em In review, mas os critérios gerais ainda não foram atendidos. | [#26](https://github.com/Lucasltx1/Projeto_SINDCOMB/issues/26) |
| Rastreamento dos requisitos e revisão final — requisitos e documentação | A especificação registra ausência da matriz entre histórias e requisitos A3-PIES; a revisão de instalação e liberação também está pendente. | **Pendente**; obter os requisitos de origem e concluir a matriz e a revisão com a equipe. | [#28](https://github.com/Lucasltx1/Projeto_SINDCOMB/issues/28), no Kanban em Ready |
| Papéis de banco e políticas RLS — banco de dados e arquitetura | A conta proprietária pode ignorar RLS e não existem políticas efetivas; a autorização depende da API. Veja [configuração segura](https://github.com/Lucasltx1/Projeto_SINDCOMB/blob/main/docs/seguranca-backend.md). | **Pendente**; definir papéis de privilégio mínimo, avaliar políticas e testá-las em PostgreSQL. | [#56](https://github.com/Lucasltx1/Projeto_SINDCOMB/issues/56); também acompanhada pela [#42](https://github.com/Lucasltx1/Projeto_SINDCOMB/issues/42) |
| Retenção de arquivos após exclusão de usuário — requisitos, dados e documentação | Arquivos anexados não são automaticamente reescritos ou removidos; a política ainda depende de decisão da equipe. | **Pendente**; definir retenção, exceções e descarte antes de automatizar qualquer remoção. | [#57](https://github.com/Lucasltx1/Projeto_SINDCOMB/issues/57); também acompanhada pela [#42](https://github.com/Lucasltx1/Projeto_SINDCOMB/issues/42) |
| Contagem desatualizada dos testes Playwright — documentação | A documentação descrevia dez testes, mas o código contém mais dois cenários locais adicionados depois. | **Tratamento em andamento**; a Wiki foi atualizada; a atualização de `docs/testes-playwright.md` precisa ser integrada ao repositório. | [#28](https://github.com/Lucasltx1/Projeto_SINDCOMB/issues/28) |

As tarefas #56 e #57 detalham pendências já acompanhadas no cartão #42; sua inclusão individual no quadro ainda precisa ser realizada. As prioridades sugeridas são alta para cobertura integrada e RLS, e média para retenção e documentação; a equipe deve revisá-las.

## Critérios de acompanhamento

- **Pendente:** tratamento ainda não iniciado ou dependente de decisão.
- **Tratamento em andamento:** existe ação ou revisão em curso, sem todos os critérios satisfeitos.
- **Tratada/paga:** escopo e evidência de conclusão registrados; não implica que áreas fora desse escopo estejam cobertas.

Atualize a situação e o link da tarefa quando houver evidência de avanço. As lacunas de frontend continuam também na [#27](https://github.com/Lucasltx1/Projeto_SINDCOMB/issues/27). Resultados históricos e limitações constam em [TESTES E VALIDAÇÃO DO SISTEMA SINDCOMB](TESTES-E-VALIDAÇÃO-DO-SISTEMA-SINDCOMB).
