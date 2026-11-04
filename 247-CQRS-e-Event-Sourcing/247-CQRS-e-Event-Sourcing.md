# CQRS e Event Sourcing

**System design**

CQRS e Event Sourcing resolvem problemas diferentes. Os dois aparecem juntos porque um modelo de escrita que só acrescenta eventos precisa de outro modelo para responder perguntas.

## CQRS

**Command Query Responsibility Segregation**: o modelo que altera estado e o modelo que lê estado são separados.

A ideia já existe em objeto pequeno:

| | Command | Query |
|---|---|---|
| Intenção | Mudar estado | Informar estado |
| Exemplo em objeto | `set_email(email)` | `get_email()` |
| Retorno | Nada (ou o recibo de que o comando foi aceito) | Os dados pedidos |
| Efeito colateral | Sim | Não |

Num sistema de verdade isso deixa de ser dois métodos e passa a ser dois caminhos, às vezes duas aplicações: uma recebe comandos, a outra responde consultas.

### Por que separar

Leitura e escrita quase nunca têm o mesmo volume. Um vídeo no YouTube é publicado poucas vezes e assistido milhões. O catálogo de um e-commerce é lido em toda página e alterado quando o preço ou o estoque muda.

Com um modelo só, o banco e o serviço que aguentam o pico de leitura são os mesmos que gravam. Com a separação:

* a leitura escala sozinha (mais réplicas, mais cache, mais instâncias);
* a escrita fica menor e com regra de negócio concentrada;
* cada lado usa o banco que cabe no acesso dele.

A escrita pode ir para um armazenamento bom em inclusão de documento (DynamoDB, MongoDB). A leitura pode ir para outro formato: uma tabela já pronta para a tela, um índice de busca, um contador. A página [MongoDB e DynamoDB](../086-MongoDB-e-DynamoDB/086-MongoDB-e-DynamoDB) compara esses dois armazenamentos.

O preço é operacional. São dois modelos para manter, e a leitura fica atrás da escrita por um intervalo. Isso é consistência eventual.

CQRS sem Event Sourcing existe: o comando grava o estado atual numa tabela, e um processo projeta esse estado num modelo de leitura. A separação já entrega a escala independente.

## Event Sourcing

Event Sourcing guarda a sequência de fatos, não só a foto atual.

Cada mudança é um evento imutável, acrescentado ao fim do log. Corrigir um erro é publicar outro evento. Apagar ou editar o evento antigo apaga a auditoria.

| Estado atual | Log de eventos |
|---|---|
| `pedido.status = "paid"` | `OrderPlaced` → `PaymentApproved` |
| `estoque.sku-1 = 4` | `StockReceived(10)` → `StockReserved(6)` |
| Um saldo | Cada crédito e cada débito |

O estado de agora é a redução desse log: começa do zero e aplica os eventos em ordem. O Git funciona assim. Um branch não guarda só o arquivo final; o arquivo final é a soma dos commits.

Como o evento não muda, as perguntas novas usam a história velha. “Quantas vezes este pedido trocou de endereço?” está no log. Numa linha `UPDATE`, essa pergunta já foi perdida.

Dois cuidados entram com o log:

* **Evento de compensação.** `PaymentApproved` errado se desfaz com `PaymentRefunded`, na ordem. O log continua contando a verdade.
* **Snapshot.** Reaplicar milhares de eventos a cada leitura fica caro. O sistema guarda um estado intermediário e reaplica só o que veio depois. O snapshot é cache; o log continua sendo a fonte.

## Os dois juntos

A escrita do CQRS passa a ter um trabalho: validar o comando e acrescentar eventos. Ela não precisa montar a tabela que a tela vai ler.

```mermaid
flowchart LR
  comando[Comando] --> escrita[Modelo de escrita]
  escrita --> log[Log de eventos]
  log --> fila[Fila]
  fila --> projecao[Projeção]
  projecao --> leitura[Modelo de leitura]
  consulta[Consulta] --> leitura
```

A fila (Kafka, SQS, SNS) leva o evento até as projeções. Cada projeção mantém um banco no formato de uma pergunta: o resumo do pedido, a busca do catálogo, o painel de vendas. A mesma história alimenta leituras diferentes sem o comando conhecer essas telas.

Entre o `append` do evento e a atualização da projeção existe uma janela. Quem leu no meio dela vê o estado anterior. A aplicação trata isso de propósito: a tela mostra “processando”, a consulta repete, ou a regra aceita o atraso. Esconder a janela e prometer leitura imediata quebra o desenho.

### O que gravar no evento

O evento carrega o fato e os dados necessários para as projeções reagirem sem voltar ao serviço de origem.

```json
{
  "event": "PaymentApproved",
  "orderId": "a91f",
  "paymentId": "p22",
  "amount": 120.00,
  "occurredAt": "2026-11-04T15:40:02Z"
}
```

Um evento opaco (`PaymentApproved` sem valor e sem pedido) obriga todo consumidor a perguntar de volta. A chamada síncrona que a arquitetura tirou do caminho retorna.

## Quando não compensa

Um CRUD com o mesmo volume de leitura e escrita, uma tela, e pouca auditoria, fica mais simples com uma tabela e um `UPDATE`. CQRS e Event Sourcing pagam o custo quando pelo menos uma destas é verdadeira:

* a leitura precisa escalar numa ordem de grandeza diferente da escrita;
* o histórico é requisito (auditoria, reconstrução, “o que o usuário viu naquele dia”);
* vários modelos de leitura nascem dos mesmos fatos.

Próximo: [SQS, SNS e EventBridge](../251-SQS-SNS-e-EventBridge/251-SQS-SNS-e-EventBridge)
