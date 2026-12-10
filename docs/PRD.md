# PRD — Zoom Segurança 3D

**Versão:** 1.2  
**Data:** 10 de dezembro de 2026  
**Status:** documento mestre consolidado para equipe criativa e técnica  
**Plataforma:** web responsiva, experiência de uma página, português brasileiro  
**Nome comercial:** “Zoom Segurança” (provisório)

## 1. Problema, oportunidade e proposta de valor

O proprietário de uma residência pode não perceber sinais visíveis de deterioração em uma cerca elétrica ou de falha no alarme. Um site convencional com textos, serviços e um botão de orçamento não incentiva a exploração de problemas.

A proposta é converter curiosidade em uma avaliação guiada. O visitante explora um cenário 3D, observa exemplos de problemas, compara-os visualmente com seu próprio equipamento e recebe um resumo preliminar que pode levar ao atendimento profissional por WhatsApp.

**Promessa permitida:** “Descubra pontos de atenção que merecem avaliação.”  
**Promessa não permitida:** “Descubra com certeza se sua casa está segura.”

## 2. Princípios de produto

1. **Interação em primeiro lugar:** uma ação do visitante deve resultar em reação do avatar, do cenário ou do relatório.
2. **3D como linguagem, não decoração:** objetos possuem estados visualmente identificáveis e relevantes para as perguntas.
3. **Interface clean:** poucos elementos, uma pergunta de cada vez, transições fluidas e espaço visual.
4. **O cliente é protagonista:** ele escolhe equipamento, problemas observados e ritmo da avaliação.
5. **Acessível e seguro:** legendas, teclado, alternativa estática, redução de movimento, áudio opcional e nenhuma manipulação física.
6. **Responsividade e desempenho:** a avaliação deve ser concluída mesmo sem WebGL ou modelo carregado.
7. **Conversão sem pressão enganosa:** convite claro para avaliação técnica, sem sustos inventados ou falsa urgência.

## 3. Público-alvo e principais jornadas

**Público prioritário:** moradores e responsáveis por imóveis que já possuem cerca elétrica ou alarme e desejam identificar sinais aparentes de manutenção.  
**Público secundário:** pessoas interessadas em manutenção preventiva ou instalação/modernização — demanda que pode ser encaminhada ao WhatsApp, mas não é o foco da primeira versão.

**Objetivo do visitante:** compreender o que observar de modo seguro e decidir se procura assistência técnica.  
**Objetivo de negócio:** gerar conversas qualificadas pelo WhatsApp com um resumo que ajude a orientar a visita.

## 4. Identidade visual e direção artística

- Personagem 3D estilizado, carismático e expressivo, baseado **na segunda imagem conceitual aprovada na conversa**. A aprovação final do modelo animável depende de referência visual explicitamente escolhida e autorização de uso.
- Linguagem de filme de animação, sem parecer um boneco rígido ou apenas uma figura sobreposta ao site.
- Ambiente residencial moderno; muro, postes, isoladores, fios, central de cerca, painel de alarme, sensores e sirene.
- Paleta proposta: preto, amarelo e branco. Materiais e luzes sutis; evitar excesso de neon, partículas, painéis e textos.
- Tipografia contemporânea, legível e acessível, com botões grandes em celular.
- Câmera com transições suaves de aproximação e mudanças de ângulo, nunca interrompendo uma resposta do cliente.

## 5. Jornada interativa completa

### Cena 01 — Boas-vindas no muro

- O avatar está sobre o muro, em atividade profissional ilustrativa. Trechos da cerca apresentam frouxidão visível.
- Após a entrada do usuário, o personagem olha para a câmera, reage suavemente e cumprimenta.
- Fala curta e com legenda: **“Olá! Você sabe como está a segurança da sua casa? Vou te ajudar a observar alguns sinais.”**
- CTA principal: **“Avaliar minha segurança”**.
- Áudio começa **desligado por padrão**; usuário escolhe ativar. Também há opção de pular animação.

### Cena 02 — Escolha do sistema

- Duas opções de destaque: **“Cerca elétrica”** e **“Alarme residencial”**.
- Seleção causa mudança contínua de perspectiva (muro / interior da casa), sem recarga de página.
- Escolha persiste na sessão e define perguntas e animações seguintes.

### Cena 03 — Autoavaliação da cerca elétrica

Cada item tem: demonstração ilustrativa → pergunta → respostas **Sim / Não / Não sei** → registro → próximo ponto. Inclui botão **Voltar** e **Pular animação**.

