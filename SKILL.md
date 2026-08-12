---
name: frontend-animations
description: Analisa interfaces e adiciona animações apropriadas.
---

# Skill: Dynamic Landing Page Motion

Use this skill whenever the user asks to add, improve, modernize, refine, or create animations, motion, transitions, scroll effects, microinteractions, or interactive storytelling in a landing page, sales page, portfolio, product page, or marketing website.

The goal is not to simply add animation everywhere. The goal is to inspect the project, understand the visual hierarchy and conversion flow, and dynamically choose the most appropriate motion patterns for each section.

---

## Core objective

Analyze the existing project before changing anything.

Inspect the page structure, components, styling system, responsive behavior, design language, existing animations, dependencies, performance constraints, and the role of each section.

Then decide where motion actually improves:

* attention;
* hierarchy;
* storytelling;
* perceived quality;
* comprehension;
* interaction feedback;
* conversion flow.

Animations must feel intentional and integrated into the design.

Avoid generic "fade up every section" implementations unless a subtle reveal is genuinely the best option.

---

# 1. First inspect the project

Before implementing motion, inspect the relevant files.

Identify:

* framework;
* routing structure;
* page entry point;
* section components;
* shared UI components;
* CSS strategy;
* responsive breakpoints;
* existing animation libraries;
* current dependencies;
* image components;
* typography;
* sticky elements;
* overflow rules;
* section heights;
* existing transforms;
* existing scroll listeners;
* accessibility handling.

For a Next.js project, inspect at minimum when relevant:

```text
package.json

app/
pages/

page.tsx
layout.tsx

components/
components/sections/
components/ui/

globals.css
*.module.css
tailwind config, if present
```

Do not assume the project uses Framer Motion, Motion, GSAP, Lenis, or any other animation dependency.

Inspect first.

---

# 2. Understand the landing page as a narrative

Walk through the page in the same order the visitor experiences it.

For each section determine its role.

Possible roles include:

```text
attention
positioning
problem
agitation
authority
explanation
mechanism
benefits
features
process
social proof
case study
numbers
portfolio
comparison
objections
FAQ
offer
pricing
CTA
closing
```

The animation strategy should depend on the role.

A hero should not necessarily behave like an FAQ.

A case study should not necessarily behave like a benefits grid.

A CTA should not necessarily behave like a testimonial section.

---

# 3. Create an internal motion map

Before editing, mentally create a motion map for the page.

Think in terms of intensity:

```text
0 — static
1 — microinteraction
2 — subtle entrance
3 — scroll-responsive
4 — narrative interaction
5 — hero / wow moment
```

A good landing page usually should not have everything at level 4 or 5.

Prefer a rhythm similar to:

```text
strong opening
↓
calm reading
↓
visual interaction
↓
calm reading
↓
proof
↓
strong transition
↓
calm reading
↓
conversion
```

Reserve the most expressive effects for a few strategic moments.

---

# 4. Motion combinations library

Prefer combinations of compatible effects rather than isolated animations.

Choose dynamically according to the section.

## Combination A — Cinematic image

Use when:

* hero imagery is important;
* specialist portrait;
* product photography;
* strong lifestyle image;
* visual authority section.

Combine:

```text
mask reveal
+
image scale 1.04–1.10 → 1
+
very subtle parallax
```

Possible implementation:

```text
clip-path
overflow hidden
transform scale
scroll progress
translateY
```

Avoid excessive parallax.

---

## Combination B — Sticky storytelling

Use when:

* explaining a process;
* presenting methodology;
* telling a story;
* showing multiple stages;
* explaining a complex service.

Combine:

```text
sticky content
+
active text transition
+
media swap
+
progress state
```

Example:

```text
left:
sticky title / image

right:
scrolling steps
```

As each step becomes active:

```text
change image
change visual state
highlight text
update progress
```

---

## Combination C — Card stacking

Use for:

* benefits;
* pillars;
* process stages;
* differentiators;
* objections;
* principles.

Combine:

```text
sticky container
+
stacking cards
+
scale depth
+
small translate
```

Example behavior:

```text
card 1
↓
card 2 covers card 1

card 1 scale → 0.96
card 2 scale → 1
```

Keep the effect understandable on mobile.

---

## Combination D — Expanding media

Use for major transitions.

Combine:

```text
contained image
+
scroll-driven scale
+
border-radius reduction
+
section takeover
```

Example:

```text
width: 70%
border-radius: 32px

↓

width: 100vw
border-radius: 0
```

Useful when transitioning from:

```text
intro → story
case → proof
portfolio → CTA
```

