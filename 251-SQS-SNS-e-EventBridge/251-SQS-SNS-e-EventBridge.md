# SQS, SNS e EventBridge

**System design**

Os três desacoplam quem produz de quem consome. O papel de cada um é diferente:

| | Amazon SQS | Amazon SNS | Amazon EventBridge |
|---|---|---|---|
| Modelo | Fila. O consumidor puxa | Pub/sub. O SNS empurra | Barramento. Regras encaminham o evento |
| Persistência | A mensagem fica na fila até ser excluída ou vencer | Não guarda a mensagem. Entrega na hora para quem está inscrito | Processa na hora. Dá para arquivar e reproduzir depois |
| Vários consumidores | Competem pela mesma mensagem | Cada inscrito recebe a própria cópia | Cada destino de uma regra recebe o evento |
| Ordem | Só na fila FIFO, por `MessageGroupId` | Só no tópico FIFO | Sem garantia de ordem |
| Filtro | A fila não escolhe o consumidor pelo conteúdo | Filtro na inscrição | Padrão de evento, no conteúdo |
| Onde brilha | Absorver pico e trabalho assíncrono durável | Fan-out, inclusive e-mail, SMS e push | Integrar serviços AWS, aplicações e SaaS, com roteamento |

Cotas, preços e limites mudam. Os números abaixo são os de referência da documentação da AWS; a página de quotas de cada serviço é a fonte quando for decidir capacidade.

## SNS

O produtor publica **uma vez** num tópico. O SNS entrega uma cópia a cada inscrito. Esse espalhamento é o fan-out.

Inscrições de aplicação para aplicação: HTTP/HTTPS, Lambda, SQS, Firehose. Inscrições de aplicação para pessoa: SMS, push e e-mail.

A diferença prática para a fila:

* no **SNS**, vários consumidores têm responsabilidades diferentes, e cada um recebe a mensagem;
* no **SQS**, vários consumidores da mesma fila têm a mesma responsabilidade e disputam a mensagem. Um ganha, os outros não veem aquela cópia.

O SNS está interessado em entregar agora. Se o endpoint empurra e não responde, a política de retentativa entra. Endpoint fora do ar perde mensagem quando as tentativas acabam, a menos que exista uma fila de carta morta (DLQ) ou, o desenho mais comum, uma fila SQS inscrita no tópico. A fila segura o trabalho até o serviço voltar.

### Standard e FIFO

| | Standard | FIFO |
|---|---|---|
| Vazão | Quase sem teto prático de mensagens por segundo | Por padrão, ordem e deduplicação no tópico inteiro: até 3.000 mensagens/s ou 20 MB/s por tópico, o que vier primeiro, e 300 mensagens/s por grupo |
| Ordem | Melhor esforço | Garantida dentro do message group |
| Duplicata | Pode acontecer. A aplicação trata | Não entrega duplicata dentro da janela de deduplicação |
| Inscritos | Muitos tipos de endpoint | Filas SQS |
| Cota de tópicos | 100.000 por conta | 1.000 por conta |
| Inscrições | Até 12,5 milhões por tópico | Até 100 por tópico |

Desde janeiro de 2025 o FIFO tem modo de alta vazão (`FifoThroughputScope = MessageGroup`). A ordem e a deduplicação passam a valer por grupo, e a vazão da conta acompanha a cota regional dos tópicos standard (30.000 mensagens/s em `us-east-1`, por exemplo). Esse atributo não volta para o escopo de tópico.

Tamanho da mensagem: 256 KiB por padrão. O atributo do tópico sobe isso até 1 MiB. Acima disso, a biblioteca estendida guarda o corpo no S3 e publica a referência; o teto desse caminho é 2 GB.

## SQS

Uma fila entre dois serviços. O serviço A envia. O serviço B pede mensagens quando pode processar. Os dois só conhecem a fila.

Isso muda o tipo de falha: B pode estar desligado que a mensagem continua na fila. Também muda o teste, porque dá para publicar uma mensagem sem subir A. E muda a escala, porque A e B crescem em ritmos diferentes.

Uma fila por carga de trabalho. Três aplicações diferentes lendo a mesma fila de “pedido” não recebem três cópias: uma delas pega a mensagem e as outras ficam sem. Se as três precisam do fato, cada uma tem a própria fila, alimentada por um tópico SNS ou por uma regra do EventBridge.

Operações da fila: **enviar**, **receber** e **excluir**. Receber não apaga. A mensagem só sai quando o consumidor exclui, ou quando o prazo de retenção acaba.

Dá para receber até 10 mensagens por chamada. Vale o mesmo para envio e exclusão em lote.

### Standard e FIFO

