# Dívidas técnicas

Registro inicial em 14/12/2026, com base na revisão do código e das automações existentes. A lista não é um levantamento exaustivo. O cartão [#42](https://github.com/Lucasltx1/Projeto_SINDCOMB/issues/42) acompanha a gestão dessas dívidas no quadro.

| Dívida | Evidência e impacto | Prioridade sugerida | Tratamento e situação |
| --- | --- | --- | --- |
| Cobertura incompleta de testes automatizados de interface | Antes, a CI de frontend apenas construía a imagem, sem executar testes de navegador. A cobertura atual não contempla todas as histórias nem outros navegadores. | Alta | [PR #46](https://github.com/Lucasltx1/Projeto_SINDCOMB/pull/46) integrado: cinco cenários com API simulada no Chromium. **Tratada** pelo objetivo da [#41](https://github.com/Lucasltx1/Projeto_SINDCOMB/issues/41), encerrada após a implementação e a passagem no CI. Ampliar cobertura conforme os riscos das histórias restantes. |
| Cobertura integrada incompleta dos fluxos críticos | Os cinco cenários básicos simulam a API; dois cenários adicionais usam autenticação, banco e e-mail reais em serviços de teste. Ainda faltam outros fluxos críticos e navegadores. | Alta | Ambiente e cenários integrados implantados, com correções nos PRs [#47](https://github.com/Lucasltx1/Projeto_SINDCOMB/pull/47) e [#48](https://github.com/Lucasltx1/Projeto_SINDCOMB/pull/48). **Tratada** pelo objetivo da [#44](https://github.com/Lucasltx1/Projeto_SINDCOMB/issues/44), encerrada após a validação dos critérios no CI. Ampliar em novas issues conforme os riscos restantes. |
| Tratamento de JSON inválido no cliente HTTP | Em `frontend/src/lib/api.ts`, uma tentativa malsucedida de `response.json()` pode ser seguida de `response.text()` no corpo já consumido. O diagnóstico de respostas inválidas fica prejudicado. | Média | [#45](https://github.com/Lucasltx1/Projeto_SINDCOMB/issues/45): ler o corpo uma vez, tratar erro explicitamente e testar os casos relevantes. **Pendente**. |

## Acompanhamento

Em 14/12/2026, os sete cenários passaram no [CI da main](https://github.com/Lucasltx1/Projeto_SINDCOMB/actions/runs/49309183816). Consulte [[TESTES E VALIDAÇÃO DO SISTEMA SINDCOMB]] para o escopo e as limitações. Revisar prioridades e responsáveis com a equipe; as issues permanecem abertas até sua avaliação.
