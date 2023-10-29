Para facilitar os testes dessa API está disponibilizada uma Collection para uso no Postman.
Para baixá-la [Clique Aqui](https://raw.githubusercontent.com/ismaelgcosta/is-my-burguer/e0fc1f87407e6a222c9993f91204773db5256aab/is-my-burguer%20-%20Gerenciamento%20de%20Produtos.postman_collection.json).

Para aprender como importar a Collection no [Postman](https://www.postman.com/) [Clique Aqui](https://apidog.com/blog/how-to-import-export-postman-collection-data/)

### Passo 1 - Consultar Produtos por Categoria

Existem atualmente alguns produtos já cadastrados no sistema. É possível consultá-los conforme o exemplo abaixo:

`GET -> http://localhost:8080/produtos/categorias/LANCHE `

```json
[
    {
        "produtoId": "298d1869-2051-40d4-a103-02f1c73be0a6",
        "descricao": "Novo Lanche Monstro",
        "categoria": "LANCHE",
        "preco": 12.50
    },
    {
        "produtoId": "beab006c-6ab3-4c42-b526-10e686802771",
        "descricao": "X-Tudão",
        "categoria": "LANCHE",
        "preco": 15.50
    }
]
```

### Passo 2 - Cadastrar Novos Produtos: (Opcional)

Caso seja necessário cadastrar um novo Produto no cardápio é possível fazer através do serviço:

`POST -> http://localhost:8080/produtos ` 

Utilizando um requisição semelhante a que exibida abaixo com o Header `application/json` :

``` json
{
  "descricao": "Energy Drink",
  "categoria": "BEBIDA",
  "preco": 6.50
}

```
Será retornado um id para o novo produto, semelhante ao id abaixo, que poderá ser utilizado na criação de um pedido:

`be57a672-6456-43b6-b1cc-834a132c470f`

### Passo 3 - Alterar Produtos existentes: (Opcional)

Caso seja necessário alterar a descrição ou preço, ou categoria de um Produto existente no cardápio é possível fazer através do serviço:

`PUT -> http://localhost:8080/produtos/{produtoId} ` 

Utilizando um requisição semelhante a que exibida abaixo com o Header `application/json` , para o exemplo informado passamos o ProdutoId `be57a672-6456-43b6-b1cc-834a132c470f` :

``` json
{
  "descricao": "Lanche Monstro Extra Bacon",
  "categoria": "LANCHE",
  "preco": 17.50
}

```
Será retornado o HTTP Status 204 confirmando que a alteração foi realizada com sucesso. Também é possível consultar novamente o produto a partir do Passo 1 para confirmar a alteração


### Passo 4 - Inativar Produtos existentes: (Opcional)

Caso seja necessário inativar um Produto existente no cardápio é possível fazer através do serviço:

`DELETE -> http://localhost:8080/produtos/{produtoId} ` 

Para o exemplo informado passamos o ProdutoId `be57a672-6456-43b6-b1cc-834a132c470f`. 
Será retornado o HTTP Status 204 confirmando que a alteração foi realizada com sucesso. Ao consultar novamente o Produto ele não será mais encontrado no sistema, retornando o erro abaixo


``` json
{
    "type": "about:blank",
    "title": "Produto não foi encontrado",
    "status": 404,
    "detail": "Produto não foi encontrado",
    "instance": "/produtos/be57a672-6456-43b6-b1cc-834a132c470f",
    "timestamp": "2023-10-29T05:04:28.409617847Z"
}

```

