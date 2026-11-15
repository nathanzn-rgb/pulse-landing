# Petly Express — FASE 1: Auditoria completa

Data: 2026-11-15 · Loja: petlyexpress.store (swnmtm-hr.myshopify.com) · Plano: Basic · Moeda: AUD

## O que foi verificado e como

| Área | Fonte | Status |
|---|---|---|
| Produtos, variantes, custos, pesos, imagens, alt text, SEO | Admin API | ✅ Verificado |
| Coleções, páginas, menus, blog, redirects | Admin API | ✅ Verificado |
| Políticas legais | Admin API | ✅ Verificado |
| Perfis de frete / zonas / mercados / idiomas | Admin API | ✅ Verificado |
| Pedidos | Admin API | ✅ Verificado |
| Apps instalados e permissões | Admin API | ✅ Verificado |
| Temas existentes | Admin API | ✅ Verificado (só lista) |
| **Código do tema (Liquid/CSS/JS)** | theme_bash | ❌ **Não verificado** — conector Shopify sem permissão de tema |
| **Visual / mobile / screenshots** | theme_screenshot | ❌ **Não verificado** — mesma falta de permissão |
| **Velocidade (PageSpeed/Core Web Vitals)** | rede | ❌ **Não verificado** — rede do ambiente bloqueia o domínio |
| **Meta Pixel / GA4 / GTM / eventos** | rede + read_pixels | ❌ **Não verificado** — sem acesso ao HTML ao vivo nem a Customer Events |
| Gateways de pagamento / checkout | — | ❌ Não verificado — sem escopo |
| Custo real de frete CJ → AU | — | ❌ Não verificado — precisa do painel CJ |

> O repositório `pulse-landing` contém uma landing page de um SaaS ("Pulse.io — Analytics para Criadores"). **Não tem relação com a loja.**

---

## 1. PROBLEMAS CRÍTICOS

### C1. Precificação destrói a margem (custo + valor fixo)
Todos os produtos ativos estão precificados como **custo do fornecedor + ~A$12,91** (ou +A$11,48). Isso é regra automática de app, não estratégia.

| Produto | Preço | Custo (Shopify) | Bruto | Após taxas (est.) | Se frete CJ = A$8 | Se frete CJ = A$12 |
|---|---|---|---|---|---|---|
| Knife Comb | 26.58 | 13.67 | 12.91 | 10.88 | 2.88 | −1.12 |
| Inflatable Collar | 26.18 | 13.26 | 12.92 | 10.92 | 2.92 | −1.08 |
| Grooming Hammock | 29.17 | 16.25 | 12.92 | 10.72 | 2.72 | −1.28 |
| Grooming Comb | 22.56 | 9.65 | 12.91 | 11.14 | 3.14 | −0.86 |
| Massage Glove | 23.63 | 10.71 | 12.92 | 11.08 | 3.08 | −0.92 |
| Puzzle Bowl | 29.11 | 17.63 | 11.48 | 9.29 | 1.29 | −2.71 |
| Wooden Cat Stand | 40.81 | 29.33 | 11.48 | 8.53 | 0.53 | −3.47 |

Premissas (estimativas, **não verificadas**): taxas ≈ 6,5% + A$0,30 (gateway terceiro + 2% de taxa Shopify por não usar Shopify Payments, indisponível para lojas com endereço no Brasil). Frete CJ não confirmado — se o custo cadastrado **não** inclui frete, a loja empata ou perde dinheiro **antes de gastar 1 centavo em anúncio**.
O cliente paga **A$0 de frete** (ver C2). Com CPA típico de Meta Ads, cada venda dá prejuízo.

### C2. Frete grátis global, sem prazo, em moeda errada
- Perfil ativo "General shipping profile" (todos os 102 variantes): **Standard A$0 (configurado em BRL)** para **Austrália e Canadá**, sem prazo de entrega.
- Perfil "Perfil geral" (A$12, descrição em português "Número de rastreamento fornecido") — 0 produtos, órfão.
- Perfil "Dropshipper-AI Shipping": grátis para o **mundo inteiro** em USD — 0 produtos hoje, mas um app pode reatribuir.
- Canadá está liberado no frete sem estratégia/preço para o Canadá.

