---
name: ecommerce-cro
description: Conversion rate optimisation for the Petly Express Shopify store — audit and improve product pages, collection pages, cart, checkout settings, trust signals, mobile UX and friction points. Use when the user asks why the store isn't converting, wants a CRO audit, page review, checkout/cart improvements, trust elements, or UX fixes.
---

# E-commerce CRO (Petly Express)

Objetivo: aumentar a taxa de conversão e o ticket médio **sem truques enganosos**, com base em evidência.

## Contexto da loja (verificar de novo antes de usar — pode ter mudado)
- Shopify plano Basic, tema Drive (MAIN). Cópia de trabalho: tema "Drive - Reformulado (rascunho)". Backup: "BACKUP - Drive original (2026-11-09)".
- Mercado: Austrália, AUD, idioma `en` (usar inglês australiano). Dropshipping via CJ.
- Auditoria anterior: `audit/FASE-1-auditoria-petly-express.md`.

## Regras obrigatórias
1. **Analise antes de mudar.** Leia dados reais (Admin API via ferramentas Shopify, arquivos do tema, screenshots) antes de propor qualquer coisa.
2. **Nunca edite o tema MAIN.** Trabalhe só no tema não publicado. Nunca chame `theme_publish` sem autorização explícita do usuário naquela conversa.
3. **Nada de manipulação:** sem contadores falsos, "só restam 2", descontos fictícios (preço "de" inventado), avaliações inventadas, pop-ups agressivos. Isso também viola a Australian Consumer Law (ACCC).
4. **Não invente números.** Benchmarks de conversão variam muito por nicho/tráfego. Se citar um, cite a fonte. Se não há dados da loja, diga "sem dados suficientes".
5. Não altere configurações de pagamento, checkout, frete ou apps sem autorização.
6. Não mexa nas conexões (MCP, conectores, apps).

## Fluxo de trabalho
1. **Coletar estado atual**
   - Produtos/coleções/páginas/menus/políticas via GraphQL (somente leitura).
   - Tema: ler `templates/product.json`, `sections/main-product*.liquid`, `sections/header*.liquid`, `snippets/*cart*`, `config/settings_data.json` no tema não publicado.
   - Screenshots desktop e mobile (390px) das páginas: `/`, uma coleção, um produto, `/cart`.
   - Se não tiver acesso a algo, registre como **NÃO VERIFICADO**.
2. **Checklist de diagnóstico** (marcar ✅ / ❌ / não verificado):
   - **Acima da dobra no mobile (produto):** imagem principal, título, preço em AUD, seletor de variante, botão Add to cart visível sem rolar.
   - **Clareza da oferta:** o que é, para quem, benefício principal em 1 linha.
   - **Entrega:** prazo realista e custo exibidos na página de produto *antes* do checkout. Ex.: "Delivered in X–Y business days across Australia" — só com prazo confirmado do fornecedor.
   - **Confiança:** políticas de Shipping/Refund/Terms/Contact existentes e linkadas no rodapé; e-mail com domínio próprio; página About verdadeira; meios de pagamento conhecidos.
   - **Variantes:** nomes claros (não "Set1/Set2"), preço consistente, imagem trocando por variante.
   - **Imagens:** 5–8, quadradas, consistentes, sem marca d'água de fornecedor, com zoom.
   - **Carrinho:** frete estimado, link de volta, sem distrações, botão de checkout destacado.
   - **Checkout (limites do plano Basic):** checkout UI extensions nas etapas de informação/frete/pagamento são exclusivas do Shopify Plus; no Basic dá para ajustar branding no checkout editor e configurações em Settings → Checkout. Não prometa customizações impossíveis.
   - **Performance percebida:** imagens com `loading="lazy"` abaixo da dobra, sem apps injetando scripts desnecessários.
   - **Acessibilidade básica:** contraste ≥ 4.5:1 em texto, botões com rótulo, alt text real.
3. **Priorizar** com ICE simples (Impacto, Confiança na evidência, Esforço) — mostrar a tabela.
4. **Propor mudanças** com: problema → evidência → mudança → arquivo/configuração → risco → como testar.
5. **Implementar** só o que foi aprovado, no tema não publicado, um item por vez, e tirar screenshot antes/depois.
6. **Testes A/B:** com pouco tráfego, testes A/B não atingem significância. Prefira melhorias de boas práticas comprovadas e acompanhe tendência; diga isso ao usuário em vez de fingir "teste vencedor".

## Alavancas de ticket médio (sem enganar)
- Kits reais (ex.: "Grooming Kit") com preço menor que a soma — mostrar a soma real.
- Limite de frete grátis calculado a partir da margem (usar a skill `ecommerce-analytics`/calculadora).
- Upsell relevante no produto/carrinho com o app gratuito **Shopify Search & Discovery** (recomendações complementares).

## Saída esperada
Relatório em Markdown em `audit/` com: achados, evidência, prioridade, o que foi alterado, o que depende de autorização, próximos passos.

## Fontes oficiais / referência
- Shopify Help — Online store & checkout: https://help.shopify.com/en/manual/online-store
- Shopify checkout customisation: https://help.shopify.com/en/manual/checkout-settings
- Shopify theme best practices: https://shopify.dev/docs/storefronts/themes/best-practices
- Baymard Institute (pesquisa UX e-commerce, artigos gratuitos): https://baymard.com/research
- ACCC — preços e alegações enganosas: https://www.accc.gov.au/business/advertising-and-promoting-your-business
- WCAG 2.2: https://www.w3.org/TR/WCAG22/
