# Controles por etapa

Para cada etapa, indique quem é responsável e qual resultado observável demonstra que o controle funciona. Se um recurso não existe, registre a razão para dispensá-lo.

## 1 · Antes de escrever código

Liste os dados coletados e para que servem. Elimine campos desnecessários. Para cada dado, defina quem pode consultar, alterar, exportar e apagar, por quanto tempo guardar e quem decide sobre exceções. Inclua anexos, arquivos temporários, relatórios, notificações e cópias.

Separe desenvolvimento, homologação (ensaio antes da publicação) e produção. Use credenciais e dados distintos. Documente a fronteira entre navegador, servidor e serviços externos. Em aplicativos móveis, trate também o pacote instalado como acessível ao usuário.

**Aceite** — uma pessoa consegue seguir o caminho de um registro e identificar onde cada permissão é aplicada.

## 2 · Antes de compartilhar código

- Guarde segredos em um cofre ou mecanismo protegido do servidor. Em desenvolvimento, use configuração local fora do versionamento. Um arquivo .env contém texto e não oferece criptografia por si só.
- Mantenha um .env.example só com nomes e valores ilustrativos. Revise arquivos preparados para envio, histórico, artefatos de compilação, mapas de código, logs e pacotes públicos. Uma regra no .gitignore não retira o que já foi versionado.
- Diferencie chaves explicitamente publicáveis de credenciais privilegiadas. Uma variável usada na compilação da interface pode aparecer no navegador. Não envie ao cliente chaves administrativas, senhas de banco ou segredos de validação.
- Use dependências mantidas, versões reproduzíveis e revisão de alertas. Faça a distribuição a partir de uma lista explícita de arquivos. Proteja acesso ao repositório e ao processo de publicação com segundo fator.

**Aceite** — a aplicação inicializa com credenciais de teste fornecidas externamente e recusa o modo de produção se faltar configuração obrigatória. O pacote revisado não contém segredos ou dados privados.

## 3 · Cadastro, login e recuperação

Autenticação confirma a identidade. Autorização decide o que essa identidade pode fazer. Trate as duas separadamente.

- Use serviços ou bibliotecas consolidados. Se a aplicação guardar senhas, use função própria para senhas, como Argon2id, por biblioteca mantida. Permita frases longas e gerenciadores. Confira senhas comprometidas quando viável. Siga a política atual do provedor e evite regras arbitrárias de composição.
- Faça o servidor controlar perfil, vínculo com organização e aprovação de acesso. Cadastro novo começa com o mínimo de privilégio. Proteja alterações administrativas e recuperação de conta com verificação adicional e auditoria.
- Exija autenticação multifator nas contas privilegiadas. Prefira passkeys quando disponíveis. Para códigos temporários, o QR contém um segredo. Não o envie a um gerador externo, não o grave em logs e confirme a ativação com um novo login.
- Para sessões por cookie, configure Secure, HttpOnly e SameSite adequado. Proteja operações que mudam dados contra requisições indevidas de outros sites. Renove a sessão ao mudar privilégios e invalide-a na saída, suspensão ou revogação.
- Limite tentativas por conta e origem, com espera progressiva. Inclua cadastro, recuperação e segundo fator. Use respostas que não revelem se uma conta existe. Em escolas ou escritórios, considere usuários que compartilham um IP. Se houver CAPTCHA, valide o token no servidor e confira domínio e ação.

**Aceite** — a conta pendente não recebe dados, a sessão revogada perde acesso e uma recuperação não permite ignorar o segundo fator sem procedimento autorizado.

## 4 · Permissões, banco e regras de negócio

Negue por padrão. Use a identidade verificada pelo servidor para determinar organização, titularidade e função. Autorize a ação, o registro e os campos devolvidos. Aplique a mesma política a buscas, totais, exportações, chat, anexos e tarefas em segundo plano. Esconder um botão não decide a permissão.

