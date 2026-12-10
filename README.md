# Zoom Segurança 3D — Experiência interativa de autoavaliação

> **Status:** planejamento e protótipo. **Versão do PRD:** 1.2 — 10/12/2026.

## Visão

Uma experiência web imersiva, mobile-first e minimalista em que um avatar 3D, inspirado no responsável pela empresa, guia visitantes por uma **autoavaliação visual e preliminar** da cerca elétrica ou do alarme residencial.

O visitante não preenche um formulário tradicional: interage com um cenário. Ao tocar em um arame frouxo, por exemplo, o personagem reage e demonstra **virtualmente** a mudança entre a condição defeituosa e a condição após manutenção profissional. Em seguida, pergunta se o usuário observa algo parecido em casa. Cada resposta compõe um resumo para solicitação de visita técnica.

**Regra do produto:** toda interação importante gera uma reação visível, compreensível e relacionada ao diagnóstico preliminar.

## Objetivo do primeiro protótipo

**Uma cena, um problema, uma reação.** Antes de criar a casa inteira, entregar uma cena navegável no celular com:

1. Avatar 3D sobre muro residencial e arames frouxos visíveis.
2. Olhar/cabeça acompanhando cursor no desktop; interação por toque no celular.
3. Toque no trecho frouxo → aproximação de câmera → reação do avatar → demonstração animada de tensionamento.
4. Pergunta: **“Os arames da sua cerca estão assim?”** Respostas: **Sim / Não / Não sei**.
5. Resposta registrada no fluxo e possibilidade de continuar, voltar ou pular a animação.
6. Alternativa 2D quando o dispositivo não suportar a cena 3D.

O objetivo não é simular trabalho elétrico real nem instruir o usuário a fazê-lo; a demonstração é exclusivamente ilustrativa.

## Documentação

- [PRD completo](docs/PRD.md) — conceito, telas/cenas, conteúdo, requisitos e métricas.
- [Plano do MVP](docs/MVP-PRIMEIRA-CENA.md) — escopo, critérios de aceite, tarefas e testes.
- [Arquitetura e decisões técnicas](docs/ARQUITETURA.md) — stack proposta, contratos, desempenho, dados e riscos.
- [Equipe de IAs e colaboradores](docs/EQUIPE-E-FLUXO.md) — atribuições de direção criativa, Claude, Codex, Tripo AI, Spline e equipe humana.
- [Briefing para execução](docs/BRIEFING-COLABORADORES.md) — instruções objetivas para enviar a executores.

## Diretrizes essenciais

- **Experiência limpa:** pouco texto, uma pergunta por vez, botões grandes e animações com função clara.
- **Mobile-first:** avaliação não depende de mouse, som ativado, rolagem complexa nem hardware de alto desempenho.
- **Segurança:** apenas observação visual à distância, nunca pedir para tocar fios, subir em muros ou abrir centrais.
- **Honestidade:** resultado preliminar, não laudo técnico; nada de “percentual de segurança” fictício.
- **Privacidade:** mínimo de dados, consentimento quando aplicável; nenhuma informação sensível da residência em páginas públicas.

## Estado atual

- [x] Conceito e PRD documentados.
- [x] Papéis iniciais da equipe definidos.
- [x] Repositório remoto criado pelo responsável.
- [ ] Arte conceitual definitiva e direitos de uso dos assets conferidos.
- [ ] Modelo 3D rigado aprovado.
- [ ] Cena interativa implementada e testada.
- [ ] Integração com WhatsApp validada.

**Observação:** “Zoom Segurança” é nome provisório adotado nos encontros de planejamento; identidade comercial, número de WhatsApp e domínio precisam de confirmação. Não há aplicativo pronto ou modelo 3D animado incluído neste pacote; o material é a base documental para execução.

## Painel de colaboração da equipe

- [Central de ideias e decisões](https://github.com/LucasCerqueiraNascimento/Zoom-seguran-a-3D/issues/1)
- [Painel de tarefas e problemas](https://github.com/LucasCerqueiraNascimento/Zoom-seguran-a-3D/issues)
- [Guia de trabalho para as IAs](docs/PAINEL-DA-EQUIPE.md)

As ferramentas **não conversam entre si automaticamente**: cada IA ou colaborador precisa ter acesso e ser acionado para ler, comentar e revisar os tópicos.
