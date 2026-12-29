# Olá, eu sou o Leonardo Buzzo 👋

**Desenvolvedor Full Stack Pleno** em São Paulo, SP. Trabalho com C#/.NET, React e SQL Server, e desenvolvo automações com IA usando Python e servidores MCP integrados à API do Claude.

Comecei na área administrativa, passei por testes de software e hoje desenvolvo sistemas. Por isso, costumo começar pelo problema de quem vai usar.

[LinkedIn](https://www.linkedin.com/in/leonardo-buzzo-a8550b236)

## Projetos

### [OrderFlow: pedidos event-driven com Kafka](projetos/orderflow.md)

API de pedidos em .NET 9 que responde em milissegundos publicando eventos no Apache Kafka, enquanto estoque, notificação e pagamento são processados de forma assíncrona por serviços independentes — com idempotência, retry e Dead Letter Topic. [Ver o código](https://github.com/leonardobuzzo2/orderflow)

`C#` `.NET 9` `Apache Kafka` `Docker`

[![Arquitetura event-driven do OrderFlow](imagens/orderflow-arquitetura.png)](projetos/orderflow.md)

### [Controle de estoque e vendas](projetos/controle-de-estoque.md)

Sistema completo para uma revenda familiar: estoque, vendas, caixa, pedidos e relatórios. Substituiu um sistema antigo, com os dados migrados, e lê o PDF do fornecedor para dar entrada nas mercadorias.

`Node.js` `Express` `SQLite` `React` `TypeScript`

[![Painel do controle de estoque](imagens/estoque-painel.png)](projetos/controle-de-estoque.md)

### [Cortex Hub: painel de agentes de IA](projetos/cortex-hub.md)

Painel que acompanha, ao vivo, uma equipe de agentes de IA trabalhando em vários projetos e permite enviar novas tarefas.

`Node.js` `JavaScript` `Claude Code`

[![Painel do Cortex Hub](imagens/cortex-operacoes.png)](projetos/cortex-hub.md)

### [Personalizador de tênis em 3D](projetos/personalizador-de-tenis.md)

Aplicação para tablet em que o cliente da loja gira o tênis, pinta cada parte e envia a montagem pelo WhatsApp.

`React` `Three.js` `Vite`

[![Personalizador de tênis em 3D](imagens/personalizador-cores.png)](projetos/personalizador-de-tenis.md)

### [Site da Irenoca Demillus](projetos/site-irenoca.md)

Vitrine digital de uma revendedora de moda íntima, com calculadora de tamanho, quiz e pedido pelo WhatsApp. [Ver o site no ar](https://irenoca-demillus.vercel.app/) · [Ver o código](https://github.com/leonardobuzzo2/irenoca-demillus)

`React` `TypeScript` `Vite`

[![Calculadora de tamanho do site](imagens/irenoca-tamanho.png)](projetos/site-irenoca.md)

## Tecnologias

| Área | Ferramentas |
|---|---|
| Backend | C#, .NET, Node.js, Express, Python |
| Mensageria e eventos | Apache Kafka, arquitetura event-driven |
| Frontend | React, TypeScript, JavaScript, Three.js |
| Banco de dados | SQL Server, SQLite |
| IA e automação | Servidores MCP, API do Claude, agentes no Claude Code |

## Sobre o código

O código do OrderFlow e do site da Irenoca está aberto para consulta. O dos outros projetos é privado. Posso apresentar os sistemas e explicar as decisões técnicas em uma conversa.

As imagens usam dados de demonstração. © Leonardo Buzzo. Todos os direitos reservados.
