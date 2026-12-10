# MVP — Primeira cena: arame frouxo

## Hipótese a testar

Um visitante entende o problema, interage com o cenário e responde uma pergunta de avaliação porque a cena e o personagem reagem de modo claro à sua ação.

## Escopo estrito

**Entra:** muro estilizado; dois postes; trechos de fio com curvatura; avatar representativo; câmera única com aproximação; reação ao clique/toque; transição fio frouxo → tensionado; pergunta Sim/Não/Não sei; salvar resposta em memória de sessão; botões Voltar/Pular; fallback 2D; responsividade.

**Não entra:** modelo completo da casa, integração real com WhatsApp, banco de dados, fala com IA, lip-sync avançado, todas as perguntas da avaliação, painel administrativo, simulação elétrica funcional.

## Storyboard interativo

| Estado | Gatilho | Resultado visual | Interface |
| --- | --- | --- | --- |
| 0. Entrada | Abrir página | Avatar trabalhando, fio visivelmente frouxo | “Toque no arame para ver” |
| 1. Interesse | Toque no fio | Avatar para e olha; câmera aproxima | Legenda curta do avatar |
| 2. Demonstração | Após interesse | Avatar demonstra a intervenção virtual; fio muda de forma de maneira progressiva | “Pular animação” disponível |
| 3. Pergunta | Conclusão ou pulo | Avatar indica a cerca; modelo estabiliza | “Sua cerca está assim? Sim / Não / Não sei” |
| 4. Resposta | Uma opção escolhida | Reação sutil correspondente | Resposta guardada, Continuar / Voltar |

## Entrega exigida do executor

- URL acessível da cena funcional no navegador.
- Código versionado no GitHub e instruções de execução local.
- Modelo/asset com procedência e licenças documentadas.
- Vídeo curto demonstrando desktop e toque no celular como evidência complementar — vídeo **não substitui** a cena executável.
- Relatório de testes em Android intermediário e desktop; gargalos de performance e limitações.
- Quadro de decisões: por que usar malha deformável, blend shapes ou animações pré-fabricadas para o fio; por que escolher o pipeline de avatar proposto.

## Testes de aceitação

- [ ] O arame responde ao toque, inclusive no celular.
- [ ] O fio não troca instantaneamente de uma imagem para outra; há deformação progressiva visível.
- [ ] A reação do avatar é disparada pela interação real.
- [ ] O usuário consegue pular qualquer animação longa.
- [ ] A pergunta funciona com áudio desligado e em modo 2D.
- [ ] Resposta pode ser alterada ao voltar.
- [ ] O app não trava quando se toca repetidamente ou em meio a uma transição.
- [ ] O usuário não é incentivado a manipular uma cerca real.
- [ ] Layout funciona em tela pequena e orientação vertical.

## Processo de revisão

1. Codex implementa versão funcional mínima.
2. Claude revisa estratégia de renderização, lógica de estado, estabilidade e peso do bundle.
3. Direção criativa avalia expressividade, clareza e personalidade do personagem.
4. Corrigir os problemas críticos antes de ampliar o cenário.

## Critério de continuidade

Só iniciar a segunda cena após uma pessoa que nunca viu o projeto conseguir iniciar, tocar no arame e responder a pergunta sem orientação externa.
