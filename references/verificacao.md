# Roteiros de verificação

Use somente ambiente isolado e autorizado. Trabalhe com contas e documentos sintéticos. Desative integrações que enviariam e-mails, fariam cobranças ou gravariam em produção. Se não houver isolamento, descreva a verificação e marque como pendente. Não tente descobrir falhas em sistemas reais.

## Monte a matriz antes de testar

Adapte o exemplo à regra aprovada do produto. A tabela abaixo trata apenas de solicitações da mesma organização. Aqui a aprovação exige outra pessoa.

| Ator | Criar | Aprovar | Consultar anexo | Gerir acessos |
|---|---|---|---|---|
| Visitante ou cadastro pendente | Não | Não | Não | Não |
| Solicitante | Sim | Não | Só do próprio pedido | Não |
| Gestor da área | Não | De outra pessoa da área | Só da área | Não |
| Administrador de acessos | Não | Não | Não | Sim |
| Solicitante que também é gestor | Sim | Nunca o próprio pedido | Conforme o vínculo | Não |

Use duas pessoas com o mesmo perfil e, se houver separação por organização, uma terceira de outro grupo. Para cada linha, registre separadamente leitura, gravação e arquivo. Em caso de recusa, confira que a operação não alterou o saldo, o estado ou os anexos.

## Ensaios reproduzíveis

| ID | Ação em ambiente isolado | Evidência esperada |
|---|---|---|
| T01 | Iniciar uma cópia local sem a credencial obrigatória de produção | Inicialização recusada, sem exibir o segredo ou cair em demonstração |
| T02 | Exercitar a aprovação de cadastro pelo fluxo normal | Pendente sem acesso e aprovado com apenas os perfis concedidos |
| T03 | Confirmar o segundo fator e fazer novo login com a conta de teste | Desafio exigido e sucesso apenas após validação. Guardar somente o resultado |
| T04 | Suspender o acesso de uma conta de ensaio com sessão aberta | Próxima ação protegida recusada. Reativar somente conforme a política |
| T05 | Usar testes unitários da política com titular, colega e outra organização | Só as combinações autorizadas retornam dados, incluindo relatórios e totais |
| T06 | Em teste automatizado, atribuir dois papéis à mesma pessoa que criou o pedido | A própria aprovação é recusada. Outro gestor autorizado consegue concluir |
| T07 | Salvar duas edições do mesmo saldo a partir da mesma versão | Sem perda silenciosa ou saldo incorreto. Reenvio do mesmo evento não duplica o valor |
| T08 | Enviar um PDF sintético permitido, recuperar pela aplicação e comparar o resumo de integridade | Conteúdo idêntico, vínculo correto, download indevido recusado e sem URL nos logs |
| T09 | Simular falha de vínculo após o envio e testar um arquivo fora dos limites | Sem acesso público, recuperação ou limpeza prevista e limite respeitado |
| T10 | Renderizar o texto literal “A & B <oficina>” em tela e impressão | Texto preservado ou rejeitado pela regra documentada, sem criar marcação |
| T11 | Simular o limite de tentativas em teste unitário com relógio controlado | Bloqueio temporário e retomada no prazo previsto, sem tráfego de carga externo |
| T12 | Conferir HTTPS, sessão, logs e alertas em homologação | Certificado válido para o endereço avaliado, cookie protegido e alerta recebido sem segredo |
| T13 | Restaurar a cópia em destino novo e privado | Registros, anexos, permissões e tempos conferidos conforme o roteiro abaixo |

## Como verificar uma restauração

1. Crie um pedido sintético, um anexo sem dados pessoais e um segundo usuário sem acesso. Registre contagem, valor, titular e resumo do arquivo antes da cópia.
2. Gere a cópia com o mecanismo previsto para operação. Verifique se inclui o conteúdo do arquivo ou só o caminho até ele. Guarde a chave de recuperação separadamente.
3. Restaure em destino vazio e isolado. Desative notificações e integrações externas. Use cópias independentes do banco e dos objetos quando o provedor separar esses serviços.
4. Impeça o ambiente restaurado de ler o armazenamento original. Abra o pedido, baixe o anexo pela aplicação restaurada, confira conteúdo e repita a recusa ao segundo usuário. Sessões antigas não devem voltar a funcionar.
5. Compare os resultados com o inventário. Registre o horário do último dado recuperado, a perda estimada e a duração. Em uma cópia descartável, confirme que a restauração recusa material corrompido sem sobrescrever dados.
6. Preserve o relatório sanitizado. Siga a política autorizada para remover resíduos do ensaio. Se o banco estava vazio, o teste confirma apenas o procedimento para uma base vazia.
