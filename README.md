# Segurança de Apps

**Por [Tavares](https://github.com/artavaresnovais-maes)** · Versão 1.0 · Português do Brasil

[**Baixar a skill completa (.zip)**](https://github.com/artavaresnovais-maes/seguranca-de-apps/archive/refs/heads/main.zip) · [Abrir o guia para IA](GUIA-PARA-IA.md) · [Ver uma avaliação preenchida](exemplo.md)

Uma skill é um conjunto de instruções que orienta uma IA em uma tarefa. Esta ajuda quem desenvolve aplicativos a decidir o que proteger, como verificar se as proteções funcionam e quando adiar uma publicação.

Imagine que alguém da equipe possa solicitar uma despesa e também aprovar pedidos. Essa pessoa deveria conseguir aprovar o próprio pedido? O guia ajuda a esclarecer a regra, testar os dois casos e registrar o resultado.

## Comece em dois minutos

### 1. Escolha como usar

| Se você usa… | Faça assim |
|---|---|
| Uma IA que aceita arquivos | Baixe o ZIP, extraia a pasta e anexe apenas `GUIA-PARA-IA.md` em uma conversa nova. |
| Um chat que aceita apenas texto | Abra o [guia em texto simples](https://raw.githubusercontent.com/artavaresnovais-maes/seguranca-de-apps/main/GUIA-PARA-IA.md), copie o conteúdo e cole na conversa. |
| Codex ou outro agente compatível com Agent Skills | Siga a instalação abaixo. |
| Nenhuma IA | Leia os [controles](references/controles.md), siga os [13 roteiros de verificação](references/verificacao.md) e preencha o [modelo de avaliação](references/avaliacao.md). |

### 2. Copie este pedido

Substitua os trechos entre colchetes. Descreva os tipos de informação sem incluir dados reais de pessoas.

> Use o guia Segurança de Apps para avaliar [meu aplicativo]. Ele guarda [tipos de dados] e tem [perfis de acesso]. Estou em [planejamento, desenvolvimento ou pré-publicação]. Comece pelos três riscos mais importantes. Explique cada um em linguagem simples e diga como verificar as proteções em ambiente isolado. Separe o que foi observado, o que foi testado e o que está pendente. Não altere o projeto.

### 3. Confira a resposta

Peça uma evidência para cada item marcado como verificado. Por exemplo, se a IA disser que os backups funcionam, confira se alguém restaurou os dados e conseguiu abrir os anexos sem depender do armazenamento original.

## Instalar como skill

1. Extraia o ZIP e renomeie a pasta `seguranca-de-apps-main` para `seguranca-de-apps`.
2. Confira se [SKILL.md](SKILL.md), `agents` e `references` estão diretamente dentro dela.
3. Copie a pasta para o diretório de skills do agente. No Codex, use `%USERPROFILE%\.codex\skills\` no Windows ou `~/.codex/skills/` no macOS e Linux, se estiver usando o diretório padrão.
4. Abra uma nova conversa e envie `Use $seguranca-de-apps para revisar meu projeto antes da publicação.`

A ativação varia conforme a ferramenta. Se ela não reconhecer a skill, use a versão em arquivo único. Nenhuma das opções exige executar scripts deste repositório.

## O que o guia cobre

- Cadastro, login, segundo fator, recuperação de conta e permissões por perfil.
- Credenciais, banco de dados, arquivos privados e controles no servidor.
- Proteção contra abuso, limites de requisições, HTTPS e monitoramento.
- Cópias de segurança, restauração e decisão sobre a publicação.

## Privacidade e limites

Guarde o relatório preenchido em local privado. Nunca publique senhas, chaves, QR codes de autenticação, bases de dados, documentos de clientes ou logs com dados pessoais. Use exemplos fictícios ao pedir ajuda.

Este material é educativo. Uma avaliação depende do acesso e das evidências disponíveis. Sistemas que tratam dados sensíveis precisam de revisão humana adequada ao risco.
