# Checks de qualidade

Ler antes de concluir uma implementação. Usar como checklist proporcional ao risco e à complexidade da mudança.

## Sumário

- [Responsividade](#responsividade)
- [Movimento reduzido e acessibilidade](#movimento-reduzido-e-acessibilidade)
- [Conversão e usabilidade](#conversão-e-usabilidade)
- [Performance e estabilidade](#performance-e-estabilidade)
- [Matriz de validação](#matriz-de-validação)
- [Critério de conclusão](#critério-de-conclusão)

## Responsividade

Avaliar cada animação separadamente em mobile; não apenas reduzir sua escala globalmente.

- Reduzir parallax e distância percorrida.
- Evitar pinning longo e seções sticky gigantes.
- Converter narrativas horizontais em carrossel acessível, snap simples ou fluxo vertical quando apropriado.
- Substituir pointer parallax e hover por estados de press ou apresentação estática completa.
- Verificar landscape, conteúdo dinâmico, textos maiores e barras móveis do navegador.
- Confirmar que elementos transformados não criam overflow horizontal.

## Movimento reduzido e acessibilidade

Respeitar `prefers-reduced-motion` via CSS ou API da biblioteca:

```css
@media (prefers-reduced-motion: reduce) {
  /* remover parallax, scrub, floating e transições longas */
}
```

Com movimento reduzido:

- exibir imediatamente todo conteúdo essencial;
- remover parallax, scrubbing, floating e autoplay desnecessário;
- trocar grandes deslocamentos por mudança instantânea ou fade curto quando adequado;
- manter ordem de foco, semântica e ações intactas.

Além disso:

- não depender apenas de movimento ou cor para comunicar estado;
- manter foco visível e hit targets estáveis;
- tornar sliders/carousels operáveis por teclado e touch;
- pausar ou controlar movimento contínuo quando ele puder distrair;
- impedir que transforms alterem a ordem visual de forma conflitante com DOM e leitura por teclado.

## Conversão e usabilidade

Não sacrificar o fluxo comercial por novidade visual:

- CTAs e conteúdo principal devem ficar disponíveis rapidamente.
- A animação não deve atrasar texto, mover botões para longe do pointer ou exigir interação para revelar informação crítica.
- Não bloquear scroll normal nem criar scroll traps.
- Não aumentar artificialmente a página apenas para sustentar um efeito.
- FAQ, depoimentos, preços e objeções devem permanecer fáceis de ler e comparar.
- Ao rolar rapidamente, o usuário ainda deve entender onde está, qual é a mensagem e como agir.

## Performance e estabilidade

Inspecionar:

- aumento de bundle e dependências duplicadas;
- client components desnecessariamente amplos;
- loops `requestAnimationFrame` sem limite ou cleanup;
- observers, timers e scroll listeners duplicados;
- excesso de layers promovidas à GPU;
- blur/filter grande e contínuo;
- layout thrashing e animação de propriedades de layout;
- layout shift de imagens ou fontes;
- hydration mismatch e erros na navegação client-side;
- triggers que permanecem ativos após desmontagem.

Preferir métricas reais do projeto quando ferramentas de profiling estiverem disponíveis. Não declarar melhoria de performance sem medição.

## Matriz de validação

Testar os estados relevantes:

| Dimensão | Cobertura mínima |
| --- | --- |
| Viewport | desktop e mobile; tablet quando o layout muda |
| Preferência | motion normal e `prefers-reduced-motion: reduce` |
| Entrada | mouse, teclado e touch conforme a interação |
| Scroll | lento, rápido, reverso e salto por âncora quando aplicável |
| Ciclo de vida | carregamento inicial, resize e navegação client-side |
| Conteúdo | texto real, imagens carregadas e estados expansíveis |

Executar os comandos já definidos pelo repositório, priorizando lint, typecheck, testes e build conforme o risco. Não inventar que uma verificação passou; registrar limitações quando não puder executá-la.

Inspecionar visualmente:

1. estado inicial antes do gatilho;
2. progressão intermediária;
3. estado final;
4. retorno/reversão quando suportado;
5. fallback sem movimento.

## Critério de conclusão

Concluir somente quando:

- o efeito tem função perceptível e combina com o design;
- conteúdo e CTA continuam claros;
- mobile e reduced motion têm comportamento definido;
- não há regressão conhecida de layout, scroll ou interação;
- listeners, timelines e observers têm cleanup;
- verificações relevantes foram executadas ou suas limitações foram relatadas.