Se usar Supabase, revise privilégios de tabelas, funções e visualizações, além das políticas de segurança por linha (RLS) para cada operação. Em caminhos privilegiados que ignoram RLS, o servidor precisa aplicar os limites de acesso. Não deduza proteção observando apenas o indicador de RLS. Verifique separadamente o armazenamento.

Valide valores, datas, referências e transições de estado no servidor. Use consultas parametrizadas. Operações relacionadas devem concluir juntas ou ser revertidas. Trate reenvios de forma que uma mesma ação não seja contabilizada duas vezes. Em edições simultâneas, rejeite versões desatualizadas ou concilie explicitamente.

**Aceite** — outro usuário só vê o que foi compartilhado com ele. Se a regra exigir duas pessoas, a autoria original continua valendo após correção e mudança de perfil.

## 5 · Formulários e documentos

- Valide tipo, limites e formato na entrada. Na saída, mostre texto como texto e use codificação apropriada ao contexto. Para conteúdo rico, use sanitizador mantido. Verifique também impressão, PDF, planilhas e mensagens. Uma política de segurança de conteúdo (CSP) complementa essas medidas.
- Em uploads, permita formatos necessários, confira conteúdo, extensão e tamanho no servidor. Limite quantidade e processamento. Para arquivos de risco, use quarentena e análise em ambiente apropriado antes da liberação. Não envie documentos privados para serviços públicos de análise.
- Guarde anexos privados com identificadores gerados no servidor, separados do nome original. Autorize cada listagem, leitura, substituição e retirada. Se usar links assinados, limite a validade e evite registrá-los. Um link já emitido pode continuar válido até expirar.
- Se o envio funcionar e o vínculo falhar, identifique o arquivo órfão. Defina retenção, recuperação e descarte autorizados. Compare tamanho e resumo de integridade com metadados confiáveis. Uma comparação de integridade não verifica se o conteúdo é seguro.

**Aceite** — a pessoa correta recupera o original. Outras pessoas não recebem nem metadados restritos. A retirada respeita a política de retenção.

## 6 · Publicação e continuidade

- Valide HTTPS e renovação do certificado, portas públicas necessárias e isolamento de painéis administrativos. O proxy deve substituir cabeçalhos de origem. Confie somente em proxies definidos. Restrinja origens permitidas. Limite tamanho, duração, concorrência e frequência de solicitações.
- Registre identificador interno do responsável, horário, ação, recurso e resultado. Restrinja leitura e alteração dos logs. Remova tokens, senhas, códigos, conteúdo de documentos e identificadores pessoais desnecessários. Gere alertas de falhas, custo e capacidade.
- Defina quanto trabalho pode ser perdido e quanto tempo o serviço pode ficar indisponível. Inclua banco, objetos, permissões, configurações e dependências de identidade no plano de recuperação. Separe chaves das cópias protegidas e mantenha uma cópia independente. Combine frequência e retenção com o responsável.
- Antes de atualizar, defina a versão recuperável, os sinais para interromper a entrega e como voltar sem perder lançamentos posteriores. Em incidente, contenha a exposição, preserve evidências protegidas, avise o responsável e registre a recuperação.

**Aceite** — restauração demonstrada em destino isolado, medição dos tempos reais, responsáveis definidos e alertas testados.

## Referências para aprofundar

Consulte a documentação vigente antes de prescrever configurações específicas. Estas referências orientam a revisão e não representam certificação.

- [OWASP ASVS — requisitos de verificação](https://owasp.org/www-project-application-security-verification-standard/)
- [NIST SP 800-63B — autenticação e recuperação](https://pages.nist.gov/800-63-4/sp800-63b.html)
- [OWASP — segredos](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html), [autorização](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) e [sessões](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
- [OWASP — arquivos](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html), [saída segura de texto](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) e [logs](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
- [Supabase — segurança da API](https://supabase.com/docs/guides/api/securing-your-api) e [alcance das cópias do banco](https://supabase.com/docs/guides/platform/backups)
- [Cloudflare — validação do Turnstile no servidor](https://developers.cloudflare.com/turnstile/get-started/server-side-validation/)
