## Nota de Evidências

A configuração do ambiente foi validada com sucesso.

Na primeira entrega do evento sintético, o resultado foi:

`processed=True attempts=1`

Na segunda entrega do mesmo evento:

`processed=False attempts=2`

A consulta confirmou apenas um efeito de negócio, demonstrando que o consumidor tratou a duplicidade de forma idempotente.

Também foi validado o envio de uma mensagem inválida para a DLQ `billing.resultados.v1.dlq`.

O fluxo utiliza entrega **at-least-once**, pois uma mensagem pode ser entregue mais de uma vez. A idempotência evita que essas reentregas gerem efeitos duplicados. Por isso, não se trata de **exactly-once**.

Kafka poderia ser usado como extensão em cenários com necessidade de retenção de eventos, replay, múltiplos consumidores ou maior volume de streaming, sem substituir automaticamente o RabbitMQ.