---

## Combination E — Horizontal narrative

Use for:

* portfolio;
* cases;
* properties;
* product features;
* timeline;
* showcase.

Combine:

```text
sticky section
+
horizontal translation
+
scroll progress
```

Do not implement horizontal scrolling merely because cards exist.

There should be enough content to justify it.

---

## Combination F — Editorial text reveal

Use for:

* manifesto;
* positioning statement;
* strong argument;
* storytelling paragraph.

Combine:

```text
text scrub
+
word emphasis
+
opacity hierarchy
```

Example:

```text
inactive words: opacity .25
active words: opacity 1
```

The visitor's scroll progressively reveals the statement.

Do not use on long paragraphs.

---

## Combination G — Proof metrics

Use for:

```text
numbers
results
sales
clients
transactions
growth
years
```

Combine:

```text
counter
+
small stagger
+
supporting label reveal
```

Example:

```text
0 → 50+
0 → R$ 20M
0 → 120 projects
```

Only animate numbers when they communicate meaningful evidence.

---

## Combination H — Specialist / founder section

Combine:

```text
pinned portrait
+
scrolling biography
+
subtle portrait scale
+
dynamic crop
```

Optional:

```text
background text
signature
statistics
quote
```

Good for personal brands.

---

## Combination I — Interactive CTA

Use selectively.

Combine:

```text
magnetic hover
+
animated fill
+
arrow translation
+
tiny surrounding motion
```

Desktop may react to pointer position.

Mobile should use a simple press interaction.

Never make the CTA harder to click.

---

## Combination J — Section overlap

Use when transitioning between visually important sections.

Combine:

```text
sticky previous section
+
next section overlay
+
scale previous section
+
optional border-radius
```

Example:

```text
section A stays pinned

section B rises over it

section A:
scale .94
opacity .7
```

Use sparingly.

---

## Combination K — Velocity-responsive marquee

Use for:

```text
logos
keywords
categories
property names
clients
technologies
```

Combine:

```text
continuous marquee
+
scroll velocity modulation
```

The marquee can speed up slightly while scrolling and stabilize afterward.

Never make the text unreadable.

---

## Combination L — Before / after interaction

Use when demonstrating transformation.

Examples:

```text
website redesign
branding
performance optimization
old workflow → new workflow
before → after
```

Possible interaction:

```text
drag slider
scroll-controlled reveal
pointer reveal
```

---

## Combination M — Floating composition

Good for hero and showcase sections.

Combine:

```text
main element
+
slow independent floating elements
+
mouse parallax
```

Possible elements:

```text
cards
labels
screenshots
badges
UI fragments
```

Maximum displacement should remain small.

---

## Combination N — Sequential construction

Use when explaining systems.

Instead of revealing the whole section at once:

```text
title
↓
line
↓
card
↓
connection
↓
next card
```

Useful for:

```text
process diagrams
systems
architecture
workflow
funnel
```

---

# 5. Select effects based on section type

Use this as guidance, not as a rigid mapping.

## Hero

Prefer:

```text
image scale
mask reveal
text stagger
micro parallax
floating composition
pointer reaction
```

Avoid:

```text
long animation delays
complex scroll interaction before the first CTA
```

The hero must become usable immediately.

---

## Social proof

Prefer:

```text
counter
marquee
testimonial carousel
small stagger
```

Avoid making testimonials difficult to read.

---

## Benefits

Potential patterns:

```text
card stacking
hover depth
sticky explanation
progressive grid reveal
```

---

## Process

Potential patterns:

```text
sticky storytelling
timeline progress
active step
media swapping
horizontal narrative
```

---

## Case study

Potential patterns:

```text
image expansion
before/after
sticky mockup
metric count
scroll-controlled comparison
```

---

## FAQ

Keep simple.

Possible:

```text
accordion height animation
icon rotation
subtle opacity
```

Do not turn FAQ into a scroll experience.

---

## CTA

Possible:

```text
magnetic button
background transition
text emphasis
subtle glow
```

The CTA must remain obvious and accessible.

---

# 6. Avoid repetition

Do not apply the same animation formula to every section.

Bad:

```text
section 1 fade-up
section 2 fade-up
section 3 fade-up
section 4 fade-up
section 5 fade-up
```

Better:

```text
hero:
cinematic reveal

authority:
subtle static layout

process:
sticky storytelling

benefits:
stacking cards

proof:
metrics + stagger

case:
expanding media

FAQ:
simple accordion

CTA:
minimal interactive treatment
```

---

# 7. Motion intensity

Prefer these rough ranges.

