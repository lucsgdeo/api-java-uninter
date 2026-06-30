# Baozi Store API 🥟

API REST simples para controle básico de clientes, produtos e pedidos de uma pequena loja fictícia de pãozinho chinês (Baozi), desenvolvida para a atividade prática da disciplina de **Desenvolvimento Web Back-End** do Centro Universitário Internacional UNINTER.

---

## 🛠️ Tecnologias Utilizadas

*   **Linguagem:** Java 21 / 25
*   **Framework:** Spring Boot 3.4.1
*   **Acesso a Dados:** Spring Data JPA / Hibernate
*   **Banco de Dados:** H2 Database (Banco em memória relacional)
*   **Gerenciador de Dependências:** Maven

---

## 📂 Estrutura de Pacotes (Arquitetura MVC)

O código-fonte segue o padrão MVC recomendado para o projeto:

```text
com.baozistore.api
│
├── ApiApplication.java      # Classe de entrada (Spring Boot)
│
├── model/                   # Camada de Entidades JPA (Mapeamento de banco de dados)
│   ├── Cliente.java
│   ├── Produto.java
│   └── Pedido.java
│
├── repository/              # Camada de Acesso a Dados (Spring Data JPA interfaces)
│   ├── ClienteRepository.java
│   ├── ProdutoRepository.java
│   └── PedidoRepository.java
│
└── controller/              # Camada de Endpoints REST (Controle de requisições HTTP)
    ├── ClienteController.java
    ├── ProdutoController.java
    └── PedidoController.java
```

---

## 🚀 Como Executar o Projeto

1.  Certifique-se de ter o **Java 21** ou superior instalado em sua máquina.
2.  Acesse o diretório raiz deste projeto (`baozi-store-api`).
3.  Execute o comando abaixo utilizando o Maven:
    ```bash
    mvn spring-boot:run
    ```
4.  A API estará ativa em `http://localhost:8080`.
5.  O console do banco de dados H2 poderá ser acessado em `http://localhost:8080/h2-console` com a URL JDBC `jdbc:h2:mem:baozidb` e usuário `sa` (senha em branco).

---

## 🔗 Endpoints Disponíveis

### Clientes (`/clientes`)
*   `POST /clientes` — Cadastra um cliente.
*   `GET /clientes` — Lista todos os clientes.
*   `GET /clientes/{id}` — Busca um cliente por ID.
*   `DELETE /clientes/{id}` — Exclui um cliente por ID.

### Produtos (`/produtos`)
*   `POST /produtos` — Cadastra um produto.
*   `GET /produtos` — Lista todos os produtos.
*   `GET /produtos/{id}` — Busca um produto por ID.
*   `DELETE /produtos/{id}` — Exclui um produto por ID.

### Pedidos (`/pedidos`)
*   `POST /pedidos` — Registra um pedido de quantidade de um produto para um cliente.
*   `GET /pedidos` — Lista todos os pedidos.
*   `GET /pedidos/{id}` — Busca um pedido por ID.
*   `DELETE /pedidos/{id}` — Exclui um pedido por ID.
