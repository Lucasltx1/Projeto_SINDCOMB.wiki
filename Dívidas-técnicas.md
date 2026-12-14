# Dívidas técnicas

Registro inicial em 14/12/2026, com base na revisão do código e das automações existentes. A lista não é um levantamento exaustivo. O cartão [#42](https://github.com/Lucasltx1/Projeto_SINDCOMB/issues/42) acompanha a gestão dessas dívidas no quadro.

| Dívida | Evidência e impacto | Prioridade sugerida | Tratamento e situação |
| --- | --- | --- | --- |
| Ausência de testes automatizados de interface | A CI de frontend existente construía a imagem, sem executar testes de navegador. Regressões na interface poderiam passar despercebidas. | Alta | [PR #46](https://github.com/Lucasltx1/Projeto_SINDCOMB/pull/46) propõe cinco testes Playwright para US-03 e US-05 e execução no CI. **Em revisão**; pagamento parcial, pois não cobre todas as histórias. |
| Ausência de validação integrada ponta a ponta dos fluxos críticos | Os testes propostos interceptam a API. Não verificam backend, banco, autenticação real nem envio de e-mail. | Alta | [#44](https://github.com/Lucasltx1/Projeto_SINDCOMB/issues/44): criar ambiente isolado e executar fluxos com componentes reais. **Pendente**. |
| Tratamento de JSON inválido no cliente HTTP | Em `frontend/src/lib/api.ts`, uma tentativa malsucedida de `response.json()` pode ser seguida de `response.text()` no corpo já consumido. O diagnóstico de respostas inválidas fica prejudicado. | Média | [#45](https://github.com/Lucasltx1/Projeto_SINDCOMB/issues/45): ler o corpo uma vez, tratar erro explicitamente e testar os casos relevantes. **Pendente**. |

## Acompanhamento

Revisar prioridade e responsável com a equipe. Uma dívida só deve ser marcada como paga após integração e verificação do tratamento. A execução dos testes propostos e suas limitações estão documentadas no PR; os demais fluxos e navegadores continuam precisando de cobertura.
