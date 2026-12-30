---
name: shopify-design
description: Build and improve the Petly Express Shopify theme (Drive, Online Store 2.0) with Liquid, CSS and JavaScript — responsive layout, performance, accessibility, sections/blocks, visual consistency. Use when the user asks to change the store's look, fix layout or mobile issues, build or edit sections, improve speed, or review theme code.
---

# Shopify Theme Design & Development (Petly Express)

Objetivo: loja limpa, rápida, confiável e consistente — sem efeitos que pesem ou distraiam.

## Regras obrigatórias
1. **Nunca edite o tema publicado (MAIN).** Trabalhe no tema não publicado "Drive - Reformulado (rascunho)" ou numa cópia nova.
2. **Backup antes de mexer:** confirme que existe um tema de backup recente; se não existir, peça para o usuário duplicar o tema (Online Store → Themes → … → Duplicate) antes.
3. **Nunca publique** (`theme_publish`) sem o usuário dizer explicitamente "pode publicar".
4. **Leia antes de editar:** abra o arquivo inteiro, entenda schema, blocks e settings usados. Não remova funcionalidade sem justificar.
5. Prefira mudar **settings e JSON templates** pelo editor/settings antes de mexer em Liquid. Mudanças de código mínimas e localizadas.
6. Não instale apps nem bibliotecas externas sem autorização. Nada de jQuery/sliders pesados se o tema já resolve.
7. Se o conector não tiver permissão de tema, diga isso e pare — não contorne.

## Ferramentas
- Conector Shopify: `theme_bash` (ler/editar arquivos do tema escolhido), `theme_screenshot` (desktop 1440 / mobile 390), `theme_commit` (salva no tema escolhido; não publica).
- Antes de usar ferramentas de tema do conector, leia a skill de edição de tema que ele fornece (`/skills/editing-themes/SKILL.md`).
- Alternativa local (se o usuário rodar na máquina dele): Shopify CLI — `shopify theme pull`, `shopify theme dev`, `shopify theme check`, `shopify theme push --unpublished`. Docs: https://shopify.dev/docs/storefronts/themes/tools/cli

## Fluxo
1. Listar temas (GraphQL `themes`) e confirmar IDs: qual é MAIN, qual é rascunho.
2. Screenshot **antes** (desktop + mobile) das páginas afetadas.
3. Ler arquivos relevantes (`layout/theme.liquid`, `sections/*`, `snippets/*`, `templates/*.json`, `config/settings_schema.json`, `assets/*`).
4. Implementar no tema rascunho.
5. Validar:
   - Screenshot **depois** desktop e mobile; comparar.
   - Sem erros Liquid visíveis; layout sem rolagem horizontal em 390px.
   - Se possível, `shopify theme check` (lint oficial) e Lighthouse/PageSpeed no preview.
6. Relatar: arquivos alterados (com diff resumido), antes/depois, riscos, e pedir autorização para publicar.

## Padrões de código
- **Imagens:** `{{ image | image_url: width: 1200 | image_tag: widths: '400, 800, 1200', sizes: '(min-width: 990px) 50vw, 100vw', loading: 'lazy', alt: image.alt }}`; a imagem principal acima da dobra **sem** lazy (e com `fetchpriority: 'high'` quando suportado). Docs: https://shopify.dev/docs/api/liquid/filters/image_tag
- **CSS:** usar variáveis do tema; nada de `!important` em cascata; mobile-first; evitar fontes externas extras (usar `font_face`/fontes do tema).
- **JS:** `defer`, sem bloquear renderização, sem polling, Web Components/padrão do tema Drive se houver. Evitar scripts de terceiros no `<head>`.
- **Sections/Blocks (OS 2.0):** novos componentes como section com `{% schema %}` configurável, em vez de HTML fixo em template. Docs: https://shopify.dev/docs/storefronts/themes/architecture/sections
- **Acessibilidade:** contraste ≥ 4.5:1, foco visível, `aria-label` em botões só com ícone, hierarquia H1→H2 correta, alvos de toque ≥ 24×24 px (WCAG 2.2 AA).
- **Animações:** mínimas, respeitar `prefers-reduced-motion`.

## Metas de performance (Core Web Vitals, percentil 75)
LCP ≤ 2,5 s · INP ≤ 200 ms · CLS ≤ 0,1 — fonte: https://web.dev/articles/vitals
Não afirme que a meta foi atingida sem medir (PageSpeed Insights / CrUX). Dados de laboratório ≠ dados de campo.

## Identidade visual
- Manter consistência com a identidade existente (cores/fontes do `settings_data.json`). Não redesenhar marca sem pedido.
- Evitar aparência de "loja genérica de dropshipping": sem banners piscando, sem selos falsos, sem excesso de badges.

## Fontes oficiais
- Liquid reference: https://shopify.dev/docs/api/liquid
- Theme architecture: https://shopify.dev/docs/storefronts/themes/architecture
- Theme performance: https://shopify.dev/docs/storefronts/themes/best-practices/performance
- Accessibility best practices: https://shopify.dev/docs/storefronts/themes/best-practices/accessibility
- Theme Check: https://shopify.dev/docs/storefronts/themes/tools/theme-check
