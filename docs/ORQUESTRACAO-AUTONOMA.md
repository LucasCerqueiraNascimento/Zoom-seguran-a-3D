# Orquestração autônoma — comando `/start`

**Status:** proposta técnica, ainda **não ativada**.  
**Atualizado:** 2026-12-10  
**Projeto:** Zoom Segurança 3D

## Visão

O proprietário dá um comando curto **aqui na conversa com ChatGPT**, por exemplo:

```text
/start
```

O ChatGPT interpreta a ordem para o projeto Zoom Segurança 3D e **inicia uma missão identificável no GitHub**. Após a missão ser publicada, serviços de automação previamente configurados coordenam o ciclo entre planejamento, implementação, testes e revisão, sem exigir que o proprietário fique acionando cada IA. O chat não é um processo permanentemente ativo nem tem uma capacidade nativa de encaminhar todas as respostas das outras IAs sozinho.

## Fluxo proposto

```text
Usuário: /start (neste chat)
    ↓
ChatGPT cria Issue de missão no GitHub (com escopo, critérios e ID)
    ↓
GitHub Actions ou orquestrador dedicado detecta a missão
    ↓
Etapa A — Agente de planejamento/arquitetura faz proposta
    ↓
Etapa B — Codex executa tarefa em branch e abre Pull Request
    ↓
Etapa C — CI executa testes + agente revisor (Claude) comenta
    ↓
Se houver problema: retorna ao executor (no máximo 2 correções)
    ↓
Se os testes passam: sinaliza “Pronto para aprovação”
    ↓
Proprietário aprova merge/publicação
```

### Gatilho escolhido para v1

Usar uma **Issue nova** criada pelo ChatGPT com título `[AGENT-RUN] Cena 01 — arame frouxo` e referência à Issue #2, acompanhada de campos estruturados:

- `missao_id`: identificador único
- `origem`: chatgpt
- `tarefa`: título
- `contexto`: links para PRD e Issue
- `criterios_aceite`: validação verificável
- `status`: `queued`
- `ciclo`: 0
- `limite_ciclos`: 2
- `risco`: baixo / moderado / alto

A automação é ativada por `issues.opened` combinado com rótulo ou título de missão criado por conta autorizada. O gatilho **não deve** aceitar automaticamente comandos de qualquer pessoa porque o repositório está público. Usuários externos não devem poder disparar gastos, execuções arbitrárias nem publicação.

## Papéis operacionais

- **ChatGPT:** facilita briefing, define missão a pedido do usuário e acompanha resultados quando consultado. Não fica monitorando autonomamente a conversa.
- **Claude:** revisor técnico e crítico; pode também preparar plano de implementação.
- **Codex:** execução de código e testes, criando branch e Pull Request.
- **GitHub Actions / orquestrador:** controla a sequência e persiste o estado de cada missão.
- **Tripo AI/Spline:** ferramentas de produção de arte a serem integradas quando houver APIs e licenciamento adequados; não presumir que elas participem automaticamente.
- **Proprietário:** autoriza acesso, configuração de credenciais, limites financeiros e aprovação de merge/deploy.

## Proteções obrigatórias

1. Só iniciar fluxo a partir de identidade autorizada (não apenas palavra `/start` em Issue pública).
2. Segredos ficam em GitHub Secrets; jamais em arquivos, comentários ou mensagens públicas.
3. Limite de **uma missão ativa por vez** inicialmente.
4. Limite de **duas iterações de correção** por missão. Se falhar, abrir bloqueio e parar.
5. Definir limite de orçamento/uso e tempo de execução. Encerrar automaticamente se ultrapassar.
6. Execução sem permissão de fazer merge automático na `main`, publicar para produção, alterar cobrança, acessar segredos de clientes ou mudar permissões do repositório.
7. Controles de sandbox e permissões mínimas; distinguir texto de Issues como dado não confiável.
8. Conservar logs, PRs, testes, custos estimados, decisões e responsável por cada ação.
9. Não interpretar comentários de bots como novos gatilhos, evitando loops e custo infinito.
10. Não registrar dados pessoais e dados sensíveis de residências em Issues públicas.

## Dependências a configurar

- Workflows GitHub Actions no repositório, na branch padrão.
- Autenticação do serviço de execução do Codex e do Claude, conforme suas documentações e planos.
- Chaves/credenciais configuradas no GitHub Secrets, com controle de permissões.
- Processo de PR e CI para o projeto Next.js.
- Conta de API e cobrança: uso de API em automações normalmente **não está incluído** na assinatura ChatGPT Plus.
- Opcionalmente n8n como orquestrador visual — não obrigatório para a primeira versão.

## Comandos sugeridos

| Comando no ChatGPT | Ação após a configuração |
| --- | --- |
| `/start` | Criar missão para a tarefa prioritária não concluída (primeira: Issue #2). |
| `/start avatar` | Criar missão sobre a Issue #3, somente após referências serem validadas. |
| `/status` | Consultar no GitHub a etapa atual, links e bloqueios. |
| `/revisar` | Pedir revisão dos resultados da missão, quando existir PR. |
| `/parar` | Solicitar parada pelos mecanismos configurados; só confirmar após o sistema acusar interrupção. |

**Observação:** estes são **comandos convencionados para o projeto**, não comandos nativos de controle de agentes do aplicativo ChatGPT. Sem um fluxo configurado no GitHub, escrever `/start` pode no máximo instruir o ChatGPT a criar/registrar uma missão — não fará Claude e Codex trabalharem por conta própria.

## Primeiro teste de ponta a ponta

1. Configurar GitHub Actions e credenciais.
2. Enviar `/start` nesta conversa.
3. Verificar criação de Issue `[AGENT-RUN]` e execução de workflow.
4. Verificar que executor abriu PR sem alterar `main`.
5. Verificar que Claude revisou o código e que testes rodaram.
6. Se revisão reprovar, confirmar **uma** correção automática controlada.
7. Se aprovar, registrar resultado e aguardar revisão humana.
8. Registrar custo, tempo e falhas para decidir se escala o processo.

## Referências técnicas

- GitHub Actions `issues`/`issue_comment`: https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows
- Codex GitHub Action: https://github.com/openai/codex-action
- Claude Code GitHub Action: https://github.com/anthropics/claude-code-action
