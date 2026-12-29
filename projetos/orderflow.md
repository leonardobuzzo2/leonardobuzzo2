# OrderFlow — Pedidos Event-Driven com Kafka

[← Voltar ao portfólio](../README.md)

Projeto de demonstração de arquitetura *event-driven* em .NET 9: uma API de pedidos que responde em milissegundos publicando um evento no **Apache Kafka**, enquanto o trabalho pesado (estoque, notificação e pagamento) acontece de forma assíncrona em serviços independentes.

**[Ver o código](https://github.com/leonardobuzzo2/orderflow)**

![Arquitetura event-driven do OrderFlow: API publica no Kafka e três workers consomem em paralelo](../imagens/orderflow-arquitetura.png)

## O problema

No fluxo tradicional, ao criar um pedido a API faz tudo antes de responder: reserva estoque, envia e-mail e cobra o pagamento, um passo após o outro. O cliente espera a soma de todos os tempos, e se um desses serviços cai, o pedido inteiro falha.

## O que eu construí

- **API produtora:** recebe o pedido, publica o evento `OrderCreated` no Kafka e responde `202 Accepted` na hora.
- **Três workers independentes:** estoque, notificação e pagamento — cada um em seu próprio grupo de consumidores, reagindo ao mesmo pedido em paralelo.
- **Camada de mensageria reutilizável:** produtor e uma base de consumidor que já trazem idempotência, novas tentativas com *backoff* e *Dead Letter Topic*.
- **Infra local pronta:** `docker-compose` sobe o Kafka (modo KRaft, sem Zookeeper) e uma interface web para acompanhar as mensagens.
- **Testes e comparação:** testes unitários (xUnit) e um endpoint síncrono proposital para medir o antes/depois da latência.

## Como o Kafka ajudou

- **Latência da API:** no caminho síncrono medi ~520 ms (soma dos passos); publicando o evento, a API responde em poucos milissegundos, porque o trabalho sai do caminho da requisição.
- **Resiliência:** se um worker cai, o evento fica guardado no Kafka e é processado quando ele volta — o pedido não se perde.
- **Desacoplamento real:** o serviço de pagamento foi adicionado depois, assinando o mesmo tópico, sem alterar uma linha da API.
- **Confiabilidade:** *commit* manual do offset (entrega *at-least-once*), idempotência para não processar o mesmo pedido duas vezes, e mensagens com falha repetida vão para um tópico de quarentena em vez de travar a fila.

## Decisões técnicas

- **Contratos em projeto próprio:** produtor e consumidores compartilham exatamente o mesmo formato de evento.
- **Produtor como *singleton*:** o cliente Kafka é *thread-safe* e caro de criar; um por requisição seria desperdício.
- **Chave = `OrderId`:** garante ordem por pedido (mesma partição).
- **Idempotência em memória no demo:** desenhada atrás de uma interface, pronta para virar Redis/DB em produção.

## Tecnologias

.NET 9 (Minimal API + Worker Service), Apache Kafka (KRaft), Confluent.Kafka, Docker Compose, xUnit

---

Projeto de portfólio, com foco em arquitetura de mensageria e desempenho de API.
