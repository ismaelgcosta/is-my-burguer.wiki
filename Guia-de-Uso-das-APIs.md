Existem duas formas de acessar a documentação das APIs da aplicação:

# Swagger

[http://localhost:8080/swagger-ui/index.html](http://localhost:8080/swagger-ui/index.html)

# ReDoc

[http://localhost:8080](http://localhost:8080)

# Passo 1 - Cadastro de Produtos (Opcional)

Hoje existem 5 serviços no grupo de serviços de Produto:

![](https://github.com/ismaelgcosta/is-my-burguer/blob/cef10b99cf8550d1644a72a85ca0bd1370344dd9/docs/images/API-Produtos.png)

Já existem alguns produtos cadastrados no sistema, sendo necessária apenas a consulta dos mesmos para identificação dos produtos
na criação do Pedido.

Para mais detalhes da utilização dessas APIs [Clique Aqui](https://github.com/ismaelgcosta/is-my-burguer/wiki/API-de-Produtos)

# Passo 2 - Cadastro de Clientes (Opcional)

Hoje existem 4 serviços no grupo de serviços de Cliente:

![](https://github.com/ismaelgcosta/is-my-burguer/blob/cef10b99cf8550d1644a72a85ca0bd1370344dd9/docs/images/API-Clientes.png)
Após a execução dos serviços do grupo de Produtos opcionalmente pode ser consultado/cadastrado um cliente no sistema para identificação dele 
na criação do Pedido.

Para mais detalhes da utilização dessas APIs [Clique Aqui](https://github.com/ismaelgcosta/is-my-burguer/wiki/API-de-Clientes)

# Passo 3 - Cadastro de Pedidos

Hoje existem 5 serviços no grupo de serviços de Pedidos:

![](https://github.com/ismaelgcosta/is-my-burguer/blob/cef10b99cf8550d1644a72a85ca0bd1370344dd9/docs/images/API-Pedidos.png)
Após a execução dos serviços anteriores já é possível cadastrar o pedido no sistema para posterior envio para preparação.

Para mais detalhes da utilização dessas APIs [Clique Aqui](https://github.com/ismaelgcosta/is-my-burguer/wiki/API-de-Pedidos)

# Passo 4 - Cupom de Desconto (Não disponível atualmente)

<img src="https://github.com/ismaelgcosta/is-my-burguer/blob/21aacd34852330fe776ccd8b1fa94e8ad2b08168/docs/images/In-Development.png" height="100px"/>

Essa funcionalinade está em construção e será liberada futuramente

# Passo 5 - Controle de Pedidos

Hoje existem 4 serviços no grupo de serviços de Controle de Pedidos:

![](https://github.com/ismaelgcosta/is-my-burguer/blob/cef10b99cf8550d1644a72a85ca0bd1370344dd9/docs/images/API-Controle-De-Pedidos.png)
Após o pagamento do Pedido ele é enviado automaticamente para fila e já é possível consultá-lo e mudar seu status para em preparação e finalizado.

Para mais detalhes da utilização dessas APIs [Clique Aqui](https://github.com/ismaelgcosta/is-my-burguer/wiki/Controle-de-Pedidos)