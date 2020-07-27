# API Ecommerce Livros - V1
 
**Descricão**: Microsserviço que utiliza os métodos do CRUD para o gerenciamento de livros na ngBook, utilizando Kotlin através do framework do Spring Boot


**Versão**: 1.0

**Métodos**: GET, POST, DELETE , PUT

**ENDPOINT**: /ecommerce/v1/livros/

**Exemplos de Uso**:
```
GET - By ID /ecommerce/v1/livros/1
```
**Status code**: 200 :)

**Retorno**: Retorna algum livro específico

```json
{
    "data": {
        "id": 1,
        "nome": "nome",
        "titulo": "titulo",
        "descricao": "descricao",
        "preco": 20.0
    }
}
```

***

```
GET - ALL /ecommerce/v1/livros/
```

**Status code**: 200 :)

**Retorno**: Retorna todos os livros

```json
{
    "data": [
        {
            "id": 1,
            "nome": "nome",
            "titulo": "titulo",
            "descricao": "descricao",
            "preco": 20.0
        }
    ]
}
```

***

```
POST /ecommerce/v1/livros/
```

**Status code**: 201 :)

**Retorno**: Cria um livro especifico

```json
{
    "id": 1,
    "nome": "nome",
    "titulo": "titulo",
    "descricao": "descricao",
    "preco": 20.0
}
```

***

```
PUT/ecommerce/v1/livros/{ID}
```

**Status code**: 200 :)

**Retorno**: Modifica um livro especifico

```json
{
    "id": 1,
    "nome": "nome",
    "titulo": "titulo",
    "descricao": "descricao",
    "preco": 20.0
}
```
***

```
DELETE /ecommerce/v1/livros/{ID}
```

**Status code**: 204 :)

**Retorno**: Remove um livro especifico

```json
NO CONTENT
```



