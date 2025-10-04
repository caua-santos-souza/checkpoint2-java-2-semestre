# 🛠️ Sistema de Cadastro de Produtos com Flyway

Aplicação **Spring Boot** com **Spring Data JPA, Flyway e H2 Database** para gerenciar produtos de uma loja virtual.
Permite **cadastrar, listar e consultar produtos**, além de manter o **controle de versão do banco de dados via migrações Flyway**.

---

## 🚀 Tecnologias Utilizadas

* **Java 17**
* **Spring Boot 3.x**

  * Spring Web (REST API)
  * Spring Data JPA
  * Flyway (migrações de banco de dados)
* **H2 Database** (banco em memória para desenvolvimento/testes)
* **Maven** (build e gerenciamento de dependências)

---

## ⚙️ Funcionalidades

* 📋 **Listagem** de todos os produtos.
* 🔎 **Consulta** de produto por ID.
* ➕ **Cadastro** de novos produtos.
* 🗂️ **Controle de versão do banco de dados** com scripts Flyway.

---

## ▶️ Como Executar

### Pré-requisitos

* [Java 17+](https://adoptium.net/)
* [Maven 3.9+](https://maven.apache.org/)

### Passos

1. Clone o repositório ou extraia o `.zip`.
2. No diretório do projeto, execute:

   ```bash
   mvn spring-boot:run
   ```
3. Acesse os recursos:

   * 🌐 API: [http://localhost:8080/api/produtos](http://localhost:8080/api/produtos)
   * 💾 Console H2: [http://localhost:8080/h2-console](http://localhost:8080/h2-console)

     * JDBC URL: `jdbc:h2:mem:testdb`
     * Usuário: `sa`
     * Senha: *(em branco)*

---

## 📂 Estrutura do Projeto

```
src/main/java/com/example/flywaydemo
├── FlywayDemoApplication.java       # Classe principal
├── controller/ProdutoController.java # Endpoints REST
├── model/Produto.java                # Entidade JPA
├── repository/ProdutoRepository.java # Interface JPA
└── config/DatabaseConfig.java        # Configurações extras

src/main/resources
├── application.properties            # Configurações
└── db/migration                      # Scripts de migração Flyway
    ├── V1__Create_products_table.sql
    ├── V2__Add_category_to_products.sql
    └── V3__Insert_initial_products.sql
```

---

## 🗄️ Migrações Flyway

* `V1__Create_products_table.sql` → Criação da tabela `products`.
* `V2__Add_category_to_products.sql` → Inclusão da coluna `category`.
* `V3__Insert_initial_products.sql` → Inserção de registros iniciais (`Camiseta`, `Fone de Ouvido`, `Caneca`).

---

## 📸 Exemplos de Uso

### Listar produtos

```
GET http://localhost:8080/api/produtos
```

### Buscar produto por ID

```
GET http://localhost:8080/api/produtos/1
```

### Criar produto

```
POST http://localhost:8080/api/produtos
Content-Type: application/json

{
  "name": "Notebook",
  "price": 3500.00,
  "category": "Eletrônicos"
}
```

---

## 👨‍💻 Autor

Desenvolvido como parte do desafio acadêmico **Java Advanced - FIAP (2º Semestre)**.
