<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Especificação das Histórias de Usuário — Projeto SINDCOMB</h1>
<p>Complementa o arquivo <code>releases_MVP.md</code> (IDs US-01 a US-30 e distribuição por sprint).
Esta versão detalha cada história com atores, pré-condições, fluxos, regras de negócio, endpoints e status, usando como fonte a <strong>Wiki</strong> e o <strong>repositório</strong> (<code>docs/</code>) do projeto.</p>
<h2>0. Ajustes em relação à primeira versão do planejamento</h2>
<p>A leitura da Wiki mostrou premissas incorretas no primeiro arquivo. Os pontos abaixo <strong>substituem</strong> o que estava lá:</p>

História | O que estava no planejamento | O que a Wiki define
-- | -- | --
US-07 | Cadastro manual com formulário completo | Cadastro por triagem do número CNJ: o backend consulta DataJud e DJEN e preenche os metadados
US-11, US-16 | Administrador vê processos e indicadores de processos | O administrador não acessa processos (403). Ele só gerencia advogados e associados
US-02 | Perfis Administrador e Advogado | Além do perfil, existe permissão por processo (leitura, edicao, total)
US-04, US-05 | Cadastro com senha própria | Admin cadastra o advogado → advogado confirma e-mail → usa "Esqueci minha senha" para definir a senha. Não há senha temporária
US-23 | Prazos cadastrados manualmente | Além do cadastro manual, há sugestões de prazo (heurística de texto) que exigem confirmação humana. O sistema não calcula prazo legal
US-24 | Arquivar processo | Encerramento e arquivamento são operações distintas. Arquivar exige permissão de edição
US-25 | Admin consulta toda a auditoria | Admin vê apenas eventos de conta. Eventos de processo são consultados pelos advogados autorizados
US-16 | Painel com indicadores | Painel limitado a CRUD de advogados e associados e à consulta de auditoria de contas


