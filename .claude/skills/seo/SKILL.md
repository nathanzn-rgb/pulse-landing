---
name: seo
description: Technical and on-page SEO for the Petly Express Shopify store — meta titles and descriptions, URLs/handles, redirects, headings, image alt text, structured data, sitemap and indexing, collection content and Google Merchant Center readiness for Australia. Use when the user asks about SEO, Google rankings, Google Shopping, meta tags, alt text, structured data, indexing or search visibility.
---

# SEO (Petly Express)

Objetivo: o Google entender e confiar na loja; produtos elegíveis para resultados ricos e listagens gratuitas do Google Shopping na Austrália.

## Regras obrigatórias
1. **Leia o estado atual primeiro** (GraphQL: `products { seo { title description } handle media { alt } }`, `collections`, `pages`, `urlRedirects`, `shop.shopPolicies`).
2. **Mudar um handle (URL) quebra links**: só com autorização e sempre criando redirect 301 (`urlRedirectCreate`) do antigo para o novo. Confirme que o redirect funciona.
3. Alterações em massa (mais de 1 produto, ou produtos que o usuário não citou): listar o que vai mudar e esperar o "sim".
4. Não prometa posição no Google nem prazos de indexação. Não invente volume de busca — se citar, diga a ferramenta/fonte.
5. Não instalar apps de SEO pagos; o Shopify já gera sitemap, canonical e robots.txt.

## Checklist técnico
- **Sitemap:** `https://petlyexpress.store/sitemap.xml` (gerado automaticamente). Enviar no Google Search Console (gratuito) — o usuário precisa verificar o domínio. Docs: https://support.google.com/webmasters/answer/9008080
- **robots.txt:** padrão do Shopify; só editar via `robots.txt.liquid` com motivo claro. Docs: https://shopify.dev/docs/storefronts/themes/seo/robots-txt
- **Canonical:** garantido pelo tema (`{{ canonical_url }}` no `theme.liquid`) — verificar.
- **Domínio principal único** com HTTPS; `.myshopify.com` redireciona.
- **Senha da loja desativada** (loja com senha não é indexada).
- **Idioma:** `<html lang="en">` e conteúdo todo em inglês (menus em português = problema).
- **Headings:** um H1 por página (título do produto/coleção); H2/H3 em ordem.
- **Dados estruturados:** Product com `offers` (price, priceCurrency AUD, availability), e quando aplicável `shippingDetails` e `hasMerchantReturnPolicy`. Verificar o que o tema Drive já emite antes de adicionar (evitar duplicado). Validar no Rich Results Test. Docs: https://developers.google.com/search/docs/appearance/structured-data/product
- **Velocidade/Core Web Vitals:** ver skill `shopify-design`.
- **Páginas fracas:** produtos de teste/rascunho não aparecem; páginas vazias (blog sem posts) — remover do menu ou preencher.

## On-page (por produto/coleção)
- **Meta title:** palavra-chave principal + tipo + marca. Orientação prática ~50–60 caracteres (o Google trunca por largura, não há limite oficial). Ex.: "Silicone Lick Mat for Dogs | Petly Express".
- **Meta description:** resumo honesto com benefício + entrega na AU, ~140–160 caracteres (orientação prática). O Google pode reescrever. Docs: https://developers.google.com/search/docs/appearance/snippet
- **Handle:** curto, minúsculo, com hífens, sem palavras de fornecedor ("manufacturers-stock-…").
- **Alt text:** descreve a imagem de verdade ("Grey dog lying on a blue cooling mat"), não hash nem lista de palavras-chave. Docs: https://developers.google.com/search/docs/appearance/google-images
- **Descrição única**: não copiar a ficha do fornecedor (conteúdo duplicado em milhares de lojas).
- **Links internos:** produto ↔ coleção ↔ produtos relacionados.

## Google Merchant Center (listagens gratuitas AU)
Requisitos que costumam reprovar lojas de dropshipping: políticas de Shipping e Refund publicadas, contato visível, preço e disponibilidade iguais no site e no feed, checkout funcional, sem imagens com marca d'água/promo. Integração gratuita via app oficial **Google & YouTube** da Shopify (só instalar com autorização). Docs: https://support.google.com/merchants/answer/6149970

## Mutações úteis (Admin GraphQL — só após aprovação)
- `productUpdate(product: { id, seo: { title, description } })`
- Alt de mídia: `productUpdateMedia` / `fileUpdate` (conferir o nome atual no schema antes)
- `collectionUpdate(input: { id, seo: {…}, descriptionHtml })`
- `urlRedirectCreate(urlRedirect: { path, target })`
Sempre consultar o schema (graphql_schema) antes de escrever a mutação; campos mudam entre versões.

## Saída esperada
Tabela "antes → depois" por item, lista do que precisa de autorização, e validações feitas (com link/print), sem afirmar resultado de ranking.

## Fontes oficiais
- Google Search Central: https://developers.google.com/search/docs
- Shopify SEO (Help Center): https://help.shopify.com/en/manual/promoting-marketing/seo
- Shopify SEO para temas: https://shopify.dev/docs/storefronts/themes/seo
