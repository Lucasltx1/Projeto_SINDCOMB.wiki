<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Releases do MVP — Projeto SINDCOMB</h1>
<p>Sistema de acompanhamento processual para o setor jurídico do SINDCOMB (uso restrito à administração e aos advogados).
O detalhamento de cada história (fluxos, regras, endpoints e status) está em <code>Especificação-Histórias-de-Usuário.md</code>.</p>
<hr>
<h2>1. Organização das releases e sprints</h2>

Release | Sprint | Duração
-- | -- | --
Release 1 | Sprint R1 | 2 semanas
Release 2 | Sprint 1R2 | 1 semana
Release 2 | Sprint 2R2 | 1 semana
Release 3 | Sprint 1R3 | 1 semana
Total | 3 Releases · 4 Sprints | 5 semanas


<h3>2.6 Riscos</h3>
<ol>
<li><strong>1R2 com 41 pontos em 1 semana.</strong> DataJud, DJEN, IA e o núcleo de processos. Se necessário, adiar US-13 e US-14 (<em>Should</em>).</li>
<li><strong>Frontend pendente concentrado no fim.</strong> Várias telas só serão integradas em 2R2 e 1R3.</li>
<li><strong>Auditoria e testes na última sprint.</strong> Criar o mecanismo base de auditoria e escrever testes junto com cada história desde a R1.</li>
<li><strong>Serviço de e-mail desde a R1.</strong> Confirmação de e-mail e recuperação de senha dependem da fila de e-mails; a US-19 só a reutiliza.</li>
<li><strong>Dependência interna da 2R2.</strong> Implementar prazos (US-23) antes das notificações (US-18).</li>
<li><strong>Integrações externas.</strong> DataJud e DJEN têm limites e podem falhar; os testes devem usar simulações.</li>
</ol>
<hr>
<h2>3. Histórias de usuário por sprint</h2>
<p>Detalhamento completo em <code>especificacao-historias-usuario.md</code>.</p>
<h3>Release 1 — Sprint R1 (2 semanas)</h3>
<p><strong>US-01 — Estruturação do banco de dados</strong> <em>(técnica)</em>
Como equipe de desenvolvimento, quero um esquema PostgreSQL versionado com as entidades do sistema, para sustentar as demais funcionalidades.</p>
<ul>
<li>Criação do banco do zero por <code>docker compose up</code>, com todas as tabelas.</li>
<li>Administrador fixo <code>adm_sindcomb</code> criado no bootstrap, uma única vez.</li>
<li>Em produção, a API não inicia com a senha de desenvolvimento do administrador.</li>
</ul>
<p><strong>US-02 — Atribuição e controle de permissões</strong>
Como administrador, quero que o acesso seja controlado por perfil e por permissão em cada processo, para que cada pessoa veja apenas o que sua função permite.</p>
<ul>
<li>O administrador recebe 403 em qualquer endpoint de processo.</li>
<li>Advogado com <code>leitura</code> consulta e baixa; só <code>edicao</code>/<code>total</code> alteram dados.</li>
<li>A triagem de um CNJ já cadastrado concede <code>edicao</code> sem duplicar o processo e nunca eleva uma permissão existente.</li>
</ul>
<p><strong>US-03 — Autenticação e login</strong>
Como usuário (administrador ou advogado), quero entrar com meu login e senha, para acessar o sistema conforme meu perfil.</p>
<ul>
<li>Login com cookie <code>HttpOnly</code> e token CSRF; sessão de no máximo 60 minutos.</li>
<li>Credenciais inválidas retornam erro genérico; máximo de 10 tentativas por minuto por IP.</li>
<li>Advogado só entra com o e-mail verificado.</li>
</ul>
<p><strong>US-04 — Confirmação de e-mail</strong>
Como advogado cadastrado pelo administrador, quero confirmar meu e-mail por um link, para ativar meu acesso.</p>
<ul>
<li>O cadastro enfileira o e-mail de confirmação; o administrador pode reenviar.</li>
<li>Link inválido ou expirado exibe mensagem clara.</li>
<li>Falha de SMTP mantém a mensagem na fila com novas tentativas.</li>
</ul>
<p><strong>US-05 — Recuperação de senha</strong>
Como advogado, quero definir ou redefinir minha senha por e-mail, para recuperar o acesso e criar minha senha pessoal.</p>
<ul>
<li>A resposta ao pedido é sempre a mesma, exista ou não o e-mail.</li>
<li>Token de uso único, com validade padrão de 1 hora; senha de 12 a 128 caracteres.</li>
<li>A troca invalida as sessões anteriores. Não existe senha temporária.</li>
</ul>
<h3>Release 2 — Sprint 1R2 (1 semana)</h3>
<p><strong>US-06 — Estrutura inicial do frontend</strong> <em>(técnica)</em>
Como usuário, quero navegação com rotas protegidas por perfil, para usar o sistema de forma consistente.</p>
<ul>
<li>Usuário sem sessão vai para o login.</li>
<li>O administrador não vê o menu de processos; o advogado não vê o menu administrativo.</li>
</ul>
<p><strong>US-07 — Cadastro de processos (triagem por CNJ)</strong>
Como advogado, quero cadastrar um processo informando apenas o número CNJ, para trazer seus dados automaticamente do DataJud e do DJEN.</p>
<ul>
<li>Aceita 20 dígitos ou o formato CNJ; tribunal inferido pelos campos J/TR.</li>
<li>Falha do DJEN preserva os dados do DataJud; falha do DataJud nunca é tratada como "processo inexistente".</li>
<li>A resposta é genérica, sem revelar se o processo já é acompanhado por outro advogado.</li>
</ul>
<p><strong>US-08 — Consulta de processos</strong>
Como advogado, quero listar e abrir meus processos, para acompanhar cada caso.</p>
<ul>
<li>Lista de ativos por padrão e acesso ao arquivo.</li>
<li>Mostra só processos com permissão do usuário.</li>
<li>O detalhe exibe partes, responsáveis e linha do tempo.</li>
</ul>
<p><strong>US-09 — Registro de movimentações</strong>
Como advogado, quero registrar movimentações, para manter o histórico atualizado.</p>
<ul>
<li>Origem da movimentação registrada (manual, DataJud ou DJEN).</li>
<li>Movimentação e e-mails correspondentes entram na mesma transação; SMTP fora do ar não perde o registro.</li>
<li>Exige permissão de edição e processo não arquivado.</li>
</ul>
<p><strong>US-10 — Alteração de status do processo</strong>
Como advogado, quero alterar o status de um processo, para refletir sua situação atual.</p>
<ul>
<li>Cada alteração gera histórico com autor e data e um aviso por e-mail.</li>
<li>Encerrar e arquivar são operações distintas.</li>
</ul>
<p><strong>US-11 — Monitoramento processual</strong>
Como advogado, quero acompanhar a atualização automática dos meus processos, para não depender de lançamento manual.</p>
<ul>
<li>Sincronização automática periódica e manual (máx. 2 a cada 5 minutos).</li>
<li>Histórico de sincronização por processo com cobertura, limites e falhas de fonte.</li>
</ul>
<p><strong>US-12 — Sincronização com o DataJud</strong>
Como advogado, quero que as movimentações sejam importadas do DataJud, para não digitá-las.</p>
<ul>
<li>Importa até 10 movimentações novas por ciclo, sem duplicar as já existentes.</li>
<li>Falhas temporárias (rede, 408, 429, 5xx) têm novas tentativas com espera progressiva.</li>
<li>Processos arquivados ficam fora do ciclo.</li>
</ul>
<p><strong>US-13 — Sincronização com o DJEN</strong>
Como advogado, quero receber as publicações oficiais do processo, para não perder intimações.</p>
<ul>
<li>Publicações importadas com fonte, data de disponibilização e link oficial.</li>
<li>Falha do DJEN marca a consulta como parcial, sem descartar dados do DataJud.</li>
</ul>
<p><strong>US-14 — Integração com IA (Qwen)</strong>
Como advogado, quero resumo e classificação das movimentações, para entender rápido o andamento.</p>
<ul>
<li>O resumo apoia a leitura e não substitui o conteúdo original.</li>
<li>Indisponibilidade da IA não impede o registro nem a sincronização.</li>
<li>O modelo só é acessível pelo backend (porta nunca publicada).</li>
</ul>
<h3>Release 2 — Sprint 2R2 (1 semana)</h3>
<p><strong>US-15 — Containerização do frontend</strong> <em>(técnica)</em>
Como equipe, quero o frontend no Docker Compose, para padronizar a execução.</p>
<ul>
<li>Redes separadas: o frontend não acessa PostgreSQL, Redis nem a IA.</li>
<li>Healthchecks <code>/health</code> e <code>/ready</code> funcionando.</li>
</ul>
<p><strong>US-16 — Painel administrativo</strong>
Como administrador, quero gerenciar advogados e associados, para controlar quem usa o sistema.</p>
<ul>
<li>CRUD de advogados (incluindo ativar/desativar e reenviar confirmação) e de associados.</li>
<li>Exclusão permanente com confirmação e anonimização das referências.</li>
<li>Consulta de auditoria de contas; nenhum acesso a processos.</li>
</ul>
<p><strong>US-17 — Padronização da interface com shadcn/ui</strong> <em>(técnica)</em>
Como usuário, quero uma interface consistente, para aprender e usar o sistema com menos esforço.</p>
<ul>
<li>Todas as telas usam os mesmos componentes e o mesmo padrão de erro, carregamento e estado vazio.</li>
</ul>
<p><strong>US-18 — Notificações internas</strong>
Como advogado, quero uma caixa de notificações, para reagir a movimentações e prazos.</p>
<ul>
<li>Contador de não lidas; marcar uma ou todas como lidas.</li>
<li>O usuário vê só as próprias notificações; o administrador não recebe notificações de processos.</li>
</ul>
<p><strong>US-19 — Envio de notificações por e-mail</strong>
Como advogado ou associado vinculado ao processo, quero receber avisos por e-mail, para ser informado fora do sistema.</p>
<ul>
<li>Um envio por destinatário; falha de um não repete os demais.</li>
<li>Corpo cifrado enquanto pendente e apagado após o envio.</li>
<li>Lembretes de prazo vão apenas ao responsável.</li>
</ul>
<p><strong>US-20 — Comentários internos</strong>
Como advogado, quero comentar um processo, para compartilhar observações com a equipe.</p>
<ul>
<li>Visíveis aos advogados com acesso; nunca enviados por e-mail.</li>
<li>O autor edita ou remove o próprio comentário; tudo é auditado.</li>
</ul>
<p><strong>US-21 — Gerenciamento de documentos</strong>
Como advogado, quero anexar e baixar documentos do processo, para ter tudo em um só lugar.</p>
<ul>
<li>Aceita PDF, DOC, DOCX, TXT, PNG e JPEG até 20 MB (configurável até 100 MB).</li>
<li>Download e remoção verificam a permissão; remoção é auditada.</li>
</ul>
<p><strong>US-22 — Gerenciamento de petições</strong>
Como advogado, quero produzir e acompanhar petições, para reduzir trabalho repetitivo.</p>
<ul>
<li>Modelos com variáveis preenchidas pelo processo e pelo associado.</li>
<li>Cada edição gera uma versão imutável; revisão, aprovação ou rejeição por um revisor.</li>
<li>Status "protocolada" só pelo registro manual de protocolo; exportação em DOCX e PDF.</li>
</ul>
<p><strong>US-23 — Gerenciamento de prazos processuais</strong>
Como advogado, quero registrar e acompanhar prazos, para não perder datas críticas.</p>
<ul>
<li>O responsável é um advogado ativo com permissão de edição no processo.</li>
<li>Sugestões de prazo exigem confirmação (data e responsável) ou descarte.</li>
<li>Lembretes 7, 3 e 1 dia antes, no vencimento e diariamente se atrasado.</li>
</ul>
<h3>Release 3 — Sprint 1R3 (1 semana)</h3>
<p><strong>US-24 — Arquivamento e desarquivamento de processos</strong>
Como advogado, quero arquivar processos encerrados, para manter a lista de trabalho focada nos ativos.</p>
<ul>
<li>Arquivados saem da lista ativa e da sincronização, mas continuam consultáveis.</li>
<li>Histórico, documentos e prazos preservados; ações auditadas.</li>
</ul>
<p><strong>US-25 — Auditoria e registro de operações</strong>
Como administrador e advogado, quero consultar quem fez o quê e quando, para rastrear alterações.</p>
<ul>
<li>O administrador vê só eventos de conta; eventos de processo nunca aparecem para ele.</li>
<li>Advogados autorizados consultam a auditoria de cada processo.</li>
<li>Senhas e tokens nunca aparecem nos registros.</li>
</ul>
<p><strong>US-26 — Mecanismos de segurança</strong> <em>(técnica)</em>
Como administrador, quero controles de segurança aplicados, para proteger os dados processuais.</p>
<ul>
<li>Cookie seguro, CSRF, limites de requisição, CORS restrito e documentação da API desligada em produção.</li>
<li>O backend recusa iniciar com segredos de exemplo.</li>
</ul>
<p><strong>US-27 — Finalização das integrações e ajustes do frontend</strong>
Como usuário, quero as telas e integrações completas e estáveis, para usar o MVP sem falhas evidentes.</p>
<ul>
<li>Nenhuma tela exibe dado fictício.</li>
<li>Cada operação do backend prevista no MVP é acessível pela interface, respeitando as permissões.</li>
</ul>
<p><strong>US-28 — Testes automatizados e de integração</strong> <em>(técnica)</em>
Como equipe, quero testes nos fluxos principais, para detectar regressões antes da entrega.</p>
<ul>
<li>Suíte executável com <code>docker compose --env-file .env --profile tests run --rm backend-tests</code>.</li>
<li>Cobre permissões, segurança, sincronização, notificações, petições, documentos e auditoria, com serviços externos simulados.</li>
</ul>
<p><strong>US-29 — Correção de defeitos e dívidas técnicas</strong> <em>(técnica)</em>
Como equipe, quero tratar os defeitos e as dívidas acumulados, para entregar o MVP estável.</p>
<ul>
<li>Defeitos críticos e altos corrigidos ou justificados; dívidas restantes documentadas com prioridade.</li>
</ul>
<p><strong>US-30 — Revisão da documentação e versão final do MVP</strong> <em>(técnica)</em>
Como equipe e avaliadores, quero a documentação revisada e a versão final identificada, para validar a entrega.</p>
<ul>
<li>Wiki, README e documentação técnica coerentes com o sistema entregue.</li>
<li>Versão final marcada (tag/release) e pronta para o responsável pelo servidor implantar.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>