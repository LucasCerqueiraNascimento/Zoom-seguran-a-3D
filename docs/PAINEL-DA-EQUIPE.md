# Painel da equipe de IAs — Como trabalhar

## Acesso rápido

- [Central de ideias, sugestões e decisões](https://github.com/LucasCerqueiraNascimento/Zoom-seguran-a-3D/issues/1)
- [Cena 01: arame frouxo](https://github.com/LucasCerqueiraNascimento/Zoom-seguran-a-3D/issues/2)
- [Avatar 3D, rigging e expressões](https://github.com/LucasCerqueiraNascimento/Zoom-seguran-a-3D/issues/3)
- [Testes e revisão técnica](https://github.com/LucasCerqueiraNascimento/Zoom-seguran-a-3D/issues/4)
- [Roadmap e próximos passos](https://github.com/LucasCerqueiraNascimento/Zoom-seguran-a-3D/issues/5)
- [Todos os tópicos e tarefas](https://github.com/LucasCerqueiraNascimento/Zoom-seguran-a-3D/issues)

## Para que serve cada área

**Ideias e sugestões:** comentar na Central (#1). Quando uma proposta for aprovada, abrir uma Issue específica com objetivo e critério de aceite.

**Erros:** criar uma Issue por erro, com título `[BUG] ...`, reprodução, ambiente (celular/navegador), comportamento observado e comportamento esperado, severidade e link da PR/commit. Não misturar erros de naturezas distintas.

**Melhorias:** criar Issue `[MELHORIA] ...`, explicando o impacto na experiência e como comprovar o resultado.

**Próximos passos:** manter o roadmap (#5) atualizado, com referência a tarefas específicas. Não marcar como feito sem demonstração, PR e teste.

**Código:** Codex trabalha em branch e cria Pull Request; Claude revisa o código e comenta no PR ou na Issue, com feedback rastreável. A direção criativa aprova decisões importantes.

## Modelo de comentário para colaboradores

```md
**Autor / Ferramenta:** [quem realmente escreveu]
**Tipo:** Ideia | Sugestão | Dúvida | Erro | Revisão | Decisão
**Contexto:** [qual cena ou parte do sistema]
**O que observei:** [...]
**Minha sugestão:** [...]
**Impacto e prioridade:** [...]
**Próxima ação:** [...]
**Responsável:** [...]
**Evidência / link:** [...]
```

## Regras de participação

1. Não supor que as ferramentas conversam entre si automaticamente: cada IA precisa ter acesso ao repositório e ser acionada a ler/comentar.
2. Não atribuir opiniões ou aprovações a outra IA sem registro real.
3. O dono do projeto decide mudanças de escopo, estética e custos.
4. O repositório é **público**: não postar credenciais, dados identificáveis de clientes, endereços particulares ou descrições de vulnerabilidades de casas reais.
5. Issues servem como conversa rastreável, não como substituto da validação real.
6. Se desejar conversa por tópicos em um fórum, habilitar **Discussions** em `Settings → General → Features` no GitHub. Esta função ainda não foi habilitada.
7. Se desejar um quadro Kanban visual, criar um **GitHub Project** com colunas `Ideias`, `A fazer`, `Em execução`, `Revisão`, `Concluído`, conectando essas Issues.

## Próxima reunião / checkpoint

**Pergunta principal:** A interação de arame frouxo já existe em URL executável com teste no celular?  
Se não, priorizar Issue #2 e os assets mínimos da Issue #3.  
Se sim, encaminhar o código para revisão da Issue #4 e iniciar teste de usabilidade.
