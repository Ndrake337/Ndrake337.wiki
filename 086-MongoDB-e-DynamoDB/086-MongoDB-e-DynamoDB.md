# MongoDB e DynamoDB

**Bancos não relacionais**

Os dois guardam documento sem exigir tabela rígida. A diferença aparece na consulta, em quem opera o cluster, e no quanto o acesso precisa ser desenhado antes.

| | MongoDB | DynamoDB |
|---|---|---|
| Modelo | Documento BSON, banco de documentos | Item chave-valor com atributos de documento. Chave primária obrigatória |
| Consulta | Linguagem rica: filtro, agregação, `$lookup` (junção), geoespacial | `GetItem` e `Query` pela chave. Índice secundário para outro caminho de acesso. Sem junção arbitrária |
| Esquema | Flexível, com validação opcional | Itens flexíveis. A chave da tabela não muda depois de criada |
| Onde roda | Atlas (gerenciado, várias nuvens) ou cluster próprio | Só AWS, gerenciado |
| Escala | Replica set e shard. No cluster próprio, capacidade e índice são parte do trabalho | Partição automática. Escala sem escolher instância |
| Latência | Depende de índice, modelo e tamanho do cluster. Consulta complexa cabe aqui | Milissegundo de um dígito em leitura por chave, em qualquer escala |
| Consistência | Write concern e read concern configuráveis | Leitura eventualmente consistente por padrão. Leitura fortemente consistente é opção por request |
| Transação | Multi-documento | Até 100 itens por transação. Existe; não é o caminho padrão de modelagem |
| Tamanho do item | Até 16 MB por documento BSON | 400 KB por item |
| Preço | Community sem licença, ou Atlas por cluster | Sob demanda (por request) ou capacidade provisionada. Armazenamento e streams à parte |

## Como cada um quer ser usado

MongoDB aceita a pergunta que ainda não existia no desenho. Um filtro novo, uma agregação, um relatório com `$lookup` entram como consulta. O custo vai para índice e para o cluster, não para uma migração de chave.

DynamoDB pede o caminho de acesso antes. A tabela nasce em volta da chave de partição e da chave de ordenação. Outro caminho vira Global Secondary Index, e cada índice é outra cópia dos atributos projetados, com custo próprio. Consulta que não cabe na chave não é “uma query mais elaborada”: ou o dado é modelado de novo, ou sai da tabela (stream para outro serviço, export para análise).

Um acesso de DynamoDB que se sustenta:

* partição: `CUSTOMER#c10`
* ordenação: `ORDER#2026-11-04#a91f`
* consulta: os pedidos desse cliente, em ordem, sem varrer a tabela

O mesmo pedido, se a tela principal busca por status em todos os clientes, precisa de outro índice ou de outra tabela. Em MongoDB essa pergunta é um `find` com índice em `status`.

## Quando escolher

MongoDB cabe quando:

* o esquema ainda muda durante o desenvolvimento;
* a aplicação consulta de vários jeitos, com agregação ou junção dentro do banco;
* o banco precisa rodar fora da AWS, ou em mais de uma nuvem;
* o time quer controlar índice, shard e configuração, ou usar o Atlas sem ficar preso a um fornecedor.

DynamoDB cabe quando:

* a aplicação já está na AWS e o banco entra no mesmo conjunto (Lambda, IAM, streams, backup gerenciado);
* os acessos são conhecidos e estáveis, em geral busca por chave;
* a meta é latência estável e escala automática, com pouca operação de cluster;
* o time prefere pagar por request, ou por capacidade reservada, a administrar instância.

Os dois servem ao lado de escrita do [CQRS](../247-CQRS-e-Event-Sourcing/247-CQRS-e-Event-Sourcing). DynamoDB e MongoDB recebem inclusão de documento com esquema flexível. A leitura, se for outra pergunta (busca textual, agregação, tela pronta), pode morar num segundo armazenamento alimentado pelos mesmos eventos.

Próximo: [Arquitetura orientada a eventos](../214-Arquitetura-orientada-a-eventos/214-Arquitetura-orientada-a-eventos)
