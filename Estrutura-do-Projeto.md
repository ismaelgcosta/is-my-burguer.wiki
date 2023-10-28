# Arquitetura do Projeto


Para modelagem da arquitetura do sistema foi utilizado o padrão de Ports and Adapters ou mais conhecido como Arquitetura Hexagonal. 

Isso garante a manutenabilidade e testabilidade do sistema.


Abaixo temos o desenho conceitual dessa arquitetura:


![Hexagonal.jpg](https://github.com/ismaelgcosta/is-my-burguer/blob/901badb6de1f13c80941bf1c91fcb79ff59b8005/docs/images/Hexagonal.jpg)


# Organização dos Módulos:


Para forçar que as camadas fossem respeitadas pelos desenvolvedores foram criados módulos para separação do código. 

Essa separação será feita utilizando o framework de build de código [Maven](https://maven.apache.org/).


Cada módulo representará um ou parte de um dos Contextos Delimitados encontrados na modelagem do domínio.


A separação dos módulos ficou da seguinte forma:


![Modulos.png](docs%2Fimages%2FModulos.png)


(o sistema possui vários módulos, aqui estamos demonstrando apenas o contexto de cadastro de cliente)


Conforme comentado na imagem acima as portas oferecem apenas as interfaces tanto pra entrada quanto para saída dos dados. 

Isso garante que todas as partes conheçam apenas o próprio domínio ou os domínios de outros módulos mas sem conseguirem chamar as implementações diretamente.

