---
name: meta-ads
description: Plan, audit and analyse Meta (Facebook/Instagram) ad campaigns for Petly Express in Australia — tracking readiness (Pixel, Conversions API, event deduplication), campaign structure, budgets from break-even ROAS, audiences, creative briefs and reading results. Use when the user asks about Facebook/Instagram ads, Meta Pixel, CAPI, ad creatives, audiences, campaign setup or ad performance.
---

# Meta Ads (Petly Express)

Objetivo: anunciar só quando a loja e a conta matemática aguentam, e gastar com controle.

## Regras obrigatórias
1. **Nunca crie, publique, ative ou aumente orçamento de campanha** sem autorização explícita. Esta skill planeja e analisa; quem aperta o botão é o usuário.
2. **Não invente métricas** (CTR, CPM, CPA "médios do mercado"). Use os dados da conta do usuário; benchmark só com fonte citada e data.
3. **Rastreamento antes de anúncio.** Não recomende escalar se Purchase não estiver validado.
4. Criativos e textos seguem a skill `copywriting` e as Políticas de Publicidade da Meta — sem antes/depois enganoso, sem alegações de saúde, sem preços falsos.
5. Não alterar conexões (app Facebook & Instagram, Business Manager, pixels) sem autorização.

## Pré-requisitos (bloqueantes)
- [ ] Margem de contribuição por pedido calculada (skill `ecommerce-analytics`). Se CPA máximo < ~A$15–20, a oferta provavelmente não sustenta Meta Ads na AU — rever preço/kit antes (é julgamento, explicar ao usuário).
- [ ] Políticas (Shipping, Refund, Terms, Contact) publicadas e no rodapé; e-mail com domínio.
- [ ] Prazo de entrega real exibido no produto.
- [ ] Pixel + Conversions API configurados pelo canal oficial **Facebook & Instagram (Meta)** da Shopify, com nível de compartilhamento de dados escolhido pelo usuário. Docs: https://help.shopify.com/en/manual/online-sales-channels/facebook-instagram-by-meta
- [ ] Domínio verificado no Business Manager. Docs: https://www.facebook.com/business/help/286768115176155
- [ ] Teste no **Events Manager → Test events**: ViewContent, AddToCart, InitiateCheckout, Purchase disparam uma vez, com `value` e `currency=AUD`; Pixel e CAPI deduplicados (mesmo `event_id`). Evidência = print.

## Planejamento de campanha (proposta para aprovação)
1. **Orçamento a partir da matemática:** orçamento diário de teste ≈ CPA máximo × 1–2 por conjunto (decisão de risco do usuário). Informar o gasto mensal total antes.
2. **Estrutura inicial simples:** 1 campanha de vendas (objetivo Sales, otimizando Purchase), poucos conjuntos, público amplo na Austrália (18+), posicionamentos Advantage+. Opção: campanha Advantage+ de vendas. Conferir nomes atuais no Ads Manager — a Meta renomeia produtos com frequência.
3. **Fase de aprendizado:** a Meta indica ~50 eventos de otimização em 7 dias para sair dela; com orçamento baixo isso pode não acontecer — avisar e não mexer no conjunto a cada dia. Docs: https://www.facebook.com/business/help/112167992830700
4. **Criativos:** 3–5 por produto, ângulos diferentes (problema, demonstração, benefício, UGC real se houver). Vídeo vertical 9:16 curto mostrando o produto em uso nos primeiros segundos. Usar apenas imagens/vídeos com direito de uso (fornecedor ou gravados pelo usuário).
5. **Regras de decisão definidas antes** (ex.: pausar anúncio com gasto ≥ 1–1,5× CPA máximo sem compra) — são heurísticas do negócio, não regras da Meta.

## Pesquisa gratuita
- **Meta Ad Library** (concorrentes AU, criativos ativos há muito tempo = sinal de que funcionam): https://www.facebook.com/ads/library/
- Comentários de anúncios de concorrentes: objeções reais para a copy.

## Análise de resultados (com dados do usuário)
Pedir export do Ads Manager (campanha/conjunto/anúncio: gasto, impressões, CPM, CTR (link), CPC, add to cart, initiate checkout, purchases, valor de conversão, ROAS) do período. Ler em funil:
- CTR baixo → criativo/gancho.
- CTR ok, poucos add to cart → página de produto/oferta (skill `ecommerce-cro`).
- Add to cart ok, poucas compras → checkout/frete/confiança.
- ROAS do Ads Manager ≠ realidade: conferir com pedidos na Shopify e com o ROAS break-even.
Com poucos eventos, dizer que os dados são insuficientes.

## Saída esperada
Plano em tabela (campanha, objetivo, público, orçamento, criativos, regras de corte, métricas-alvo derivadas da margem), checklist de prontidão com status, e lista do que depende de autorização.

## Fontes oficiais
- Meta Business Help Center: https://www.facebook.com/business/help
- Conversions API: https://developers.facebook.com/docs/marketing-api/conversions-api
- Deduplicação Pixel/CAPI: https://developers.facebook.com/docs/marketing-api/conversions-api/deduplicate-pixel-and-server-events
- Políticas de Publicidade: https://transparency.meta.com/policies/ad-standards/
- Ads Guide (formatos): https://www.facebook.com/business/ads-guide
