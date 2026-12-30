# Modelo de avaliação para a equipe

Copie esta ficha para um arquivo privado. Use nomes de papéis e referências internas em vez de dados pessoais.

**Aplicativo e versão** —  
**Data, ambiente e responsável pela revisão** —  
**Objetivo e dados protegidos** —  
**Material autorizado que foi examinado** —  
**Limites do ensaio e componentes simulados** —  

## Situações

- **Verificado** — o critério foi observado e há evidência reproduzível no escopo declarado.
- **Falhou** — o resultado observado contradiz o esperado.
- **Pendente** — falta evidência, acesso, confirmação da regra ou ensaio no ambiente indicado.
- **Não aplicável** — a função está ausente ou fora do escopo, com motivo documentado.

Registre separadamente o que foi observado no código e o que foi executado. Não conte duas vezes o mesmo controle. Um controle pendente não comprova uma falha.

## Prioridade e decisão

- **P0 · Bloqueia a publicação** — exposição de dados sensíveis, escrita indevida, perda de registros sem recuperação ou ausência de evidência de um controle crítico para aquela entrega.
- **P1 · Corrigir antes de ampliar o uso** — risco relevante com contenção temporária demonstrada, responsável e prazo acordados.
- **P2 · Melhoria planejada** — ajuste de manutenção ou clareza sem risco imediato identificado.

Essas prioridades são uma proposta de triagem. Justifique-as pelo impacto e pelo alcance. Quando uma função puder ser isolada, avalie liberar apenas o restante após demonstrar que a função está indisponível em todos os canais.

| ID e controle | Ambiente e fonte | Esperado | Observado e evidência sanitizada | Situação | Impacto e prioridade | Ação, responsável e prazo | Como retestar |
|---|---|---|---|---|---|---|---|
| T__ | | | | | | | |

**Recomendação** — adiar, liberar apenas escopo delimitado ou seguir para decisão humana.  
**Motivo principal** —  
**Risco residual e pessoa responsável pela decisão** —  
**Como reverter se houver falha** —  
**Três próximas ações, no máximo** —  

Se houver P0 aberto, recomende adiar o escopo afetado. Não transforme a contagem de testes em uma porcentagem de segurança. Só mude a situação depois de reunir evidências novas.
