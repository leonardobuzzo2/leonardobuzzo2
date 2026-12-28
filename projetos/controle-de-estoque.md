# Controle de estoque e vendas

[← Voltar ao portfólio](../README.md)

Sistema para uma revenda familiar de moda íntima. Reúne estoque, vendas, caixa e pedidos de revendedoras e roda em um computador da loja, com acesso pelos outros aparelhos da rede local.

**Código:** privado · **Imagens:** dados fictícios

![Painel com faturamento, vendas e situação do estoque](../imagens/estoque-painel.png)

## O problema

A loja usava um sistema antigo, com os dados presos em um banco Paradox. A entrada de mercadoria também dependia de conferir, item por item, o pedido em PDF do fornecedor.

## O que eu construí

- **Migração dos dados:** um leitor de arquivos Paradox extrai os dados do sistema antigo e os carrega no SQLite.
- **Entrada por PDF:** o sistema lê o pedido, encontra cada produto por código, cor e tamanho e separa o que é exato do que precisa de conferência. O estoque só muda depois da confirmação.
- **Vendas:** tela preparada para leitor de código de barras, com desconto por item ou no total, comprovante e baixa automática no estoque.
- **Caixa:** abertura, suprimento, sangria e fechamento com cálculo da diferença.
- **Pedidos de revendedoras:** mostra o que há em estoque e o que precisa ser pedido ao fornecedor.
- **Relatórios:** comparação entre meses, lucro, produtos mais vendidos e capital parado em estoque.
- **Etiquetas e inventário:** etiquetas com código de barras e ajuste do estoque pela contagem.

## Telas

**Entrada de mercadoria a partir do PDF**

![Itens lidos do PDF, com a situação de cada um](../imagens/estoque-entrada-pdf.png)

**Nova venda**

![Tela de venda com três itens](../imagens/estoque-nova-venda.png)

**Relatórios**

![Evolução do faturamento e produtos parados](../imagens/estoque-relatorios.png)

## Arquitetura

```mermaid
flowchart LR
  A[Navegador na rede local] --> B[React + TypeScript]
  B -->|JWT| C[API Express]
  C --> D[(SQLite)]
  E[PDF do fornecedor] --> C
  F[Sistema antigo em Paradox] -->|migração| D
  D -->|cópia diária| G[Backup em nuvem]
```

## Decisões técnicas

- **Transações no banco:** a venda, os itens, a baixa e o histórico são gravados juntos ou não são gravados.
- **Histórico de tudo:** cada movimentação guarda o estoque antes e depois, o motivo e o usuário.
- **SQLite em vez de um servidor de banco:** atende ao porte da loja, dispensa administração e permite backup com o sistema em uso.
- **Backup automático:** cópia diária em uma pasta sincronizada com a nuvem, com as 30 mais recentes preservadas.
- **Acesso:** login com JWT, senhas com bcrypt e perfis de administrador e operador.

## Tecnologias

Node.js, Express 5, SQLite, React 19, TypeScript, Vite, JWT, bcrypt