### C3. Políticas legais faltando (bloqueia Google Merchant Center e prejudica Meta)
- Em Configurações → Políticas existe **apenas** a Política de Privacidade, e com título em português ("Política de privacidade").
- **Faltam:** Shipping Policy, Refund Policy (oficial), Terms of Service, Contact Information. A privacidade cita "contact information policy" que **não existe**.
- Existe uma *página* "Returns & Refunds" (bem escrita, cita a Australian Consumer Law), mas ela **não está no menu nem no rodapé**.
- Rodapé tem só "Busca". Cliente australiano não acha devolução, frete, contato nem termos → desconfiança + reprovação no GMC ("misrepresentation").

### C4. Email pessoal Gmail exposto publicamente
`nathanboldam@gmail.com` aparece na página Contact, na página Returns e na Política de Privacidade. Parece golpe para o consumidor e expõe dado pessoal. Precisa de `support@petlyexpress.store`.

### C5. Três apps de dropshipping com permissão de escrita simultânea
CJdropshipping, Wiio Dropshipping e Dropshipper-ai têm **write_products / write_inventory / write_fulfillments / write_shipping**. Risco real de: preço/estoque sobrescritos, pedido enviado em duplicidade a dois fornecedores, perfis de frete recriados.

### C6. Produtos elétricos com tomada errada (rascunhos)
Ball Launcher e alimentadores automáticos têm variantes **US/EU/UK/CH plug**. Vender plugue não-AU na Austrália = devolução garantida, e produtos elétricos exigem conformidade (RCM/EESS). Não publicar sem verificar com o fornecedor.

---

## 2. PROBLEMAS IMPORTANTES

