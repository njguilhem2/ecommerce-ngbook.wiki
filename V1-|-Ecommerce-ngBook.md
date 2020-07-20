# API Ecommerce Livros - V1
 
**Descricão**: Microsserviço que utiliza os métodos do CRUD para o gerenciamento de livros na ngBook


**Versão**: 1.0

**Métodos**: GET, POST, DELETE , PUT

**ENDPOINT**: /ecommerce/v1/livros/

**Exemplo de Uso**:
```
GET /ecommerce/v1/livros/1
```
**Status code**: 200 :)

**Retorno**: Retorna algum livro específico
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