## Microinteraction

```text
duration:
120–250ms
```

Examples:

```text
hover
button press
arrow movement
border
color transition
```

---

## UI transition

```text
duration:
250–500ms
```

Examples:

```text
accordion
tabs
cards
modal
state switch
```

---

## Editorial animation

```text
duration:
500–900ms
```

Examples:

```text
mask reveal
large image reveal
headline entrance
```

---

## Scroll-controlled animations

Prefer progress-based motion rather than fixed durations.

Use:

```text
scroll progress
intersection
scrubbing
```

---

# 8. Easing

Avoid using the same default ease for everything.

For premium entrances prefer curves close to:

```css
cubic-bezier(0.22, 1, 0.36, 1)
```

For fast UI interaction:

```css
cubic-bezier(0.4, 0, 0.2, 1)
```

For expressive movement:

```css
cubic-bezier(0.16, 1, 0.3, 1)
```

Avoid heavy bouncing unless the design language clearly supports it.

---

# 9. Scroll implementation strategy

Use the least complex tool capable of achieving the intended effect.

Preference order:

```text
CSS
↓
IntersectionObserver
↓
existing animation dependency
↓
Motion / Framer Motion
↓
GSAP
```

Do not install GSAP for a simple opacity animation.

Do not create dozens of manual scroll listeners.

---

# 10. If Motion / Framer Motion already exists

Prefer reusable abstractions.

Examples:

```tsx
useScroll()
useTransform()
useSpring()
motion.div
AnimatePresence
```

Avoid duplicating scroll logic across components.

Create reusable hooks when justified.

Examples:

```text
useScrollProgress
useParallax
useReducedMotion
```

---

# 11. If GSAP already exists

Use GSAP when appropriate for:

```text
complex timelines
ScrollTrigger
pinning
scrubbing
horizontal scroll
multi-stage storytelling
```

Prefer:

```text
gsap.context()
```

Always clean up animations.

Example structure:

```tsx
useLayoutEffect(() => {
  const ctx = gsap.context(() => {
    // animation
  }, rootRef)

  return () => ctx.revert()
}, [])
```

---

# 12. Avoid layout thrashing

Do not repeatedly perform:

```text
getBoundingClientRect()
style write
getBoundingClientRect()
style write
```

inside high-frequency scroll events.

Prefer:

```text
requestAnimationFrame
transform
opacity
IntersectionObserver
animation libraries
```

---

# 13. Animate cheap properties

Prefer:

```css
transform
opacity
filter
clip-path
```

Use caution with:

```css
width
height
top
left
margin
padding
```

Do not animate expensive layout properties continuously during scroll unless necessary.

---

# 14. Mobile behavior

Every animation must be evaluated independently on mobile.

Do not blindly reuse desktop interactions.

On mobile:

```text
reduce parallax
reduce travel distance
avoid excessive pinning
avoid giant sticky sections
avoid pointer-dependent interactions
simplify horizontal experiences
```

A desktop animation may become a simple transform or reveal on mobile.

---

# 15. prefers-reduced-motion

Always respect:

```css
@media (prefers-reduced-motion: reduce)
```

Or equivalent library handling.

When reduced motion is enabled:

```text
disable parallax
disable scrubbing
disable floating
disable unnecessary transforms
remove long transitions
```

Content must remain fully accessible.

---

# 16. Conversion comes first

Never sacrifice conversion for visual novelty.

Do not:

```text
hide CTA for several seconds
make users wait for text
lock normal page scrolling unnecessarily
create scroll traps
make sections extremely tall merely for animation
move buttons away from the pointer
animate essential information too aggressively
```

Animation must improve the sales experience.

---

# 17. Preserve the existing design system

Before introducing new effects, understand:

```text
border radius
spacing
colors
typography
shadows
image style
card style
section rhythm
```

Motion should feel like part of the same visual language.

Do not introduce a completely different visual personality through animation.

---

# 18. Prefer visual continuity

Look for opportunities where one element can visually lead into another.

Examples:

```text
hero image
↓
becomes section image

card
↓
expands into case study

headline keyword
↓
becomes next section heading

line
↓
continues into process timeline
```

These transitions are often more sophisticated than arbitrary effects.

---

# 19. Reuse motion primitives

When multiple subtle animations share behavior, create reusable primitives.

Possible components:

```text
Reveal
MaskReveal
ParallaxMedia
AnimatedCounter
StickyStory
StackingCards
MagneticButton
TextScrub
Marquee
SectionTransition
```

But do not over-engineer.

Only create abstractions that actually reduce repetition.

---

