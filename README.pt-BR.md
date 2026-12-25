# Caixa — The House Burger

Sistema de gestão feito sob medida para a **The House Burger**, hamburgueria delivery em Siqueira Campos‑PR. Roda no celular, numa página só, e cobre o dia a dia da loja: pedidos, caixa, custos, estoque e clientes.

## Telas

*(capturas com dados de exemplo, nomes de clientes fictícios)*

| Início | Novo pedido | Cupom | Estoque |
|:-:|:-:|:-:|:-:|
| <img src="docs/1-inicio.png" width="200"> | <img src="docs/2-novo-pedido.png" width="200"> | <img src="docs/3-cupom.png" width="200"> | <img src="docs/4-estoque.png" width="200"> |

| Relatórios | Clientes | Cardápio e custos | Modo escuro |
|:-:|:-:|:-:|:-:|
| <img src="docs/5-relatorios.png" width="200"> | <img src="docs/6-clientes.png" width="200"> | <img src="docs/7-cardapio.png" width="200"> | <img src="docs/8-modo-escuro.png" width="200"> |

## O que ele faz

- **Novo pedido tocando nos lanches**: adicionais escolhidos por lanche, observações rápidas pela ficha de cada lanche ("sem cebola", "sem tomate"…), taxa de entrega, troco e cupom de 58 mm.
- **Leitura de comandas de papel por foto** (IA): nomes normalizados pelo cardápio, conferência de total e avisos de diferença.
- **Relatório da maquininha** (PDF ou print da InfinitePay): casa crédito/débito com as comandas pelo valor e desconta a taxa real.
- **Gastos por foto da nota fiscal**: separa compras da casa e da loja, divide descontos gerais, sugere atualização de custo dos ingredientes (com média ponderada) e controla contas a pagar.
- **Fichas técnicas e margem por item**, alertas quando um ingrediente sobe.
- **Estoque com baixa automática** pelas fichas a cada pedido, entradas pelas notas, mínimo com aviso e lista de compras da semana pela média de vendas.
- **Clientes com código**, histórico, ticket e "sumidos há mais de 30 dias".
- **Marcados (fiado)**: quem deve, pagamentos e mensagem de cobrança.
- **Relatórios e gráficos** por período, lucro estimado, mais vendidos e PDF.
- Meta do mês, fechamento do dia, regra de "madrugada conta como a noite anterior", tema claro/escuro e dicas de uso.

## Como foi feito

- HTML, CSS e JavaScript puros, sem framework, num arquivo só (`index.html`), pensado para iPhone.
- Dados num banco de documentos (API estilo Firestore) fornecido pelo ambiente de artefatos do Claude (`window.claude`), com atualização em tempo real.
- Leitura de fotos e PDFs com IA; PDF gerado com jsPDF; leitura de PDF com pdf.js.
- Preço e taxa de entrega gravados em cada comanda, para que mudanças de cardápio não alterem o histórico.

> Observação: o `index.html` depende do ambiente de artefatos do Claude para o banco de dados e a IA. Fora dele, a interface abre, mas sem dados.

## Autor

Matheus Kratky — dono da The House Burger.
