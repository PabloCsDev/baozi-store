# Baozi Store - API REST

API REST desenvolvida em **Java 17 + Spring Boot 3 + Spring Data JPA** para a disciplina de **Desenvolvimento Web Back-End** (UNINTER).

## Estrutura do Projeto
- `model`: Entidades JPA (`Cliente`, `Produto`, `Pedido`)
- `repository`: Interfaces `JpaRepository`
- `controller`: Endpoints REST CRUD (`/clientes`, `/produtos`, `/pedidos`)
- `postman`: Coleção pronta para importação no Postman

## Como Executar
1. Abra o projeto no IntelliJ IDEA ou VS Code.
2. Execute a classe `BaoziStoreApplication` (ou rode `mvn spring-boot:run` no terminal).
3. Por padrão, o projeto usa **H2 em memória** (console em `http://localhost:8080/h2-console`).
   - Caso prefira **MySQL**, suba o container com `docker compose up -d` e troque a configuração em `src/main/resources/application.properties`.

## Endpoints Principais
| Entidade | POST | GET (todos) | GET (por ID) | PUT (atualizar) | DELETE |
|---|---|---|---|---|---|
| Cliente | `/clientes` | `/clientes` | `/clientes/{id}` | `/clientes/{id}` | `/clientes/{id}` |
| Produto | `/produtos` | `/produtos` | `/produtos/{id}` | `/produtos/{id}` | `/produtos/{id}` |
| Pedido | `/pedidos` | `/pedidos` | `/pedidos/{id}` | `/pedidos/{id}` | `/pedidos/{id}` |

## Testes no Postman
Importe o arquivo `postman/Baozi_Store_API.postman_collection.json` no Postman e execute as requisições em ordem.