- **Idioma misturado:** menu principal "Início / Catálogo / Contato", rodapé "Busca", blog "Notícias" (`/blogs/noticias`), política em PT. Loja é `en` only. Parece loja improvisada.
- **Menu não leva às coleções:** não há links para Dog / Cat / Grooming / Feeding.
- **SEO zero:** meta title e meta description **vazios** em todos os 14 produtos e 4 coleções; coleções sem descrição e sem imagem.
- **Alt text falso:** todas as imagens têm alt = hash MD5 (ex.: `5d54d999860435aac11ea472d5978129`). Ruim para acessibilidade e Google Imagens.
- **Imagens na descrição puxadas do CDN da CJ** (`cf.cjdropshipping.com`, algumas `_water.jpeg` — possivelmente com marca d'água, não confirmei visualmente), `alt=""`, sem lazy-load, sem otimização Shopify. Pesa a página e entrega que é dropshipping.
- **Descrições são só ficha técnica** (3–8 bullets de fornecedor). Sem benefícios, sem para quem serve, sem prazo de entrega, sem FAQ, sem cuidado/uso.
- **Galerias inconsistentes:** proporções misturadas (918×446, 593×567, 1248×412…) e até 20 imagens.
- **Variantes com preços quase iguais** (A$28,42 vs A$28,90 vs A$29,38) — confunde e parece automático.
- **Rascunhos com preços absurdos e produtos pesados:** Ball Launcher até A$2.898; cama A$756–1.735 (até 4,27 kg); chew toy a A$65–386 com custo A$52; alimentador com margem de A$11 em A$150. Vendor "Minha loja 2", product type "0".
- **Endereço da loja no Brasil** (Braúna/SP), fuso −03, location "Local da loja" BR. Afeta impostos, recibos e o que o cliente vê. GST australiano: precisa avaliar se a loja passa do limite de A$75k (registro obrigatório para vendedor estrangeiro). `taxesIncluded = true` — confirmar se está cobrando GST sem registro.
- **2 "pedidos" (#1001, #1002) são `quick_sale` em dinheiro, sem endereço, marcados como enviados.** Não são vendas online. Distorcem relatórios.
- **Apps possivelmente não usados com acesso pesado:** Instant AI Page Builder (write_themes, write_pixels), Stack (write_cart_transforms, write_payment_customizations, write_pixels). Podem injetar scripts/pixels e alterar carrinho/checkout.
- **Duas apps de IA com escrita total** (Shopify ChatGPT MCP App e Shopify Claude Connector). Mantenha só a que usa.

## 3. MELHORIAS RECOMENDADAS

- Copy de produto em inglês australiano, com benefícios reais e sem inventar materiais/certificações.
- Bloco fixo de "Delivery & Returns" em toda página de produto (prazo real, rastreio, ACL).
- Renomear títulos para padrão comercial curto (ex.: "Inflatable Recovery Collar for Dogs & Cats").
- Arredondar preços (A$29,95 / A$34,95) e unificar preço entre variantes de mesmo tamanho.
- Reduzir galerias para 5–8 imagens quadradas, consistentes.
- Coleções com descrição curta, imagem e SEO.
- Remover o blog "Notícias" ou renomear para algo útil ("Pet Care Guides").
- Página About real (quem é a marca, de onde envia, prazos) — sem inventar histórias.

## 4. OPORTUNIDADES DE CRESCIMENTO

- **Subir o ticket médio:** a A$22–29 não há espaço para CPA de Meta Ads na Austrália. Kits (ex.: "Grooming Kit" = comb + glove + hammock), "frete grátis acima de A$X".
- **Nicho de grooming** já é o núcleo do catálogo (5 de 7 ativos) — dá para posicionar a marca nisso.
- **Fornecedor com armazém na Austrália** (CJ AU warehouse ou outros) para prazos de 3–7 dias — diferencial enorme.
- **Domínio:** `.store` funciona; `.com.au` passa mais confiança mas exige ABN — avaliar depois.
- **Google Shopping gratuito** (listagens grátis) depois que políticas e feed estiverem corretos.

---

## PLANO DE EXECUÇÃO (FASE 2 em diante)

| # | Ação | Risco | Precisa de você? |
|---|---|---|---|
| 1 | Confirmar no painel CJ o frete real para AU de cada produto ativo | — | **Sim (dados)** |
| 2 | Calculadora de rentabilidade (ferramenta própria) | Nenhum | Não |
| 3 | Nova tabela de preços + regra de frete (ex.: A$9,95 / grátis acima de A$60) | Alto (financeiro) | **Sim (aprovar)** |
| 4 | Criar Shipping/Refund/ToS/Contact policies em inglês AU | Baixo | **Sim (aprovar texto)** |
| 5 | Email de suporte com domínio e trocar Gmail em todas as páginas | Baixo | **Sim (criar email)** |
| 6 | Desativar apps de dropshipping redundantes (manter só CJ) | Médio | **Sim** |
| 7 | Limpar perfis de frete órfãos e remover Canadá | Médio | **Sim** |
| 8 | Traduzir menus, montar menu por coleções e rodapé com políticas | Baixo | Não (é conteúdo, reversível) — aviso antes |
| 9 | SEO: meta titles/descriptions, alt text real, descrições de coleção | Baixo | Não — aviso antes |
| 10 | Reescrever copy dos 7 produtos ativos | Baixo | **Sim (aprovar texto)** |
| 11 | Auditoria do tema no "Drive - Reformulado (rascunho)" | Nenhum até publicar | Precisa reconectar o conector Shopify com acesso a temas |
| 12 | Rastreamento (Pixel/CAPI/GA4) | — | Precisa de acesso à rede da loja ou prints de Customer Events |

## O QUE EU PRECISO DE VOCÊ

1. **Reconectar o conector Shopify** com permissão de temas (para ler o código e tirar screenshots).
2. **Liberar rede** para `petlyexpress.store` no ambiente (ou aceitar a criação de um ambiente só para esta loja) — sem isso não testo velocidade nem pixels.
3. **Custos de frete CJ → AU** dos 7 produtos ativos e o prazo informado.
4. **Qual gateway de pagamento** está ativo (PayPal? Stripe via app?) e as taxas.
5. Se vende/pretende vender para o Canadá.
6. Se os pedidos #1001/#1002 foram testes.