<p><strong>Endpoints:</strong> <code>GET /admin/auditoria</code>, <code>GET /processos/{processo_id}/auditoria</code>.</p>
<h2>US-26 — Mecanismos de segurança</h2>
<p><strong>Tipo:</strong> técnica · <strong>Fonte:</strong> Wiki "Configuração segura do backend"</p>
<p><strong>Escopo</strong></p>
<ul>
<li>Cookie <code>HttpOnly</code>/<code>SameSite=Strict</code>/<code>Secure</code> e CSRF (RNF-01, RNF-02).</li>
<li>Limites de requisição no Redis (RNF-03) e limites adicionais no proxy reverso de produção.</li>
<li>CORS restrito às origens HTTPS do frontend; <code>/docs</code>, <code>/redoc</code> e <code>/openapi.json</code> desligados em produção.</li>
<li>Validação de ambiente na inicialização: o backend recusa subir com marcadores <code>CHANGE-ME</code> e, em produção, com a senha de desenvolvimento do administrador.</li>
<li>Isolamento de rede (RNF-07) e cifragem da outbox (RNF-06).</li>
<li>Upload validado por extensão e conteúdo e limitado antes do parser.</li>
</ul>
<p><strong>Pontos de atenção documentados</strong></p>
<ul>
<li>RLS habilitado sem políticas não é uma segunda barreira, pois o backend usa a conta proprietária. A autorização depende da API.</li>
<li>Backups, volumes de documentos e o arquivo <code>.env</code> precisam de acesso restrito.</li>
</ul>
<h2>US-27 — Finalização das integrações e ajustes do frontend</h2>
<p><strong>Escopo (lista de pendências da Wiki)</strong></p>
<ul>
<li>Painel administrativo (US-16).</li>
<li>Prazos: calendário ligado à API, sugestões e responsável (US-23).</li>
<li>Colaboração: comentários, caixa de notificações, histórico de sincronização, revisão de petições (US-18, US-20, US-22).</li>
<li>Fluxos do advogado: triagem, documentos, petições, status.</li>
<li>Remover todos os dados fictícios das telas.</li>
<li>Validação ponta a ponta por perfil, incluindo cookie, CSRF, estados de carregamento, erros, confirmação de e-mail e notificações.</li>
</ul>
<p><strong>Critérios de verificação:</strong> nenhuma tela exibe dado fixo; cada operação do backend previsto no MVP é acessível pela interface respeitando as permissões.</p>
<h2>US-28 — Testes automatizados e de integração</h2>
<p><strong>Tipo:</strong> técnica · <strong>Fonte:</strong> Wiki "Testes e validação do sistema SINDCOMB"</p>
<p><strong>Escopo</strong></p>
<ul>
<li>Testes do backend rodando no Docker: <code>docker compose --env-file .env --profile tests run --rm backend-tests</code> (SQLite em memória, sem tocar no PostgreSQL de desenvolvimento).</li>
<li>Áreas planejadas, conforme a página de testes da Wiki: funcional, simulação de processos, sincronização, duplicidade, permissão, segurança, notificações, petições, documentos, auditoria, desempenho local, regressão, instalação e teste por membro diferente da equipe. A cobertura atual é parcial.</li>
<li>Playwright em Chromium: sete cenários de interface com API simulada, três testes do cliente HTTP e dois integrados com API, PostgreSQL, Redis e MailDev. Detalhes e limitações em <a href="https://github.com/Lucasltx1/Projeto_SINDCOMB/blob/main/docs/testes-playwright.md">docs/testes-playwright.md</a>.</li>
<li>Serviços externos (DataJud, DJEN, SMTP, IA) simulados.</li>
</ul>
<p><strong>Critérios de verificação:</strong> suíte executa em um comando; falha em qualquer regra de permissão ou de segurança quebra a execução.</p>
<h2>US-29 — Correção de defeitos e dívidas técnicas</h2>
<p><strong>Tipo:</strong> técnica</p>
<p><strong>Escopo:</strong> tratar os defeitos abertos no Kanban e as dívidas técnicas conhecidas.</p>
<p><strong>Dívidas já identificadas na Wiki</strong></p>
<ul>
<li>Papéis de banco separados e políticas RLS testadas (hoje a autorização depende só da API).</li>
<li>Política de retenção para arquivos anexados de pessoas excluídas.</li>
<li>Interface ainda com partes parciais (ver US-27).</li>
</ul>
<p><strong>Critérios de verificação:</strong> defeitos críticos e altos corrigidos ou justificados; dívidas restantes documentadas com prioridade.</p>
<h2>US-30 — Revisão da documentação e versão final do MVP</h2>
<p><strong>Tipo:</strong> técnica</p>
<p><strong>Escopo</strong></p>
<ul>
<li>Wiki e README coerentes com o sistema entregue.</li>
<li>Aplicar o checklist de liberação e o critério de entrega da página de testes.</li>
<li>Marcar a versão final (tag/release).</li>
<li>Entrega ao responsável pelo servidor do SINDCOMB, que <strong>não</strong> dá acesso direto à equipe e deve ter a menor participação possível: basta colocar o sistema em funcionamento.</li>
<li>Matriz de rastreabilidade ligando cada história aos requisitos da A3-PIES.</li>
</ul>
<hr>
<h1>10. Pendências para fechar a especificação</h1>
<ol>
<li><strong>Rastreabilidade com a A3-PIES:</strong> não tenho o documento. Falta ligar US-01 a US-30 aos IDs de RF/RNF/RN.</li>
<li><strong>Status real do frontend:</strong> o quadro da seção 5 vem da Wiki, que pode estar desatualizada.</li>
<li><strong>Arquivamento automático por período</strong> (US-24): decidir se entra no MVP.</li>
<li><strong>Nomes exatos dos status</strong> de processo e de petição: confirmar no código antes de fixar nos critérios.</li>
<li><strong>Regras de envio de e-mail aos associados:</strong> a Wiki diz "de acordo com as regras definidas pelo SINDCOMB". Falta defini-las.</li>
</ol></body></html><!--EndFragment-->
</body>
</html>