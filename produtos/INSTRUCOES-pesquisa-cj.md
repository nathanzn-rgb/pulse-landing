# Pesquisa de produtos no CJ — passo a passo

Você coleta. Eu analiso, escolho os 10 melhores e cadastro.
Planilha: `produtos/pesquisa-cj.csv` (abra no Google Sheets: Arquivo → Importar).

## ANTES DE COMEÇAR (2 minutos, evita merda)

1. **Não clique em "List" / "Add to Store" / "Import to Shopify" em nada ainda.** Só pesquisa.
2. No app do CJ, em configurações (Settings / Store settings), procure qualquer opção de
   **atualização automática de preço** ("auto update price", "pricing rule", "sync price").
   **Desligue** ou anote o que está configurado e me mande. É ela que está colocando
   "custo + A$12,91" nos seus produtos.
3. Moeda: deixe o site do CJ em **USD**. Eu converto pra AUD. Não misture moedas na planilha.

## PARA CADA UM DOS 20 PRODUTOS

### Passo 1 — Achar o produto
- cjdropshipping.com → barra de busca → use o termo em inglês da coluna `produto`.
- Filtro **Ship From**: teste primeiro **Australia**. Se tiver, ótimo (prazo curto).
  Se não tiver, use **China**.
- Escolha o anúncio com: **fotos limpas (sem marca d'água, sem texto chinês)**,
  estoque alto e, se aparecer, maior número de "Listed" / "Lists".
- Abriu? Copie o link da página → coluna `link_cj`. Copie o SKU → `sku_cj`.

### Passo 2 — Dados do produto (na própria página)
- `preco_produto_usd`: preço da variante mais vendável (ex.: tamanho M).
- `peso_g`: peso **de envio** (shipping weight / packaging weight), não o peso líquido.
- `dimensoes_embalagem_cm`: ex. `25x20x3`.
- `variantes_que_existem`: ex. `S/M/L; azul/cinza`.
- `estoque_china` e `estoque_australia`: o número que aparece em cada armazém.

### Passo 3 — Frete para a Austrália (o dado mais importante)
- Na página do produto, use a calculadora de frete: **Ship to: Australia, Quantity: 1**.
- Vai aparecer uma lista de métodos (CJPacket, YunExpress, etc.).
- Anote o **mais barato QUE TENHA RASTREIO** → método, preço USD e prazo em dias.
- Se tiver armazém AU, anote também o frete saindo de lá (`frete_armazem_au_...`).
- **ERRO ÓBVIO A EVITAR:** não anote frete com quantidade 2+, nem para outro país.
  Se só aparecer método sem rastreio, escreva "sem rastreio" e o preço mesmo assim.

### Passo 4 — Concorrência (3 minutos por produto)
- Pesquise o mesmo tipo de produto em: **amazon.com.au**, **Google Shopping (google.com.au)**,
  **petcircle.com.au**, **petbarn.com.au**, **kmart.com.au**.
- Anote o **menor preço em AUD** que achar de um produto equivalente
  → `menor_preco_concorrente_aud` e onde achou.
- Se o Kmart vende por A$8 algo que no CJ custa US$6 + frete, me fala — isso mata o produto.

### Passo 5 — Observações
Qualquer coisa estranha: foto com logo de marca famosa, avaliações ruins no CJ,
produto só com plugue não-AU, "contains battery", tamanho confuso, etc.

## O QUE NÃO PESQUISAR (já decidi que está fora)

| Fora | Por quê |
|---|---|
| Qualquer coisa elétrica/com tomada | Exige conformidade elétrica na Austrália (RCM). Risco legal + devolução |
| Com bateria de lítio (LED, GPS, lançador) | Restrição de transporte aéreo, frete caro, atrasos |
| Antipulgas, carrapaticidas, vermífugos, sprays, shampoos | Regulados pela APVMA. Proibido vender sem registro |
| Petiscos, ração, catnip, silvervine, madeira não tratada, palha, sementes | Biossegurança australiana (DAFF): pode ser barrado/destruído na alfândega |
| Camas, casinhas, arranhadores grandes, capas de banco de carro | Volumosos, frete mata a margem |
| Cerâmica, vidro | Quebra |
| Roupas com tabela de tamanho complicada | Devolução por tamanho errado |
| Cópias de marca (ChomChom, Kong, Furminator, AirTag com logo) | Violação de marca, conta de anúncio banida |

> Atenção: o seu "Wooden Double-Bowl Cat Feeding Stand" ativo é de **madeira**.
> Pergunte ao CJ se a madeira é tratada/fumigada (certificado ISPM-15 ou similar)
> antes de rodar anúncio nele.

## QUANDO TERMINAR

Mande a planilha preenchida aqui no chat (pode colar o conteúdo ou subir o arquivo).
Pode mandar em lotes de 5 se preferir. Prints da calculadora de frete ajudam se algo ficar confuso.

**Não precisa colar nenhum token, senha ou API key.** Só dados de produto.

## O QUE EU FAÇO DEPOIS

1. Calculo pra cada produto: custo total em AUD, preço recomendado, margem, CPA máximo
   e ROAS de equilíbrio.
2. Escolho os 10 melhores e te mostro a seleção com justificativa. **Você aprova.**
3. Te passo o passo a passo de importação pelo app do CJ (como rascunho).
4. Eu reescrevo título, descrição, SEO, alt text, preço e coleção direto na Shopify,
   tudo como **rascunho**. Só publico com a sua aprovação.
