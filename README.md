# The House Burger: Shop Management App

*Leia em [português](README.pt-BR.md).*

A management app made for **The House Burger**, my burger delivery shop in Siqueira Campos, Brazil. It runs on a phone, in a single page, and covers the daily work of the shop: orders, cash, costs, stock and customers. The interface is in Brazilian Portuguese.

## Screens

*(sample data, fictional customer names)*

| Home | New order | Receipt | Stock |
|:-:|:-:|:-:|:-:|
| <img src="docs/1-inicio.png" width="200"> | <img src="docs/2-novo-pedido.png" width="200"> | <img src="docs/3-cupom.png" width="200"> | <img src="docs/4-estoque.png" width="200"> |

| Reports | Customers | Menu and costs | Dark mode |
|:-:|:-:|:-:|:-:|
| <img src="docs/5-relatorios.png" width="200"> | <img src="docs/6-clientes.png" width="200"> | <img src="docs/7-cardapio.png" width="200"> | <img src="docs/8-modo-escuro.png" width="200"> |

## Features

- **Tap-to-build orders:** add-ons per burger, quick notes based on each recipe ("no onion", "no tomato"), delivery fee, change and a 58 mm receipt.
- **Paper order slips read from photos (AI):** item names matched to the menu, totals checked and differences flagged.
- **Card machine report (PDF or screenshot):** matches credit and debit payments to orders by amount and deducts the real fee.
- **Expenses from invoice photos:** separates home and shop purchases, splits general discounts, suggests ingredient cost updates using a weighted average and tracks bills to pay.
- **Recipes and margin per item,** with alerts when an ingredient gets more expensive.
- **Automatic stock deduction** from recipes on each order, entries from invoices, low-stock alerts and a weekly shopping list based on average sales.
- **Customers** with codes, order history, average ticket and a filter for people who have not ordered in over 30 days.
- **Store credit:** who owes, payments received and a reminder message.
- **Reports and charts** by period, estimated profit, best sellers and PDF export.
- Monthly goal, daily closing, orders after midnight counted as the previous night, light and dark themes, and usage tips.

## How it was made

- Plain HTML, CSS and JavaScript, with no framework, in one file (`index.html`), designed for iPhone. Built with AI assistance.
- Data is stored in a document database (Firestore-style API) provided by the Claude artifacts environment (`window.claude`), with real-time updates.
- Photos and PDFs are read with AI. PDFs are generated with jsPDF and read with pdf.js.
- The price and delivery fee are saved in each order, so menu changes do not alter past records.

> Note: `index.html` depends on the Claude artifacts environment for its database and AI features. Outside it, the interface opens without data.

## Author

Matheus Kratky, owner of The House Burger.
