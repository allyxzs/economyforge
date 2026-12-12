# 💰 EconomyForge

![Versão](https://img.shields.io/badge/vers%C3%A3o-1.0.0-blue)
![Arquivo único](https://img.shields.io/badge/arquivo-%C3%BAnico-green)
![Dependências](https://img.shields.io/badge/depend%C3%AAncias-zero-brightgreen)
![Idioma](https://img.shields.io/badge/idioma-pt--BR-yellow)
![CI](https://github.com/allyxzs/economyforge/actions/workflows/ci.yml/badge.svg)

**Simulador de economia e loja para jogos**, direto no navegador: arquivo único, zero dependências, em pt-BR. É a peça que faltava na família Forge — o ItemForge cria o item, o CraftForge calcula o custo de fabricar, o LootForge decide o que cai do monstro… e o EconomyForge responde **quanto as coisas custam na loja e como o preço se mexe** quando a demanda aperta, o estoque acaba ou a coroa resolve cobrar imposto.

👉 **Use agora:** https://allyxzs.github.io/economyforge/

![Demonstração: a loja simulando dia após dia, preços e caixa se mexendo](assets/demo.gif)

## Capturas

![A loja no dia 7: catálogo com preços dinâmicos, estoque e receita por produto](assets/print-loja.png)

![Gráfico do preço da Gema Bruta ao longo de 30 dias e o caixa acumulado](assets/print-grafico.png)

![Depois de festival, escassez e imposto: dia 33, com vendas perdidas por falta de estoque](assets/print-eventos.png)

## Como usar

1. **Monte o catálogo** — cada produto tem nome, ícone pixel-art desenhado por código (12 ícones), **preço-base**, **estoque inicial**, **demanda base** (popularidade, 0–100), **elasticidade** (quanto a procura cai quando o preço sobe, 0,2–3) e **custo de reposição**. Dá para criar, editar, duplicar e excluir produtos a qualquer momento.
2. **Rode os dias** — botões de 1, 7 ou 30 dias, com animação dia a dia (lenta, rápida ou instantânea). Clientes NPC chegam, escolhem um produto e compram se o preço couber na disposição a pagar deles.
3. **Veja o preço se mexer** — produto que esgota ou vende muito encarece; produto encalhado barateia. A tabela mostra preço atual, variação vs. preço-base, estoque, vendidos e receita; os gráficos mostram o preço de um produto e o caixa acumulado ao longo dos dias.
4. **Provoque choques** ⚡ — **Festival** (o dobro de clientes por 3 dias), **Imposto** (10% sobre as vendas por 7 dias) e **Escassez** (estoque de um produto zera e repor custa o dobro por 5 dias). Ótimo para testar se a economia do seu jogo aguenta o tranco.
5. **Seed determinística** — mesma seed + mesmo catálogo = mesma simulação, sempre. Compartilhe a seed para outra pessoa reproduzir exatamente os mesmos 30 dias.
6. **Conjuntos e biblioteca** — salve lojas diferentes (a vila, a capital, o mercado negro…), exporte e importe em JSON próprio, com validação. Tudo fica salvo automaticamente no navegador.

O preset inicial é o **Mercado de Aurel** (exemplo genérico, não-cânone): 8 produtos — Poção de Vida, Espada de Ferro, Escudo de Carvalho, Erva Medicinal, Pão da Vila, Gema Bruta, Pergaminho Arcano e Flechas — com 30 clientes por dia e caixa inicial de R$ 500. Na seed 42, em 30 dias a loja vende 741 itens e o caixa vai a **R$ 10.279,42**; a Espada de Ferro e a Gema Bruta encarecem um pouco, enquanto o Pão da Vila cai quase pela metade — estoque demais para a procura.

## Regras da simulação

O modelo é simples de propósito, para dar para raciocinar sobre ele:

- **Clientes do dia:** número exato configurado (×2 durante o festival). Sem aleatoriedade na quantidade — ela está nas escolhas.
- **Escolha do produto:** cada cliente sorteia um produto com peso = `demanda × (preçoBase ÷ preço)^elasticidade`. Preço alto espanta procura, mais ainda se a elasticidade for alta.
- **Disposição a pagar:** `preçoBase × (0,65 + sorteio)`, ou seja, entre 65% e 165% do preço-base. O cliente compra se o preço atual for menor ou igual à disposição dele **e** houver estoque; sem estoque, a venda é perdida (e contada).
- **Ajuste de preço no fim do dia**, pela taxa de venda (vendidos ÷ estoque no início do dia):
  - esgotou com procura perdida → **+8%**;
  - vendeu 35% ou mais do estoque → **+5%**;
  - não vendeu nada → **−6%**;
  - vendeu menos de 4% → **−3%**;
  - nos demais casos, ajuste proporcional: `(taxa − 15%) × 30%`, limitado entre −6% e +8%.
- **Piso e teto:** o preço nunca sai de **40% a 300% do preço-base**.
- **Reposição automática** (opcional, ligada no preset): no fim do dia, repõe até o estoque inicial pagando o custo de reposição do caixa — só o que o caixa aguenta. Durante a escassez, o produto afetado custa o dobro para repor.
- **Imposto** (evento): 10% da receita do dia, descontado no fim do dia.
- **Dinheiro em centavos inteiros:** a contabilidade fecha exata — `caixa = caixa inicial + receita − reposição − imposto`, sempre.
- **Inflação média:** média de `preço ÷ preçoBase` de todos os produtos, exibida no painel.

## Limites honestos

- É um **modelo simplificado de brinquedo**, não uma economia real: um único tipo de cliente, sem concorrência, sem sazonalidade além do festival, sem crédito, sem perecibilidade e sem negociação. Serve para balancear preços de jogo e intuir dinâmicas — não para prever mercado de verdade.
- A disposição a pagar gira em torno do preço-base, então preços muito acima dele vendem pouco por construção do modelo. Se o seu jogo tem itens de luxo que vendem caro, suba o preço-base deles.
- O JSON exportado é **próprio do EconomyForge** — não é formato do Godot, Unity ou RPG Maker. Para usar no seu jogo, leia os campos (`products`, `config`) e adapte.
- Conjuntos e biblioteca vivem no **localStorage daquele navegador**; limpar os dados do site apaga tudo. Exporte o JSON para guardar.
- Ícones são desenhados por código (12 opções), não imagens suas.
- O Mercado de Aurel é um exemplo genérico para você mexer — não faz parte de nenhum cânone.

## Desenvolvimento

Arquivo único `index.html`, sem build e sem dependências. A verificação automatizada roda headless:

```bash
~/workspace/mazora-run/.venv/bin/python verify.py   # 43 checks
~/workspace/mazora-run/.venv/bin/python capture.py  # regenera capturas e demo.gif
```

Os checks cobrem determinismo por seed (30 dias repetidos exatos), piso/teto de preço em 90 dias, estoque nunca negativo, contabilidade exata com e sem imposto, festival vendendo pelo menos tanto quanto sem festival na mesma seed, encalhado barateando, esgotado encarecendo, escassez zerando estoque, CRUD, export/import com rejeições, autosave após reload, gráficos desenhados, zero erros de JS e sem overflow horizontal a 390px.

Feito com 💜 pela família Forge.
