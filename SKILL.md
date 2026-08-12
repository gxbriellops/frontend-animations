---
name: frontend-animations
description: Analisa, planeja, implementa, refina e audita animações em interfaces web — especialmente landing pages, páginas de vendas, portfólios, sites de produto e marketing. Use quando o pedido envolver motion design, transições, efeitos de scroll, parallax, sticky storytelling, reveals, microinterações, feedback visual, animações com CSS, Motion/Framer Motion ou GSAP, ou quando for necessário melhorar hierarquia, narrativa, conversão e qualidade percebida sem prejudicar responsividade, acessibilidade e performance.
---

# Frontend Animations

Analisar a interface antes de editar. Tratar movimento como parte da hierarquia e da narrativa, não como decoração. Escolher poucas interações com função clara e preservar o sistema visual existente.

## Compatibilidade entre agentes

Executar este fluxo em qualquer agente compatível com o padrão Agent Skills. Não depender de nomes de ferramentas, comandos internos ou recursos exclusivos de um produto.

- Mapear operações por capacidade: localizar arquivos, ler código, editar, executar checks e inspecionar a interface.
- Usar as ferramentas equivalentes disponíveis no agente hospedeiro e respeitar suas permissões.
- Obedecer às instruções do repositório e do agente hospedeiro antes destas orientações quando houver conflito.
- Tratar `agents/openai.yaml` como metadado opcional da OpenAI; nunca exigir esse arquivo para executar a skill.
- Se não houver preview visual ou automação de navegador, validar por código e checks disponíveis e declarar que a inspeção visual não foi executada.
- Se não houver permissão para instalar dependências, preferir a infraestrutura existente ou relatar a limitação sem contornar a política do ambiente.

## Carregamento progressivo

Não ler todas as referências por padrão. Após inspecionar o pedido e o projeto, abrir somente os arquivos necessários:

- Para classificar seções, definir intensidade, distribuir ritmo ou recomendar animações, ler [references/section-strategy.md](references/section-strategy.md).
- Para escolher entre efeitos como reveal, stacking, sticky story, marquee, expansão de mídia ou before/after, ler [references/motion-patterns.md](references/motion-patterns.md).
- Antes de implementar ou alterar código, ler [references/implementation.md](references/implementation.md). Consultar apenas as partes compatíveis com a stack detectada.
- Antes de concluir uma implementação, ler [references/quality-checks.md](references/quality-checks.md). Em uma auditoria sem edição, ler esse arquivo somente se o escopo incluir mobile, acessibilidade, conversão ou performance.

Não abrir uma referência apenas por ela existir. Não duplicar seu conteúdo no raciocínio ou na entrega; extrair somente as regras aplicáveis ao caso atual.

## Fluxo obrigatório

### 1. Inspecionar o projeto

Localizar a página, suas seções e componentes compartilhados. Identificar:

- framework, roteamento e limites client/server;
- estratégia de estilos, breakpoints e tokens visuais;
- dependências de animação já instaladas;
- animações, transforms e listeners existentes;
- imagens, elementos sticky e regras de overflow;
- tratamento de `prefers-reduced-motion`;
- comandos disponíveis para lint, typecheck, testes, build e preview.

Não presumir que Motion, Framer Motion, GSAP, Lenis ou outra biblioteca esteja disponível. Não instalar uma dependência antes de confirmar que a solução realmente exige isso.

### 2. Entender a experiência

Percorrer a página na ordem do visitante. Determinar internamente o papel de cada seção e onde movimento melhora atenção, compreensão, feedback, prova ou conversão.

Manter majoritariamente estáticas as seções cuja função é leitura. Reservar maior intensidade para poucos momentos estratégicos. Evitar aplicar a mesma entrada genérica em todas as seções.

### 3. Criar o mapa de movimento

Para cada interação escolhida, registrar internamente:

```text
alvo → objetivo → intensidade → gatilho → comportamento mobile → reduced motion
```

Priorizar aproximadamente 2–3 interações marcantes, 3–6 secundárias e microinterações úteis, ajustando a quantidade ao tamanho e ao estilo da página.

### 4. Escolher a solução mínima

Usar o mecanismo menos complexo que entregue o efeito com manutenção segura. Reutilizar a infraestrutura do projeto e manter o limite client-side tão pequeno quanto possível.

Criar abstrações somente quando eliminarem repetição real. Preservar componentes, tokens, otimização de imagens e comportamento responsivo existentes.

### 5. Implementar por etapas

Começar pelas interações de maior impacto. Após cada etapa relevante, verificar fluxo, legibilidade e regressões antes de ampliar o escopo.

Não bloquear o scroll normal, atrasar conteúdo essencial, esconder CTAs, depender de movimento preciso do ponteiro ou exigir rolagem lenta para compreender a página.

### 6. Validar

Validar em viewport desktop e mobile, com movimento normal e reduzido. Executar os checks disponíveis e inspecionar visualmente os estados inicial, intermediário e final das animações.

Confirmar que não surgiram layout shift, conteúdo invisível, scroll traps, overflow inesperado, hidratação quebrada, listeners sem cleanup ou custo desproporcional de bundle/renderização.

## Regras de decisão

- Se movimento não melhora hierarquia, narrativa, feedback ou conversão, manter estático.
- Se duas soluções funcionam, escolher a mais simples.
- Se o efeito depende de pointer hover, oferecer alternativa completa para touch e teclado.
- Se uma seção exige conteúdo para justificar o efeito, não inventar complexidade visual para compensar conteúdo insuficiente.
- Se o projeto já tem linguagem de motion, estendê-la em vez de introduzir outra.
- Se uma mudança estrutural ampla for necessária para animar algo, reavaliar o benefício antes de fazê-la.

## Resultado esperado

Entregar uma interface intencional, coesa, responsiva, acessível e rápida. Ao finalizar, resumir:

- quais interações foram adicionadas ou alteradas e por quê;
- como mobile e reduced motion foram tratados;
- quais verificações foram executadas;
- qualquer limitação ou risco remanescente.

Quando o usuário pedir análise e implementação dinâmica, não devolver a decisão com “quais animações você quer?”. Inspecionar, escolher, implementar e validar com base no conteúdo e no código reais.