1. **Arames frouxos:** trecho curvo; avatar demonstra visualmente tensionamento e alinhamento, sem instrução mecânica. Pergunta: **“Os arames da sua cerca estão frouxos assim?”**
2. **Arames rompidos:** fio interrompido; cena exibe resultado de reparo profissional, não uma sequência de conserto ensinável. Pergunta: **“Você percebe algum arame rompido?”**
3. **Vegetação encostando:** galhos próximos/encostando nos fios; avatar destaca a interferência e o estado visual sem contato. Pergunta: **“Há plantas ou galhos encostando na cerca?”**
4. **Isoladores:** componente visualmente danificado; avatar compara peça íntegra e danificada. Pergunta: **“Você vê alguma peça quebrada ou danificada?”**
5. **Central:** exibição genérica de aviso de falha; sem abrir gabinete. Pergunta: **“Sua cerca apresenta falhas ou disparos inesperados?”**
6. **Manutenção preventiva:** avatar consulta tablet. Pergunta: **“Quando foi a última manutenção?”** Opções: **Menos de 6 meses / Entre 6 meses e 1 ano / Mais de 1 ano / Não lembro**.

### Cena 04 — Autoavaliação do alarme

- Aproximação da área interna de uma residência ilustrativa.
- Itens demonstrados: sensores com falha aparente; disparos inesperados; controle sem funcionar; indicação de bateria fraca; tempo desde a última manutenção.
- Perguntas curtas e com respostas simples. Para sinais que não podem ser observados visualmente, perguntar sobre **experiências relatadas**, sem insinuar diagnóstico à distância.

### Cena 05 — Resultado preliminar

- Avatar consulta tablet e apresenta **o resumo das respostas do visitante**.
- Classificações qualitativas possíveis: **Nenhum problema aparente relatado / Manutenção preventiva a considerar / Inspeção técnica recomendada / Sinais relatados que merecem atenção prioritária**.
- Linguagem baseada nas respostas, sem score de segurança fictício, falsa certeza ou laudo.
- O relatório permanece visível sem cadastro obrigatório; dados de contato são solicitados somente se necessários para uma ação escolhida pelo usuário.

### Cena 06 — Convite ao atendimento

- Personagem se aproxima e diz: **“Encontramos alguns pontos que merecem atenção. Quer que um técnico avalie seu sistema?”**
- CTA: **“Solicitar visita técnica”**, que abre WhatsApp com mensagem de texto pré-preenchida e editável.
- O texto contém tipo de sistema e somente os problemas que o próprio visitante relatou. Não incluir endereço, contato ou outras informações automaticamente.
- Se nenhum telefone comercial estiver configurado, oferecer cópia da mensagem e não simular o envio.

## 6. Comportamentos do avatar

**Animações base:** idle/respiração, piscar, olhar, cabeça acompanha cursor (desktop), reconhecer toque, andar ou reposicionar, agachar/levantar, apontar, sorrir, consultar tablet, introduzir equipamento e demonstrar serviço virtual.

**Animações principais:** manipular ferramenta de forma ilustrativa; fio deformável passando progressivamente de frouxo a tensionado; reagir às respostas; transições entre cenas sem teletransporte abrupto.

**Estados e prioridade:** `idle`, `greeting`, `inspect`, `demonstrate`, `ask`, `react`, `transition`, `summary`. Entradas rápidas repetidas não devem provocar travamentos nem misturar animações incompatíveis.

**Falas e áudio:** português brasileiro; áudio e lip-sync são aprimoramento de segunda fase. No MVP, texto/legendas funcionais são mais importantes que síntese de voz.

## 7. Interação e navegação

- Uma única experiência web com controle de estado, sem múltiplas páginas de formulário.
- Navegação por toque e botões; hover é apenas um aprimoramento no desktop.
- O 3D responde à seleção do usuário, mas o questionário permanece independente da conclusão de animações.
- Indicador discreto de progresso; controles Voltar, Continuar/Pular animação, Ativar/desativar áudio.
- Considerar teclado e leitores de tela; elementos 3D devem possuir equivalentes textuais e controles acessíveis.
- Respeitar preferência de movimento reduzido e oferecer alternativa de contraste/visibilidade.
- Não bloquear a conclusão do fluxo por carregamento, vídeo ou falha do modelo tridimensional.

## 8. Segurança operacional, privacidade e comunicação

- **Proibido incentivar o usuário a tocar, testar, consertar ou tensionar fios reais.** Nunca solicitar subida em muros, abertura de centrais, acesso a painéis energizados ou manipulação de instalações.
- Toda cena de manutenção é simulação visual; assistência real requer profissional habilitado e procedimentos de segurança adequados.
- Exibir aviso breve e contextual: **“Avaliação preliminar com base no que você observa, sem tocar nos equipamentos.”**
- Observações não substituem inspeção presencial; evitar promessas de segurança.
- LGPD: minimizar coleta; se armazenar avaliação identificável, apresentar finalidade, base legal aplicável e política de retenção; separar analytics de dados de contato; proteger eventuais informações sobre vulnerabilidades residenciais.
- Não expor informações de casas específicas em logs públicos e não usar endereço residencial no link público.

## 9. Funcionalidades por prioridade

### MVP obrigatório (P0)