# 20. Motion tokens

If the project contains many animations, centralize common motion values.

Example:

```ts
export const motionTokens = {
  duration: {
    fast: 0.2,
    normal: 0.45,
    slow: 0.8,
  },

  distance: {
    small: 8,
    medium: 24,
    large: 48,
  },

  ease: {
    standard: [0.4, 0, 0.2, 1],
    out: [0.22, 1, 0.36, 1],
    expressive: [0.16, 1, 0.3, 1],
  },
}
```

Adapt this to the technologies already used by the project.

---

# 21. Do not animate everything immediately

After analyzing the page, prioritize.

Use approximately:

```text
2–3 signature interactions
3–6 secondary interactions
microinteractions where useful
```

The exact number depends on page length.

The goal is rhythm, not quantity.

---

# 22. Preserve performance

After implementation, inspect for:

```text
unnecessary client components
huge JS bundle increases
duplicate animation libraries
unbounded requestAnimationFrame loops
multiple scroll listeners
excessive GPU layers
large filter blur animations
layout shift
hydration issues
```

Do not make an entire Next.js page `"use client"` only because one section needs animation.

Keep client boundaries as small as possible.

---

# 23. Images

For animated images:

```text
preserve aspect ratio
avoid layout shift
keep image optimization
keep responsive sizes
use overflow hidden when scaling
```

For Next.js Image, do not break:

```tsx
<Image />
```

optimization unnecessarily.

---

# 24. Sticky section safety

Before adding sticky or pinned effects inspect ancestor containers.

Look for:

```css
overflow: hidden;
overflow: auto;
transform: ...;
contain: ...;
```

These can change sticky behavior.

Fix architecture instead of stacking hacks.

---

# 25. Scroll experience

The page must remain understandable when scrolling quickly.

A user who aggressively scrolls should still be able to understand:

```text
where they are;
what the section means;
where the CTA is;
what happened visually.
```

Never require perfect slow scrolling to understand the page.

---

# 26. Dynamic decision framework

For each section ask:

### Does the section need attention?

If no:

```text
keep mostly static.
```

### Does the section explain progression?

Consider:

```text
sticky storytelling
progress
timeline
stacking
```

### Is the image the primary visual asset?

Consider:

```text
mask
scale
parallax
expansion
```

### Does the section contain measurable proof?

Consider:

```text
counter
stagger
progress
```

### Is the section a transition in the story?

Consider:

```text
overlap
background morph
image takeover
sticky transition
```

### Does the section contain multiple examples?

Consider:

```text
horizontal narrative
carousel
stacking
```

### Is it primarily reading?

Prefer minimal motion.

---

# 27. Automatic audit procedure

Whenever this skill is invoked, follow this process.

## Step 1

Inspect the full relevant page.

## Step 2

List all major sections internally.

## Step 3

Determine the role of each section.

## Step 4

Inspect existing animation infrastructure.

## Step 5

Choose the sections that benefit from motion.

## Step 6

Assign an animation intensity.

## Step 7

Select a combination from the motion library.

## Step 8

Check whether neighboring sections use overly similar effects.

## Step 9

Implement the smallest maintainable solution.

## Step 10

Evaluate desktop and mobile behavior.

## Step 11

Add reduced-motion handling.

## Step 12

Check for performance or layout regressions.

---

# 28. Example motion architecture

For a sales page:

```text
HERO
level 4
mask reveal + image scale + headline stagger

AUTHORITY
level 1
small metric animation

PROBLEM
level 2
editorial text emphasis

METHOD
level 4
sticky storytelling

BENEFITS
level 3
stacking cards

PROOF
level 2
counter + testimonial stagger

CASE STUDY
level 5
expanding media transition

FAQ
level 1
accordion transition only

FINAL CTA
level 3
background emphasis + button interaction
```

This is only an example.

Always adapt to the actual project.

---

# 29. Quality bar

The final result should feel:

```text
intentional
premium
controlled
responsive
fast
cohesive
clear
```

Not:

```text
overanimated
template-like
random
flashy
gimmicky
slow
```

Think more like a carefully art-directed product site than a collection of animation demos.

---

# 30. Final rule

Never ask:

> "Which animations do you want me to add?"

when the user has explicitly asked you to analyze and improve the page dynamically.

Instead:

```text
inspect
reason
choose
implement
validate
```

Use the content, layout, visual hierarchy, business purpose, and existing implementation to make the decision.

When uncertain between two effects, choose the simpler one.

When an effect creates visual novelty but does not improve hierarchy, storytelling, feedback, or conversion, do not add it.
