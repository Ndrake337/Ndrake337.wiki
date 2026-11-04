# Arquitetura orientada a eventos

**Arquitetura de software**

Um serviço publica um fato que já aconteceu. Outros serviços reagem a esse fato quando puderem, sem o publicador precisar conhecê-los.

O componente do meio é um **broker** (também chamado de event bus): Kafka, RabbitMQ, Amazon EventBridge, ou a combinação SNS + SQS. Os serviços deixam de se chamar por HTTP.

## Onde o HTTP síncrono aperta

No modelo cliente/servidor, quem chama espera a resposta. Com poucos serviços isso é simples. Com vários microsserviços no caminho da mesma operação, três problemas aparecem juntos.

**A latência soma.** Se o pedido precisa falar com pagamento, estoque e notificação, o tempo de resposta é a soma das chamadas. Cada serviço novo entra nessa conta.

**Uma falha segura a operação inteira.** Se o estoque está fora, o pedido não termina. Desfazer o que já deu certo (cobrança feita, e-mail enviado) vira uma transação distribuída.

**O pico atinge todo mundo.** A taxa de requisições do cliente se replica para cada serviço da cadeia.

Dá para tratar parte disso no mundo síncrono:

| Recurso | O que resolve | O que custa |
|---|---|---|
| Escala vertical | Mais CPU e memória na mesma máquina | Tem teto, e o acoplamento continua |
| Escala horizontal | Cópias do serviço atrás de um balanceador, e cópias do banco | Mais infraestrutura; a chamada síncrona continua |
| Circuit breaker | Para de chamar um serviço que já está falhando | Protege o chamador; não conclui o trabalho |
| Saga | Uma sequência de passos com ações de compensação | Mais estados, mais código, mais casos de falha |

Saga e circuit breaker funcionam. A arquitetura orientada a eventos existe para tirar essa conversa do caminho da requisição.

## Monólito também publica evento

O desenho vale dentro de um processo só. A fila pode ser a da própria linguagem ou do framework (uma fila em memória, Celery, um canal interno). Os módulos reagem ao fato sem se chamar direto.

O exemplo daqui usa microsserviços, porque é onde o broker fica explícito: cada serviço tem o próprio banco, e ninguém lê o banco do vizinho.

```mermaid
flowchart LR
  cliente[Cliente] --> gateway[API Gateway]
  gateway --> pedidos[Pedidos]
  pedidos --> bus[Broker]
  bus --> pagamentos[Pagamentos]
  bus --> estoque[Estoque]
  bus --> avisos[Notificações]
  pagamentos --> bus
  estoque --> bus
```

O cliente fala com o gateway. O serviço de pedidos grava o que é dele e publica o evento. Pagamentos, estoque e notificações puxam do broker só o que lhes interessa. O resultado de um deles pode ser um evento novo, e um serviço que ignorava o primeiro passa a reagir ao segundo.

## O evento descreve o passado

O nome vai no passado, porque o fato já ocorreu. `OrderPlaced`, `PaymentApproved`, `StockReserved`. Um nome no imperativo (`ChargeCustomer`) é um comando: alguém está mandando outro serviço fazer algo, e o acoplamento volta.

Cada consumidor filtra. A fila transporta a mensagem; a regra de negócio decide se aquele fato muda o estado local. Consumidor não é “todo mundo lê tudo”.

Exemplo de um fato publicado pelo serviço de pedidos:

```json
{
  "event": "OrderPlaced",
  "orderId": "a91f",
  "customerId": "c10",
  "total": 120.00,
  "occurredAt": "2026-11-04T15:40:00Z"
}
```

Pagamentos reage e publica um destes:

* `PaymentApproved`
* `PaymentDeclined`

Estoque só reserva item depois de `PaymentApproved`. Notificações pode reagir aos dois. O serviço de pedidos não conhece essa lista.

## O que muda na carga e na falha

1. A requisição do cliente termina quando o fato é aceito. Ela não se multiplica em N chamadas síncronas.
2. Se um consumidor está lento, escala só esse consumidor. Os outros seguem no ritmo deles.
3. Se um consumidor está fora, a mensagem fica no broker até ele voltar. A operação dos outros não desfaz.
4. Cada serviço cabe num time. O contrato entre times é o formato do evento, não uma API interna chamada no meio do pedido.

A resposta HTTP ao cliente, nesse desenho, confirma que o pedido foi **aceito**. O desfecho (pago, reservado, recusado) chega depois, por consulta, webhook ou outro canal. Quem precisa do “sim” final dentro da mesma requisição continua no fluxo síncrono.

## Custos que entram junto

* **Consistência eventual.** Por um tempo, pedidos já gravou e estoque ainda não reagiu. A interface e as regras de negócio precisam aceitar esse intervalo.
* **Idempotência.** Broker entrega ao menos uma vez. O consumidor tem que reconhecer um evento repetido e não cobrar, reservar ou enviar e-mail duas vezes.
* **Rastreio.** O caminho deixa de ser uma stack de chamadas. Um `correlationId` (ou o id do pedido) em todo evento é o que permite reconstruir a história.
* **Contrato do evento.** Mudar o formato quebra consumidores que o publicador não enxerga. Campo novo é seguro; mudar o significado de um campo existente não é.

## Quando faz sentido

Faz sentido quando uma operação dispara trabalho em vários contextos, quando um contexto pode ficar indisponível sem cancelar os outros, e quando o volume de um consumidor não deve obrigar a escalar o sistema inteiro.

Continua síncrono o que é uma pergunta com resposta imediata: “esse cupom é válido?”, “esse usuário existe?”. Evento é para fato consumido por quem quiser, no tempo de cada um.

Próximo: [CQRS e Event Sourcing](../247-CQRS-e-Event-Sourcing/247-CQRS-e-Event-Sourcing)