| | Standard | FIFO |
|---|---|---|
| Vazão | Quase sem teto por ação da API | 300 transações/s por ação. Com lote de 10, 3.000 mensagens/s. O modo de alta vazão sobe o teto por região (70.000 transações/s em `us-east-1`, `us-west-2` e `eu-west-1`) |
| Ordem | Melhor esforço | Garantida por `MessageGroupId` |
| Duplicata | Pode acontecer | Deduplicação por `MessageDeduplicationId`, numa janela de 5 minutos |

FIFO exige `MessageGroupId` em toda mensagem. Mensagens do mesmo grupo são processadas em ordem; grupos diferentes andam em paralelo. Quanto mais grupos, mais consumo paralelo.

Fila FIFO não aceita atraso por mensagem, só atraso da fila inteira. Uma fila standard não vira FIFO: cria-se outra fila.

### Retentativa e DLQ

O consumidor que falha não exclui a mensagem. Ela volta a ficar visível e outra tentativa acontece. O limite de recebimentos (`maxReceiveCount`, muitas vezes 3 a 5) manda a mensagem para uma DLQ. A DLQ é uma fila comum, reservada para inspeção: ver o corpo, achar o defeito, reprocessar ou descartar.

Em FIFO isso trava o grupo. Enquanto a mensagem com falha não for excluída ou mandada para a DLQ, as seguintes daquele `MessageGroupId` esperam. A ordem é o motivo da espera.

### Atributos que mudam o comportamento

| Atributo | O que controla | Intervalo |
|---|---|---|
| Visibility timeout | Depois do recebimento, a mensagem fica oculta até o consumidor excluir. Se o tempo estoura antes da exclusão, outro consumidor pode pegá-la | 0 a 12 horas. Padrão: 30 segundos |
| Retention period | Quanto tempo a mensagem vive na fila | 1 minuto a 14 dias. Padrão: 4 dias |
| Delivery delay | Espera antes de a mensagem ficar disponível | 0 a 15 minutos. Padrão: 0 |
| Receive message wait time | Quanto a chamada de recebimento espera por mensagem nova. Acima de zero é long polling | 0 a 20 segundos |
| Maximum message size | Corpo aceito pela fila | 1 KiB a 1 MiB. Padrão atual: 1 MiB |

Visibility timeout curto demais gera processamento duplicado: o trabalho ainda corre e a mensagem já reapareceu. O tempo precisa cobrir o processamento, ou o consumidor estende o prazo com `ChangeMessageVisibility`.

Long polling (espera de recebimento maior que zero) segura a chamada até chegar mensagem ou estourar a espera. A aplicação deixa de perguntar em círculo vazio.

Preço: o SQS cobra por request, com 1 milhão de requests por mês sem custo, e cobra transferência de dados para fora da AWS. FIFO custa mais por request que standard. O valor por milhão e por GB está na página de preço do SQS e muda por região; não vale fixar esse número numa nota.

## EventBridge

O EventBridge é um barramento de eventos. A aplicação publica num bus. Regras comparam o conteúdo do evento e entregam para um ou mais destinos: Lambda, SQS, SNS, Step Functions, API de outro sistema, ou um bus em outra conta.

Não é uma fila com pub/sub grudado. Ele não guarda o evento para um consumidor puxar depois, e não fala SMS ou e-mail como o SNS. O serviço que precisa de durabilidade coloca uma fila SQS como destino da regra. O que precisa de fan-out para pessoas coloca um tópico SNS como destino.

Onde ele rende é integração e roteamento:

* o bus padrão recebe eventos dos próprios serviços AWS;
* um bus custom recebe os eventos da aplicação;
* um bus de parceiro recebe eventos de SaaS sem ficar fazendo polling de API;
* o filtro olha o corpo do evento, então um destino pode ficar só com `OrderPlaced` de um determinado país;
* o schema registry descobre o formato dos eventos que passam no bus e ajuda a gerar código tipado.

Existe arquivo de eventos e replay: dá para guardar o que passou no bus e reenviar para uma regra. Isso não substitui a fila no caminho do consumidor online.

## Um desenho que usa os três

```mermaid
flowchart LR
  pedidos[Pedidos] --> bus[EventBridge]
  bus -->|OrderPlaced| filaPag[SQS pagamentos]
  bus -->|OrderPlaced| topico[SNS]
  topico --> filaMail[SQS e-mail]
  topico --> sms[SMS]
  filaPag --> pagamentos[Serviço de pagamentos]
```

O pedido entra no bus. A regra de pagamento manda para uma fila, e o serviço processa no próprio ritmo. A regra de aviso manda para um tópico, que espalha para a fila do e-mail e para SMS. Pagamentos fora do ar não perde `OrderPlaced`: a mensagem espera na fila.
