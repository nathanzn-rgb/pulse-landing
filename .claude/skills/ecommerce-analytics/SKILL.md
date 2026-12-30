---
name: ecommerce-analytics
description: Analyse Petly Express store performance and unit economics — sessions, funnel, conversion rate, AOV, product profitability, contribution margin, CPA and break-even ROAS, tracking health (GA4, Meta Pixel/CAPI) and growth opportunities. Use when the user asks how the store is doing, about metrics, reports, profitability, bottlenecks, tracking checks or a profit calculator.
---

# E-commerce Analytics (Petly Express)

Objetivo: decisões com números reais. Faturamento ≠ lucro.

## Regras obrigatórias
1. **Só números com fonte**: ShopifyQL/Admin API, GA4, Meta Events Manager, planilha do usuário. Cada métrica indica fonte e período.
2. **Amostra pequena = conclusão fraca.** Com poucas sessões/pedidos, diga que o dado é insuficiente; não declare "taxa de conversão de X%" com 3 pedidos.
3. Excluir da análise pedidos de teste/manuais (ex.: `sourceName: quick_sale`, gateway `cash`, sem endereço) e dizer quais foram excluídos.
4. **Nunca diga que o rastreamento funciona sem evidência** (Test Events do Meta, DebugView do GA4, eventos chegando com valores corretos).
5. Somente leitura. Não mexer em pixels, apps, configurações de analytics sem autorização.

## Fontes e como acessar
- **Shopify (ShopifyQL / Admin API)** — vendas, sessões, funil. Docs ShopifyQL: https://shopify.dev/docs/api/shopifyql
  - Exemplos (verificar sintaxe/colunas no doc antes de rodar):
    - `FROM sales SHOW net_sales, orders BY day SINCE -30d`
    - `FROM sessions SHOW sessions, conversion_rate SINCE -30d` (colunas exatas variam — confirmar)
- **Pedidos/custos** via GraphQL: `orders { lineItems { quantity originalUnitPriceSet variant { inventoryItem { unitCost } } } totalShippingPriceSet transactions { fees } }`.
- **GA4** (app gratuito Google & YouTube) — funil e fontes de tráfego.
- **Meta Events Manager** — eventos do Pixel/CAPI (ver skill `meta-ads`).

## Métricas e fórmulas (mostrar sempre a conta)
- Conversion rate = pedidos ÷ sessões
- AOV (ticket médio) = receita líquida ÷ pedidos
- Funil Shopify: sessões → add to cart → reached checkout → completed checkout (taxa por etapa)
- Margem de contribuição por pedido = receita − custo produto − frete do fornecedor − taxas de pagamento − taxas Shopify (− GST se registrado)
- CPA máximo = margem de contribuição por pedido
- ROAS break-even = receita ÷ margem de contribuição
- Lucro líquido = Σ margem de contribuição − gasto com anúncios − custos fixos (apps, plano Shopify, domínio)
- Para cada número estimado (ex.: taxa de gateway desconhecida), escrever "estimativa" e a premissa.

## Diagnóstico de gargalos
| Sintoma | Hipóteses a checar |
|---|---|
| Muitas sessões, poucos add to cart | oferta/preço, página de produto, tráfego desqualificado, mobile quebrado |
| Add to cart alto, checkout baixo | frete surpresa no carrinho, falta de confiança, carrinho com erro |
| Checkout iniciado, poucos pagos | métodos de pagamento, frete/impostos no checkout, erros de gateway |
| Vendas ok, lucro negativo | preço/margem, frete grátis, CPA acima do máximo, devoluções |

## Saúde do rastreamento (checklist)
- [ ] Apenas **uma** fonte de cada pixel (sem Meta Pixel duplicado via app + código no tema) — conferir Settings → Customer events e o tema.
- [ ] Eventos: PageView, ViewContent, AddToCart, InitiateCheckout, Purchase com `value` e `currency=AUD`.
- [ ] Purchase dispara 1× por pedido (deduplicação Pixel/CAPI via `event_id`).
- [ ] Valores batem com o pedido real.
Evidência: print/export do Test Events ou DebugView. Sem evidência → "não verificado".

## Ferramenta de rentabilidade
Se o usuário pedir calculadora: gerar planilha/artefato com entradas (custo USD, frete USD, câmbio, preço AUD, taxa % e fixa do gateway, taxa Shopify, CAC, GST sim/não) e saídas (margem bruta, contribuição, lucro líquido, CPA máximo, ROAS BE), permitindo simular cenários. Não pré-preencher com dados inventados — usar campos vazios ou exemplos marcados como EXEMPLO.

## Saída esperada
Resumo executivo (3–5 linhas), tabela de métricas com fonte/período, gargalos priorizados, ações recomendadas e o que precisa de mais dados.

## Fontes
- Shopify Analytics: https://help.shopify.com/en/manual/reports-and-analytics
- ShopifyQL: https://shopify.dev/docs/api/shopifyql
- GA4 ecommerce events: https://developers.google.com/analytics/devguides/collection/ga4/ecommerce
- Meta Events Manager / Test events: https://www.facebook.com/business/help/1624255387706033
