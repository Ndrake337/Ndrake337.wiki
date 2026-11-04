# FastAPI

**Fundamentos** · escolha um framework

Framework Python para construir APIs HTTP. A versão atual (0.162) pede Python 3.10 ou superior e Pydantic 2.

O foco é pouco código para uma API válida: o tipo do parâmetro já documenta, já valida e já vira o schema OpenAPI. O servidor gera `/docs` (Swagger) e `/redoc` a partir das funções.

Por baixo, uma aplicação FastAPI é uma aplicação [ASGI](https://asgi.readthedocs.io/). Quem publica o processo é um servidor ASGI, em geral o Uvicorn, incluído no extra `standard`.

```bash
uv add "fastapi[standard]"
fastapi dev main.py
```

ASGI importa porque a função da rota pode ser `async`. Enquanto uma chamada espera banco ou outro HTTP, o processo atende outra requisição. No WSGI clássico, o worker fica ocupado até a resposta voltar.

## Comparado com outros frameworks

| | FastAPI | Flask | Django REST Framework | Express |
|---|---|---|---|---|
| Foco | API | Aplicação web mínima | API em cima do Django | Aplicação HTTP em Node |
| Validação | Pydantic, pelo type hint | Manual, ou extensão | Serializers | Manual, ou biblioteca à parte |
| Documentação | OpenAPI gerado das rotas | Extensão | Gerado a partir dos serializers | Extensão |
| Async | Nativo | Acrescentado depois | Suporte limitado | Nativo no Node |
| Tamanho do projeto de API | Baixo | Baixo | Alto: ORM, admin, auth, apps | Baixo |

Flask continua uma boa base quando a aplicação é pequena e a validação é pouca. O Django compensa quando o projeto usa o resto da plataforma (admin, usuários, ORM). O Express chega perto em desempenho e em async; a validação e o schema OpenAPI não vêm da assinatura da função.

## Path, query e corpo

Path é pedaço da URL, declarado entre chaves. Por padrão é obrigatório: sem ele a rota não casa.

Query vem depois de `?`. É parâmetro da função que não está no path. Por padrão é opcional se tiver valor default.

Corpo é um modelo Pydantic. FastAPI lê o JSON, valida, e devolve 422 com o campo e o motivo quando falha.

```python
from typing import Annotated

from fastapi import Depends, FastAPI, HTTPException, Query
from pydantic import BaseModel, Field

app = FastAPI()


class Item(BaseModel):
    name: str = Field(min_length=1, examples=["Caderno"])
    price: float = Field(gt=0, examples=[12.5])


def pagination(
    skip: int = Query(0, ge=0),
    limit: int = Query(10, ge=1, le=100),
):
    return {"skip": skip, "limit": limit}


@app.get("/users/{user_id}")
async def read_user(
    user_id: int,
    page: Annotated[dict, Depends(pagination)],
):
    # user_id vem do path. skip e limit vêm da query, via pagination.
    if user_id < 1:
        raise HTTPException(status_code=404, detail="Usuário não encontrado")
    return {"user_id": user_id, **page}


@app.post("/items", response_model=Item, status_code=201)
async def create_item(item: Item):
    return item
```

| Chamada | Onde está o dado |
|---|---|
| `GET /users/15?skip=0&limit=10` | `15` é path. `skip` e `limit` são query |
| `POST /items` com `{"name": "Caderno", "price": 12.5}` | Corpo, validado por `Item` |
| `POST /items` com `{"name": "", "price": -1}` | 422. Os dois `Field` falham |

`response_model` filtra a resposta: campo que não está no modelo não sai, mesmo que a função devolva um objeto maior. Serve também para o schema que aparece em `/docs`.

## Pydantic

Pydantic valida e serializa usando anotação de tipo. No FastAPI ele aparece em três lugares:

* corpo do request (`Item` no exemplo);
* modelo da resposta (`response_model`);
* configuração, com `BaseSettings`, quando as variáveis de ambiente seguem o mesmo esquema de validação.

Tipo errado não chega na função. Uma `price` enviada como texto numérico coerente é coercida; um objeto onde se esperava número rejeita. A regra extra (`gt`, `min_length`, `le`) fica no `Field`, ao lado do atributo.

## Dependência

`Depends` monta um pedaço reutilizável da requisição. Paginação, usuário autenticado e conexão com banco entram assim, e a rota declara o que precisa em vez de buscar sozinha.

Uma dependência pode ser `async`, pode chamar outra dependência, e pode usar `yield` para abrir e fechar recurso (uma sessão de banco, por exemplo). O teste troca a dependência por um dublê sem reescrever a rota.

Próximo: [MongoDB e DynamoDB](../086-MongoDB-e-DynamoDB/086-MongoDB-e-DynamoDB)
