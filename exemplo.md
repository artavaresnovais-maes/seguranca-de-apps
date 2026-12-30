# Exemplo fictício · Pedidos de material

**Autoria de [Tavares](https://github.com/artavaresnovais-maes)** · Versão 1.0

Uma associação fictícia quer publicar um portal de compras com recibos privados. A equipe aprovou a regra de que ninguém pode autorizar o próprio pedido, mesmo que acumule funções. Os resultados abaixo são ilustrativos.

| Controle | Resultado do exemplo | Situação | Decisão |
|---|---|---|---|
| T06 · Aprovação | O teste local recusou a própria aprovação e aceitou a de outra pessoa. O saldo foi atualizado uma vez. | Verificado localmente | Repetir em homologação com contas distintas |
| T08 · PDF privado | O administrador recuperou o PDF pelo painel do provedor. O fluxo pela aplicação e a recusa ao colega ainda não foram testados. | Pendente | P0 para documentos privados |
| T13 · Restauração | A cópia restaurou três pedidos. Dos três anexos, nenhum abriu sem acesso ao armazenamento original. | Falhou | P0 para uso com documentos reais |
| Cobrança por cartão | O portal só registra despesas. Nenhum pagamento é processado. | Não aplicável | Registrar a justificativa |

**Recomendação** — adiar a publicação com documentos reais. A equipe pode treinar em ambiente isolado com dados sintéticos.

1. A pessoa responsável pelo armazenamento deve incluir os arquivos na cópia e demonstrar uma restauração independente dos três anexos antes da liberação.
2. A pessoa responsável pelo aplicativo deve conferir o download pela interface com um titular e um colega sem acesso.
3. O responsável pela entrega deve registrar os resultados, reavaliar as pendências e decidir sobre a publicação.

**Pedido para a IA continuar**

> Considere apenas as evidências acima. Qual é a menor próxima verificação que ajudaria a decidir se podemos liberar o portal? Explique o que observar, quando interromper e qual evidência guardar. Não altere o ambiente.
