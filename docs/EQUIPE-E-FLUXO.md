# Equipe, responsabilidades e fluxo de aprovação

## Direção criativa

**Responsáveis:** proprietário da Zoom Segurança e ChatGPT.  
**Missão:** conceber a experiência, propor e comparar alternativas, decidir o que impressiona sem comprometer clareza, aprovar animações e UX, priorizar roadmap, proteger a identidade do produto.

## Claude — diretor técnico / revisor crítico

**Missão:** revisar o plano do Codex, questionar soluções pesadas ou frágeis e propor caminhos melhores. Não é o executor principal neste arranjo.

**O que recebe:** PRD, arquitetura proposta, diff/PR do Codex, métricas de desempenho e vídeo da cena funcional.  
**O que entrega:** parecer com riscos, prioridades (bloqueador/importante/opcional), alternativas e sugestões concretas de código e testes.

**Perguntas obrigatórias:** O código aguenta toques repetidos? Renderiza em celular intermediário? As perguntas continuam disponíveis sem WebGL? Existe solução mais fluida e leve? A interação realmente muda o estado do mundo virtual? Segurança e privacidade estão protegidas?

## Codex — executor de software

**Missão:** implementar a aplicação, a máquina de estados, interações, animações de cena, UI acessível, integração de modelos, testes, documentação técnica e deploy de teste.

**Entrega:** código executável, PRs pequenos, evidência de teste, lista de limitações, instruções de execução. Não deve trocar requisitos sem sinalizar as consequências à direção criativa.

## Tripo AI — prototipagem de modelos

**Missão:** criar versões iniciais do avatar/props 3D inspiradas na referência aprovada. Validar topologia, rigging, proporção, peso, expressão e direitos/licença de uso antes de incorporar ao site. Não assumir que toda geração será animável de qualidade profissional.

## Spline — laboratório de cenários

**Missão:** testar rapidamente composição visual, iluminação e movimentos básicos, caso acelere a validação. Se o controle fino de rigging/mesh deformation ou desempenho for insuficiente, protótipo migra para React Three Fiber/Three.js.

## Possíveis colaboradores humanos

- Artista 3D especializado em personagem, rigging e animação.
- Especialista em UX acessível e teste com usuários.
- Técnico qualificado de cercas elétricas e alarmes para validar representações visuais.

## Fluxo por entrega

1. Direção criativa emite objetivo e critérios verificáveis.
2. Codex propõe plano técnico curto e entrega a menor cena executável.
3. Claude revisa código, experiência, acessibilidade, segurança e peso.
4. Codex implementa correções aceitas.
5. Direção criativa aprova em celular real e registra decisão.
6. Ampliar a experiência somente após o MVP passar nos critérios.

## Política de contratação

**Não contratar todas as assinaturas de início.** Começar com Codex (se disponível na conta) e uma solução de modelagem de personagem; utilizar Spline e Claude conforme necessidades claras. Rever custos, limites de uso, direitos comerciais dos modelos e compatibilidade dos formatos antes de pagar.
