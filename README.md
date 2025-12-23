# Spring Boot REST API - Cadastro de Clientes com ViaCEP

Este projeto é uma API RESTful desenvolvida com Spring Boot para gerenciar um cadastro de clientes. Uma de suas principais características é a integração com o serviço [ViaCEP](https://viacep.com.br/) para preencher automaticamente o endereço do cliente a partir do CEP informado.

O projeto também inclui o Springdoc (Swagger) para documentação e teste interativo dos endpoints.

## Tecnologias Utilizadas

- **Java 21**
- **Spring Boot 3.5.9**
- **Spring Web**: Para a criação de endpoints REST.
- **Spring Data JPA**: Para persistência de dados.
- **H2 Database**: Banco de dados em memória para facilitar a execução.
- **Spring Cloud OpenFeign**: Para a comunicação declarativa com a API do ViaCEP.
- **Springdoc-openapi**: Para gerar a documentação da API no padrão OpenAPI 3 (acessível via Swagger UI).
- **Maven**: Para gerenciamento de dependências e build do projeto.

## Endpoints da API

A base da URL para todos os endpoints é `/clientes`.

| Método HTTP | Endpoint | Descrição                                  |
| ----------- | -------- | ------------------------------------------ |
| `GET`       | `/`      | Retorna uma lista com todos os clientes.   |
| `GET`       | `/{id}`  | Busca um cliente específico pelo seu ID.   |
| `POST`      | `/`      | Insere um novo cliente no banco de dados.  |
| `PUT`       | `/{id}`  | Atualiza os dados de um cliente existente. |
| `DELETE`    | `/{id}`  | Exclui um cliente do banco de dados.       |

### Exemplo de corpo para `POST` e `PUT`:

Ao criar ou atualizar um cliente, você precisa enviar um JSON. Forneça apenas o `"cep"`, e o sistema preencherá o restante do endereço.

```json
{
  "nome": "Fulano de Tal",
  "endereco": {
    "cep": "01001-000"
  }
}
```

## Como Executar o Projeto

1.  **Pré-requisitos:**

    - Java (JDK 21 ou superior).
    - Maven.

2.  **Clone o repositório:**

    ```bash
    git clone ou download repositorio
    cd spring-project
    ```

3.  **Execute a aplicação com o Maven:**

    ```bash
    mvn spring-boot:run
    ```

4.  **Acesse a aplicação:**
    - A API estará disponível em `http://localhost:8080`.
    - A documentação do Swagger UI estará disponível em `http://localhost:8080/swagger-ui.html`.

A partir da interface do Swagger, você pode explorar e testar todos os endpoints de forma interativa.
