# Guia de implementação

Ler antes de alterar código. Aplicar somente as seções relevantes à stack detectada no projeto.

## Sumário

- [Escolha da ferramenta](#escolha-da-ferramenta)
- [Duração e easing](#duração-e-easing)
- [CSS e APIs nativas](#css-e-apis-nativas)
- [Motion ou Framer Motion](#motion-ou-framer-motion)
- [GSAP](#gsap)
- [Arquitetura e performance de renderização](#arquitetura-e-performance-de-renderização)
- [Imagens, sticky e scroll](#imagens-sticky-e-scroll)

## Escolha da ferramenta

Escolher o mecanismo menos complexo capaz de entregar o efeito:

```text
CSS → IntersectionObserver / Web Animations API
→ dependência já existente → Motion/Framer Motion → GSAP
```

- Usar CSS para hover, press, estados simples, transições e animações declarativas.
- Usar `IntersectionObserver` para entradas pontuais no viewport.
- Reaproveitar a biblioteca já instalada quando isso mantiver consistência.
- Usar Motion para composição React, transforms derivados e transições de estado.
- Usar GSAP para timeline complexa, pinning, scrubbing e coordenação multiestágio.
- Não instalar GSAP para opacity/translate simples nem manter duas bibliotecas sem justificativa.

## Duração e easing

Faixas iniciais, ajustáveis à linguagem do projeto:

| Tipo | Duração aproximada |
| --- | --- |
| microinteração | 120–250 ms |
| transição de UI | 250–500 ms |
| entrada editorial | 500–900 ms |
| scroll-controlled | derivada do progresso, não de duração fixa |

Curvas de referência:

```css
/* entrada premium */
cubic-bezier(0.22, 1, 0.36, 1)

/* interação rápida */
cubic-bezier(0.4, 0, 0.2, 1)

/* movimento expressivo */
cubic-bezier(0.16, 1, 0.3, 1)
```

Evitar bounce pesado sem suporte claro da direção visual.

## CSS e APIs nativas

Preferir `transform` e `opacity`. Usar `filter` e `clip-path` com moderação. Evitar animar continuamente `width`, `height`, `top`, `left`, `margin` ou `padding` quando um transform produzir o mesmo resultado.

Para scroll manual:

- agrupar leituras de layout antes das escritas;
- limitar atualizações com `requestAnimationFrame`;
- usar listeners passivos quando aplicável;
- remover observers/listeners no cleanup;
- evitar alternar `getBoundingClientRect()` e escrita de estilo no mesmo frame.

Não ocultar conteúdo essencial no HTML inicial sem um fallback confiável. Uma falha de JavaScript não deve deixar a página invisível.

## Motion ou Framer Motion

Se a dependência já existir, preferir composição com primitives da biblioteca, por exemplo:

```tsx
useScroll()
useTransform()
useSpring()
motion.div
AnimatePresence
```

- Derivar vários transforms do mesmo `scrollYProgress` em vez de criar listeners duplicados.
- Centralizar hooks como `useParallax` ou `useScrollProgress` apenas se houver reutilização real.
- Usar a API de reduced motion da biblioteca.
- Evitar transformar a página inteira em client component por causa de uma seção; isolar a ilha animada.
- Estabilizar refs e dependências para não recriar animações em cada render.

## GSAP

Usar para timelines complexas, `ScrollTrigger`, pinning, scrubbing, horizontal scroll ou histórias multiestágio. Escopar e limpar sempre:

```tsx
useLayoutEffect(() => {
  const ctx = gsap.context(() => {
    // criar timeline e triggers
  }, rootRef)

  return () => ctx.revert()
}, [])
```

- Não registrar múltiplos triggers para a mesma responsabilidade.
- Recalcular medidas quando fontes/imagens alterarem o layout.
- Validar refresh, navegação client-side e desmontagem.
- Não combinar smooth scroll e `ScrollTrigger` sem sincronização explícita.

## Arquitetura e performance de renderização

Reutilizar primitives como `Reveal`, `MaskReveal`, `ParallaxMedia`, `AnimatedCounter`, `StickyStory`, `StackingCards`, `MagneticButton`, `TextScrub`, `Marquee` ou `SectionTransition` somente quando reduzirem duplicação.

Se o projeto tiver muitas animações, centralizar tokens compatíveis com sua stack:

```ts
export const motionTokens = {
  duration: { fast: 0.2, normal: 0.45, slow: 0.8 },
  distance: { small: 8, medium: 24, large: 48 },
  ease: {
    standard: [0.4, 0, 0.2, 1],
    out: [0.22, 1, 0.36, 1],
    expressive: [0.16, 1, 0.3, 1],
  },
}
```

Não criar uma camada abstrata para uma única ocorrência. Não duplicar tokens já existentes.

## Imagens, sticky e scroll

Para imagens animadas:

- preservar aspect ratio, `sizes`, lazy loading e otimização do framework;
- reservar espaço para evitar layout shift;
- usar um wrapper com overflow quando houver scale;
- não substituir `next/image` por `<img>` sem necessidade.

Antes de usar `position: sticky`, inspecionar ancestrais com:

```css
overflow: hidden | auto | scroll;
transform: ...;
contain: ...;
```

Essas propriedades podem alterar o containing block ou impedir sticky. Corrigir a arquitetura em vez de empilhar offsets e z-index arbitrários.

O scroll deve continuar previsível: sem traps, bloqueios desnecessários, alturas artificiais ou informação que só apareça ao rolar lentamente.
