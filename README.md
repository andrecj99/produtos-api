# Produtos API

API REST de cadastro e gerenciamento de produtos (CRUD), desenvolvida com Spring Boot. Projeto criado para praticar os fundamentos de Spring Boot, JPA e construção de APIs REST.

## Tecnologias

- Java 21
- Spring Boot 4.2.0
- Spring Web MVC
- Spring Data JPA
- H2 Database (banco em memória)
- Maven

## Funcionalidades

- Cadastrar um produto
- Buscar produto por ID
- Buscar produtos por nome
- Atualizar um produto
- Deletar um produto

## Como rodar o projeto

**Pré-requisito:** JDK 21 instalado.

```bash
git clone https://github.com/andrecj99/produtos-api.git
cd produtos-api
./mvnw spring-boot:run
```

No Windows (CMD ou PowerShell):

```bash
mvnw.cmd spring-boot:run
```

A aplicação sobe em `http://localhost:8080`.

## Endpoints

| Método | Rota                    | Descrição                     |
|--------|-------------------------|-------------------------------|
| POST   | `/produtos`             | Cadastra um novo produto      |
| GET    | `/produtos/{id}`        | Busca um produto pelo ID      |
| GET    | `/produtos?nome={nome}` | Busca produtos pelo nome      |
| PUT    | `/produtos/{id}`        | Atualiza um produto existente |
| DELETE | `/produtos/{id}`        | Remove um produto             |

### Exemplo de corpo (POST e PUT)

```json
{
  "nome": "Teclado Mecânico",
  "descricao": "Teclado mecânico com switch azul",
  "preco": 249.90
}
```

O `id` é gerado automaticamente (UUID) no cadastro.

### Exemplo de resposta

```json
{
  "id": "3f2b8c1e-5a47-4d1b-9c2e-7a1d4e8f9b10",
  "nome": "Teclado Mecânico",
  "descricao": "Teclado mecânico com switch azul",
  "preco": 249.9
}
```

## Banco de dados (H2)

O projeto usa o H2 em memória, então os dados são reiniciados a cada execução. O console web fica disponível em:

- URL: `http://localhost:8080/h2-console`
- JDBC URL: `jdbc:h2:mem:produtos`
- Usuário: `sa`
- Senha: `password`

## Próximos passos

- Adicionar rota para listar todos os produtos
- Retornar status HTTP adequados (201, 404, 204)
- Validação dos dados de entrada
- Separar camada de serviço (Service)
- Testes automatizados
- Trocar o H2 por PostgreSQL

## Autor

André Calheiros de Jesus — [GitHub](https://github.com/andrecj99) | [LinkedIn](https://www.linkedin.com/in/andre-calheiros-257720451/)