- Cena sobre o muro com avatar e arame visualmente frouxo.
- Clique/toque no arame, reação do avatar e demonstração gradual de tensionamento.
- Pergunta Sim / Não / Não sei registrada no estado da aplicação.
- Versão mobile com controle por toque e sem dependência de som.
- Pular animação, voltar, legendas/textos e fallback 2D.
- Projeto executável em navegador e publicado em URL de teste.

### Segunda entrega (P1)

- Cenário de cerca completo e seleção de cerca versus alarme.
- Perguntas completas das duas jornadas.
- Resultado preliminar personalizado e CTA WhatsApp.
- Ajustes visuais de personagem/câmera, avaliação do custo de animações adicionais.

### Evolução (P2)

- Voz e sincronização labial, personalização por contexto, animações faciais avançadas.
- Analytics de funil, experimentos A/B, painel interno e banco de dados somente se necessários e aprovados.
- Microinterações adicionais, refinamentos de cinematografia e expansão de componentes ilustrativos.

## 10. Arquitetura proposta

- **Web:** Next.js, React, TypeScript e Tailwind CSS.
- **Cena 3D final:** Three.js + React Three Fiber + Drei; **orquestração:** GSAP (e ScrollTrigger apenas quando rolagem realmente ajudar).
- **Personagem e cenário:** Blender + arquivos GLB/GLTF com rigging, materiais leves, animações e blend shapes quando viáveis.
- **Prototipagem:** Spline para explorar composição e testes rápidos; sua adoção definitiva depende de desempenho e de controle das animações.
- **Modelagem assistida:** Tripo AI para modelos iniciais; revisão humana de topologia, peso, rigging, aparência e direitos de uso.
- **Áudio opcional:** gravação ou serviço de voz (a escolher após teste).
- **Dados opcionais:** Supabase; não bloquear MVP esperando backend.
- **Infraestrutura:** GitHub, Vercel e CDN de assets quando necessário.

As tecnologias são **hipóteses de implementação**, sujeitas ao teste técnico. Não pressupor que uma imagem 2D já seja um personagem 3D animável.

## 11. Critérios de aceite

1. A pessoa consegue iniciar o fluxo sem ler um bloco extenso de texto.
2. Arame começa visivelmente frouxo e termina visivelmente tensionado por transição gradual ligada à ação do usuário.
3. Avatar reage ao evento, não apenas toca um vídeo independente.
4. A interação tem resposta satisfatória em celular intermediário; meta de avaliação inicial: ~30 FPS ou melhor em dispositivo de referência compatível, sem bloquear perguntas.
5. O usuário conclui o questionário com 3D desabilitado.
6. Perguntas, escolhas e resumo permanecem coerentes ao usar Voltar.
7. Com som desligado, a experiência continua compreensível.
8. O resultado não afirma diagnóstico técnico definitivo.
9. O WhatsApp só recebe os dados intencionalmente enviados pelo cliente.
10. A experiência se mantém visualmente limpa e intuitiva.

## 12. Métricas e verificação

Acompanhar somente após consentimentos e instrumentação apropriados: início de avaliação, conclusão, desistência por etapa, uso do modo 2D, desempenho em dispositivos móveis, cliques no CTA, pedidos efetivos de visita. Não interpretar clique em WhatsApp como venda concluída.

## 13. Equipe e governança

- **Proprietário + ChatGPT:** direção criativa e de produto, definição de experiência, revisão do PRD e aprovação final.
- **Claude:** arquiteto técnico e revisor crítico independente; identifica riscos, alternativas de implementação e problemas de desempenho; ajuda a estruturar fluxo conversacional. Não substitui testes no navegador.
- **Codex:** programador executor; implementa aplicação e testes, integra 3D, animações e perguntas; documenta decisões e limitações.
- **Tripo AI:** apoio à modelagem do avatar/props em 3D; gera pontos de partida, não garante resultados finais.
- **Spline:** laboratório de conceitos e cenários interativos, uso condicional à qualidade do protótipo.
- **Artista 3D/animador humano:** contratado se necessários ajustes avançados de topologia, rigging, atuação, expressão facial e animação.
- **Técnico em segurança:** valida realismo e limites das representações de manutenção.

## 14. Plano de desenvolvimento

1. **Direção artística:** definir uma referência única do avatar; validar escopo visual e autorização de uso.
2. **Prova de conceito:** cena do fio frouxo, evento do usuário e reação animada.
3. **Revisão técnica independente:** Claude analisa arquitetura, peso e comportamento móvel; Codex corrige pontos aceitos.
4. **Validação com usuário:** teste rápido em celulares reais, inclusive de médio desempenho.
5. **Expansão:** fluxo completo de cerca/alarme e resumo por WhatsApp.
6. **Acabamento:** animações, efeitos e áudio apenas após garantir fluidez e conversão.

**Diretriz final:** não construir uma landing page estática com personagem de enfeite. O avatar, o cenário e a interface precisam compor um mesmo sistema interativo, com ações e reações relacionadas à avaliação.
