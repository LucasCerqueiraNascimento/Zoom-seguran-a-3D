# Arquitetura técnica — hipótese inicial

## Stack proposta

- Next.js (App Router), React, TypeScript, Tailwind CSS.
- React Three Fiber, Three.js e Drei para renderização 3D.
- GSAP para transições; usar ScrollTrigger apenas se houver uma razão clara para o scrollytelling.
- GLB/GLTF para avatar e cenário; Blender como ferramenta de ajuste e animação.
- Vercel para deploy; Supabase apenas nas fases em que armazenamento se justificar.

## Separação de responsabilidades

A máquina de estados da jornada **não pode depender do tempo do vídeo ou da disponibilidade do WebGL**. Os componentes 3D apresentam o estado; a lógica de questionário o controla.

**Estados principais:** `intro`, `choose-system`, `inspect-item`, `question`, `summary`, `contact`.

**Estado da demonstração:** `idle`, `selected`, `animating`, `complete`, `skipped`.

**Resposta do item:** `yes`, `no`, `unknown` ou `null`, separada de animação. Para tempo de manutenção, valores específicos.

**Exemplo de contrato conceitual:**

```ts
type Equipment = 'electric_fence' | 'alarm';
type Answer = 'yes' | 'no' | 'unknown';

type InspectionAnswer = {
  itemId: string;
  answer: Answer | string;
};

type InspectionSession = {
  equipment: Equipment | null;
  answers: InspectionAnswer[];
};
```

## Rendering e animação

1. Renderizar cenário mínimo antes de carregar materiais ricos.
2. Usar geometria controlável para representar o fio frouxo e tensionado; comparar implementação com curva Bézier, rig leve ou morph target.
3. Sincronizar reação do avatar e movimento do fio via eventos de estado, sem amarrar resultado a animação que pode travar.
4. Evitar dependência de hover para dispositivos sensíveis a toque.
5. Manter um componente HTML acessível para perguntas e navegação; não fazer botões essenciais exclusivamente dentro do canvas WebGL.
6. Modelo/avatar deve permitir expressões básicas e blend de animações; corrigir problemas de rigging em Blender quando necessário.

## Metas e limites de desempenho (a validar)

- Diretriz: iniciar a interface útil rapidamente, independentemente dos assets.
- Meta exploratória: manter perto de 30 FPS ou melhor em Android intermediário de teste para a cena MVP.
- Assets com LOD/compactação de geometria e texturas; carregamento sob demanda; desligar sombras pesadas e reflexos caros em aparelhos limitados.
- Preferência por versão 2D automaticamente disponível quando WebGL falhar ou for incompatível.
- Não impor download de dezenas de MB para responder a uma pergunta.
- Instrumentar tempo de inicialização e quedas de quadros antes de otimizações de aparência.

## WhatsApp (fase seguinte)

Construir texto pré-preenchido com `equipment` e respostas relatadas, com URL oficial do WhatsApp e **número comercial validado**. O visitante deve revisar a mensagem antes de enviar. Não registrar “conversão realizada” até existir evidência real de contato, e nunca armazenar dados privados no link da página.

## Dados e privacidade

O MVP pode guardar respostas apenas em memória local durante a visita, sem persistência. Para uma etapa com Supabase, decidir previamente se há consentimento, finalidade, base legal, retenção, proteção e limitação de acesso. Evitar armazenar endereços, fotografias de residências e vulnerabilidades específicas sem necessidade real.

## Riscos e mitigação

| Risco | Mitigação |
| --- | --- |
| Avatar 2D não se converte bem em 3D animável | Revisar modelagem, rigging, consistência visual e licenças; usar artista humano se necessário |
| Animação bonita mas não reativa | Exigir estados e eventos verificáveis antes da aprovação |
| Desempenho baixo no celular | Reduzir polígonos, efeitos e assets; fallback HTML/2D |
| Caminho preso à narração | Áudio opcional, legendas e animação pulável |
| Questões de segurança física | Apenas demonstração virtual e observação visual à distância |
| Excesso de ferramentas e assinaturas | Adotar por necessidade testada; evitar custos antes de provar primeira interação |
| IA reescreve decisões sem aprovação | Registrar decisões e aprovar mudanças significativas no PRD |

## Definições pendentes

- Referência final do avatar 3D e seus direitos de uso.
- Nome comercial definitivo, identidade e número de WhatsApp.
- Provedores de voz (se houver), consentimento e política de dados.
- Critérios de orçamento e devices de teste representativos.
