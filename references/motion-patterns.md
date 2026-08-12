# Catálogo de padrões de movimento

Consultar apenas quando for necessário escolher um efeito. Combinar padrões compatíveis e manter cada interação ligada a um objetivo claro.

## Sumário

- [Padrões narrativos](#padrões-narrativos)
- [Padrões de mídia e prova](#padrões-de-mídia-e-prova)
- [Padrões de interação](#padrões-de-interação)
- [Critérios de seleção](#critérios-de-seleção)

## Padrões narrativos

### Sticky storytelling

**Usar em:** método, processo, história, serviço complexo ou etapas com mídia associada.

**Combinar:** conteúdo sticky + passo ativo + troca de mídia + progresso.

**Guardrails:** inspecionar ancestrais com `overflow`, `transform` ou `contain`; reduzir ou remover pinning no mobile; garantir compreensão em scroll rápido.

### Card stacking

**Usar em:** benefícios, pilares, etapas, diferenciais ou objeções.

**Combinar:** container sticky + sobreposição + pequeno `translate` + escala de profundidade.

**Guardrails:** preservar ordem de leitura e foco; oferecer uma pilha simples ou fluxo vertical no mobile.

### Horizontal narrative

**Usar em:** portfólio, casos, timeline ou conjunto amplo de features.

**Combinar:** seção sticky + progresso vertical convertido em translação horizontal.

**Guardrails:** exigir conteúdo suficiente; não capturar wheel/touch desnecessariamente; simplificar em telas pequenas.

### Sequential construction

**Usar em:** sistemas, diagramas, arquitetura, workflow ou funil.

**Combinar:** título → linha → card → conexão → próximo card.

**Guardrails:** manter a estrutura final compreensível sem animação e em reduced motion.

### Section overlap

**Usar em:** transição entre capítulos visualmente importantes.

**Combinar:** seção anterior sticky + próxima sobreposta + scale/opacity discretos.

**Guardrails:** usar raramente; verificar stacking context, altura total e navegação por âncoras.

## Padrões de mídia e prova

### Cinematic image

**Usar em:** hero, produto, retrato, lifestyle ou seção de autoridade visual.

**Combinar:** mask reveal + scale inicial de aproximadamente `1.04–1.10` para `1` + parallax muito sutil.

**Guardrails:** aplicar `overflow: hidden`; preservar aspect ratio; evitar parallax que altere o crop de modo agressivo.

### Expanding media

**Usar em:** transição intro→história, caso→prova ou portfólio→CTA.

**Combinar:** mídia contida + scale/width responsivo + redução de radius + takeover da seção.

**Guardrails:** preferir transform quando possível; validar layout shift e custo de animar dimensões.

### Before/after

**Usar em:** redesign, branding, otimização ou fluxo antigo→novo.

**Combinar:** slider arrastável, reveal controlado por scroll ou pointer.

**Guardrails:** suportar teclado e touch; rotular estados; não depender apenas de gesto preciso.

### Proof metrics

**Usar em:** vendas, clientes, transações, crescimento, anos ou resultados.

**Combinar:** contador + stagger pequeno + label.

**Guardrails:** manter o valor final disponível para leitores de tela; não animar números decorativos.

### Specialist/founder

**Usar em:** páginas de marca pessoal ou autoridade.

**Combinar:** retrato pinned + biografia em fluxo + scale/crop sutis; opcionalmente assinatura, quote ou estatísticas.

**Guardrails:** evitar alturas artificiais e recortes ruins em mobile.

## Padrões de interação

### Editorial text reveal

**Usar em:** manifesto, posicionamento ou argumento curto.

**Combinar:** scrub de palavras + hierarquia de opacidade.

**Guardrails:** não usar em textos longos; manter contraste mínimo legível mesmo no estado inativo.

### Interactive CTA

**Usar em:** ação principal com linguagem visual compatível.

**Combinar:** fill + seta + feedback de hover/press; magnetismo apenas sutil.

**Guardrails:** nunca deslocar o hit target, reduzir clareza ou depender de pointer. No mobile, usar feedback de press.

### Velocity-responsive marquee

**Usar em:** logos, keywords, categorias, clientes ou tecnologias.

**Combinar:** marquee contínuo + pequena modulação pela velocidade do scroll.

**Guardrails:** manter leitura, pausar/reduzir quando necessário e desativar em reduced motion.

### Floating composition

**Usar em:** hero ou showcase com cards, badges, screenshots ou fragmentos de UI.

**Combinar:** elemento principal + movimentos lentos independentes + parallax de ponteiro.

**Guardrails:** limitar deslocamento; reduzir quantidade de layers e remover dependência de pointer em touch.

## Critérios de seleção

1. Definir a função da seção e o benefício esperado.
2. Escolher um padrão principal; adicionar um padrão secundário somente se ele reforçar o mesmo objetivo.
3. Conferir se a seção vizinha já usa dinâmica semelhante.
4. Definir fallback mobile e reduced motion antes da implementação.
5. Rejeitar o padrão se ele exigir complexidade desproporcional, conteúdo artificial ou scroll não convencional sem benefício claro.
