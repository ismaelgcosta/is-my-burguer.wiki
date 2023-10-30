Para facilitar os testes dessa API está disponibilizada uma Collection para uso no Postman.
Para baixá-la [Clique Aqui](https://raw.githubusercontent.com/ismaelgcosta/is-my-burguer/main/is-my-burguer%20-%20Gerenciamento%20de%20Pedidos.postman_collection.json).

Para aprender como importar a Collection no [Postman](https://www.postman.com/) [Clique Aqui](https://apidog.com/blog/how-to-import-export-postman-collection-data/)

### Passo 1 - Cadastrar Novos Pedidos:

Ao iniciar o cadastro do Pedido via totem no sistema é chamado o serviço:

`POST -> http://localhost:8080/pedidos `

Utilizando um requisição semelhante a que exibida abaixo com o Header `application/json` :

``` json
{
  "clienteId": null   
  "itens": [
    {
        "produtoId": "beab006c-6ab3-4c42-b526-10e686802771",
        "descricao": "X-Tudão",
        "quantidade": 2,
        "preco": 15.50
    },
    {
        "produtoId": "a1ca74a4-fdd5-4fcc-9ac9-0e35475e030e",
        "descricao": "Energy Drink Uva",
        "quantidade": 10,
        "preco": 5.50
    }
  ]
}

```
Opcionalmente poderá ser informado o PedidoId, conforme cadastro realizado no [Cadastro de Clientes](https://github.com/ismaelgcosta/is-my-burguer/wiki/API-de-Clientes#passo-1---cadastrar-novos-clientes-opcional).

Será retornado um id para o novo pedido, semelhante ao id abaixo, que poderá ser utilizado na criação de um pedido:

`b0f72cb4-3f9d-406e-92d7-a94fe7dce36a`

### Passo 2 - Consultar Pedidos por PedidoId

Após o cadastro do Pedido é possível consultar o mesmo pelo PedidoId conforme os exemplo abaixo:

`GET -> http://localhost:8080/pedidos/b0f72cb4-3f9d-406e-92d7-a94fe7dce36a `

```json
{
  "pedidoId": "b0f72cb4-3f9d-406e-92d7-a94fe7dce36a",
  "clienteId": null,
  "itens": [
    {
      "itemPedidoId": "5f0c49d4-8fe5-447b-bc2a-5ba4dc3bdbec",
      "produtoId": "a1ca74a4-fdd5-4fcc-9ac9-0e35475e030e",
      "quantidade": 10,
      "preco": 5.50,
      "valorTotal": 55.00
    },
    {
      "itemPedidoId": "4f62909a-dcb5-4551-b70f-0cb87d7aa72b",
      "produtoId": "beab006c-6ab3-4c42-b526-10e686802771",
      "quantidade": 2,
      "preco": 15.50,
      "valorTotal": 31.00
    }
  ],
  "status": "ABERTO",
  "valorTotal": 86.00
}
```

### Passo 3 - Alterar Pedidos existentes:

Antes de fechar o Pedido, caso seja necessário alterar os dados no sistema é possível fazer através do serviço:

`PUT -> http://localhost:8080/pedidos/{pedidoId} `

Utilizando um requisição semelhante a que exibida abaixo com o Header `application/json` , para o exemplo informado passamos o PedidoId `bd7977bc-ff7b-4793-a1c7-1bb38cec9f7b` :

``` json
{
  "itens": [
    {
        "produtoId": "beab006c-6ab3-4c42-b526-10e686802771",
        "descricao": "X-Tudão",
        "quantidade": 2,
        "preco": 15.50
    },
    {
        "produtoId": "a1ca74a4-fdd5-4fcc-9ac9-0e35475e030e",
        "descricao": "Energy Drink Uva",
        "quantidade": 10,
        "preco": 5.50
    },
    {
        "produtoId": "550858dd-bf71-44fc-9eb0-dd38f22d079a",
        "descricao": "Sunday de Morango",
        "quantidade": "4",
        "preco": 3.50
    }
  ]
}

```
Será retornado o HTTP Status 204 confirmando que a alteração foi realizada com sucesso. Também é possível consultar novamente o pedido a partir do Passo 1 para confirmar a alteração.

### Passo 4 - Fechar Pedido:

Após a conferência dos dados do Pedido o Cliente irá fechar o pedido para efetuar o pagamento em seguida.
É possível fazer isso através do serviço:

`PUT -> http://localhost:8080/pedidos/{pedidoId}/fechamento `

Para o exemplo informado passamos o PedidoId bd7977bc-ff7b-4793-a1c7-1bb38cec9f7b.

Será retornado o HTTP Status 204 confirmando que a alteração foi realizada com sucesso. Também é possível consultar novamente o pedido a partir do Passo 1 para confirmar a alteração.


### Passo 5 - Pagar o Pedido:

Uma vez fechado o Pedido o Cliente irá realizar o pagamento do mesmo.
É possível fazer isso através do serviço:

`PUT -> http://localhost:8080/pedidos/{pedidoId}/pagamento `

Para o exemplo informado passamos o PedidoId bd7977bc-ff7b-4793-a1c7-1bb38cec9f7b.

Será retornado o HTTP Status 200 e um QR-Code será devolvido no formato
Base64 para exibição no totem e pagamento do mesmo via aplicativo.

``` 
cTVhbGd4eHBzc3Bsd2UzdWZhb2doN3V1YnY3eXg4YjM3Nm8yYmpzaTZybjBtY3VqbzlnaTZ6Zm9jdTd3ZHJnazVzeXMyZWw5bDRwODQwcHF5Z2ozaDUyazB0cWtuZ252N2FiY2d3Z2Mxb2N1dTR5ZHQzY3k0emNnbW10ajV5dmY=

```

Uma vez pago o pedido ele é enviado automaticamente para o [Controle de Pedidos](https://github.com/ismaelgcosta/is-my-burguer/wiki/API-de-Pedidos).

No momento estamos utilizando um Fake-Chekout, então ao chamar o serviço de pagamento 
o pedido está sendo enviado para o Controle de Pedidos automaticamente 

É possível verificar o status atual do Pedido pelo Passo 1:

``` json
{
    "pedidoId": "b0f72cb4-3f9d-406e-92d7-a94fe7dce36a",
    "clienteId": null,
    "itens": [
        {
            "itemPedidoId": "0fec8b49-7ed8-4f08-8019-12e447cdfcbf",
            "produtoId": "beab006c-6ab3-4c42-b526-10e686802771",
            "quantidade": 2,
            "preco": 15.50,
            "valorTotal": 31.00
        },
        {
            "itemPedidoId": "c27b705c-5bb3-4311-ae7b-8f29ad3ae864",
            "produtoId": "550858dd-bf71-44fc-9eb0-dd38f22d079a",
            "quantidade": 4,
            "preco": 3.50,
            "valorTotal": 14.00
        },
        {
            "itemPedidoId": "b3bd8fcb-6a17-438e-86d9-67fbbebb2639",
            "produtoId": "a1ca74a4-fdd5-4fcc-9ac9-0e35475e030e",
            "quantidade": 10,
            "preco": 5.50,
            "valorTotal": 55.00
        }
    ],
    "status": "RECEBIDO",
    "valorTotal": 100.00
}

```

Conforme vemos acima o status do Pedido se encontra como Recebido, o que indica que ele foi enviado para fila de preparo.