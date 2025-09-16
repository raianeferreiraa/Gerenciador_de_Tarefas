Gerenciador de Tarefas
Este projeto é uma API RESTful completa para gerenciamento de tarefas, desenvolvida em Java com o framework Spring Boot. Ele foi criado como parte de um trabalho prático para demonstrar a implementação de um back-end funcional, com foco em persistência de dados e testes de API.

Funcionalidades da API
A API permite realizar todas as operações de CRUD (Create, Read, Update, Delete) em tarefas. Cada tarefa contém as seguintes informações:

Nome da tarefa

Data de entrega

Responsável pela tarefa

Endpoints
A API expõe os seguintes endpoints:

Método HTTP

URL

Descrição

POST

/api/tarefas

Cria uma nova tarefa.

GET

/api/tarefas

Retorna uma lista com todas as tarefas cadastradas.

GET

/api/tarefas/{id}

Retorna os detalhes de uma tarefa específica.

PUT

/api/tarefas/{id}

Atualiza uma tarefa existente.

DELETE

/api/tarefas/{id}

Remove uma tarefa do sistema.

Tecnologias Utilizadas
Java: Linguagem de programação principal.

Spring Boot: Framework para o desenvolvimento da API.

Spring Data JPA: Para a manipulação de dados e persistência no banco.

MySQL: Banco de dados relacional.

Thymeleaf: Para a interface de usuário web.

Como Executar o Projeto
Clone o repositório para sua máquina local.

Configure o arquivo application.properties com suas credenciais do banco de dados MySQL.

Execute a classe principal DemomvcApplication.java no seu ambiente de desenvolvimento (ex: Eclipse).

Use uma ferramenta como o Postman para testar os endpoints da API.
