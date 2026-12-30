---
name: product-research
description: Research, score and shortlist dog and cat products for the Australian market (dropshipping via CJ Dropshipping) — demand, competition, landed cost, freight to Australia, margin, logistics risk and Australian compliance. Use when the user asks for product ideas, product evaluation, supplier comparison, "what should I sell", or wants to add new products to the catalogue.
---

# Product Research (Petly Express)

Objetivo: escolher poucos produtos com margem real, logística simples e potencial de anúncio — não "produtos em alta no CJ".

## Regras obrigatórias
1. **Nunca invente custo, frete, prazo, estoque, peso ou volume de busca.** Cada número tem fonte (API do CJ, print/planilha do usuário, página do concorrente). Sem fonte → "NÃO VERIFICADO".
2. **Nunca publique produto sem aprovação.** Importação sempre como **rascunho (DRAFT)**; publicação só com "aprovado" explícito do usuário.
3. Não altere configurações do app do CJ, preços de produtos existentes ou frete sem autorização.
4. Não exponha tokens. O token da API do CJ (se existir) é injetado pelo proxy; nunca peça para colarem no chat.

## Fontes de dados (em ordem de preferência)
1. **API oficial do CJ** (`developers.cjdropshipping.com`, cabeçalho `CJ-Access-Token`):
   - Busca de produto: `GET /api2.0/v1/product/list`
   - Detalhe/variantes: `GET /api2.0/v1/product/query`
   - Frete: `POST /api2.0/v1/logistic/freightCalculate` (destino `AU`, quantidade 1)
   - Docs: https://developers.cjdropshipping.com/en/api/api2/api/product.html e https://developers.cjdropshipping.com/en/api/api2/api/logistic.html
   - A API consome pontos e pode ser bloqueada em contas sem transações. Teste uma chamada antes de prometer algo.
2. **Planilha preenchida pelo usuário**: `produtos/pesquisa-cj.csv` (instruções em `produtos/INSTRUCOES-pesquisa-cj.md`).
3. **Concorrência AU (pesquisa web)**: amazon.com.au, petcircle.com.au, petbarn.com.au, kmart.com.au, bigw.com.au, Google Shopping AU. Registrar URL e data.

## Filtros eliminatórios (Austrália) — se cair em um, está fora
| Categoria | Motivo | Referência |
|---|---|---|
| Elétricos com tomada / carregadores | Conformidade elétrica (RCM/EESS) | https://www.erac.gov.au |
| Baterias de lítio | Restrição de transporte aéreo | regras da transportadora/CJ |
| Antipulgas, carrapaticidas, vermífugos, sprays, shampoos medicados | Produtos veterinários regulados pela APVMA | https://www.apvma.gov.au |
| Alimentos, petiscos, catnip, plantas, sementes, palha, madeira não tratada | Biossegurança de importação (DAFF/BICON) | https://bicon.agriculture.gov.au |
| Cópias de marca (ChomChom, Kong, Furminator, logos) | Propriedade intelectual / ban de anúncios | — |
| Volumosos (> ~1 kg de envio) ou frágeis (cerâmica/vidro) | Frete e quebra | — |
| Roupas com tabela de tamanhos complexa | Devoluções | — |

## Cálculo financeiro (sempre mostrar a conta)
```
custo_total_AUD = (preço_produto_USD + frete_AU_USD) × câmbio_USD→AUD
taxas = preço_venda × taxa_% + taxa_fixa      # usar a taxa REAL do gateway ativo; se desconhecida, marcar como estimativa
margem_contribuição = preço_venda − custo_total_AUD − taxas
margem_% = margem_contribuição / preço_venda
CPA_máximo (break-even) = margem_contribuição
ROAS_break-even = preço_venda / margem_contribuição
```
- Câmbio: usar cotação do dia com fonte (ex.: RBA https://www.rba.gov.au/statistics/frequency/exchange-rates.html) e uma margem de segurança de 3–5% para variação.
- GST: a loja está com "preços incluem impostos". Se houver registro de GST, retirar 1/11 do preço antes de calcular margem. Situação de registro = perguntar ao usuário (ATO: https://www.ato.gov.au/businesses-and-organisations/international-tax-for-business/gst-for-non-resident-businesses).
- Regra prática da loja (decisão de negócio, não lei): mirar margem de contribuição ≥ 40% e ROAS de break-even ≤ 2,5; preço de venda preferencialmente ≥ A$35 ou vendido em kit.
- Preços terminados em .95 / .99; mesma faixa de preço entre variantes equivalentes.

## Scorecard (0–5 cada, com justificativa de 1 linha)
Margem · Frete/peso · Prazo de entrega · Fragilidade/devolução · Concorrência local (preço AU) · Diferenciação · Potencial de criativo (dá vídeo de 5s mostrando o problema resolvido?) · Sazonalidade AU (verão dez–fev, inverno jun–ago) · Estoque/confiabilidade do fornecedor.
Peso maior para Margem e Frete. Mostrar ranking final e por que os excluídos saíram.

## Cadastro (após aprovação)
1. Usuário importa pelo app do CJ (mantém o vínculo para fulfillment).
2. Confirmar via GraphQL que o produto chegou como DRAFT e com SKU do CJ.
3. Aplicar título, descrição, alt text, SEO (skills `copywriting` e `seo`), preço aprovado, coleção existente correta.
4. Não remover nem mudar SKU/variantes ligadas ao CJ.
5. Relatório final: o que foi criado, IDs, preços, o que falta.

## Saída esperada
Tabela por produto: custo, frete, prazo, preço sugerido, margem R$/%, CPA máx., ROAS BE, preço do concorrente, score, recomendação (Sim/Não/Testar) e campos NÃO VERIFICADOS.
