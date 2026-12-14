# Changelog — EconomyForge

Todas as mudanças relevantes deste projeto serão documentadas neste arquivo.
O formato segue, de forma simplificada, a ideia do Keep a Changelog e do
versionamento semântico. A versão atual é a indicada no README.

## [Não publicado]

### Acessibilidade

- Foco visível ao navegar por teclado (`:focus-visible`) em botões, campos,
  seletores, áreas de texto, links e elementos focáveis, com contorno na cor
  de destaque do tema. Antes, a folha de estilos não definia nenhum estilo
  de foco.

## [1.0.0]

### Adicionado

- Simulador de economia e loja para jogos em arquivo único (`index.html`),
  zero dependências, em pt-BR, direto no navegador.
- Preset inicial “Mercado de Aurel”, genérico e não-cânone, com 8
  produtos, 30 clientes por dia e caixa inicial de R$ 500.
- Catálogo editável de produtos (nome, ícone pixel-art desenhado por
  código entre 12 opções, preço-base, estoque inicial, demanda base,
  elasticidade e custo de reposição), com criar, editar, duplicar e excluir.
- Simulação por dias (1, 7 ou 30, com animação lenta, rápida ou
  instantânea) em que clientes NPC compram conforme a disposição a pagar,
  e preços sobem com escassez/venda alta e caem com produto encalhado.
- Tabela de preço atual, variação vs. preço-base, estoque, vendidos e
  receita, e gráficos de preço de um produto e do caixa acumulado.
- Choques de Festival (dobro de clientes por 3 dias), Imposto (10% sobre
  as vendas por 7 dias) e Escassez (estoque zerado e reposição ao dobro
  por 5 dias).
- Seed determinística: mesma seed e mesmo catálogo reproduzem a mesma
  simulação.
- Conjuntos e biblioteca, export/import em JSON próprio validado e
  autosave no navegador (localStorage).
- Verificação headless com `verify.py` (43 checks no README).

### Limites conhecidos

- Modelo simplificado de brinquedo, não uma economia real: um tipo de
  cliente, sem concorrência, sazonalidade além do festival, crédito,
  perecibilidade ou negociação.
- O JSON é formato próprio do EconomyForge, não de Godot, Unity ou
  RPG Maker; conjuntos e biblioteca vivem no localStorage daquele navegador.
- Ícones são desenhados por código (12 opções), não imagens do usuário.
