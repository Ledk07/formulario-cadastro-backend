# 🔐 Formulário de Cadastro e Login — API (Spring Boot)

API REST para cadastrar, listar, editar, excluir e autenticar usuários, com persistência em PostgreSQL.
É o back-end do projeto [formulario-cadastro-frontend](https://github.com/Ledk07/formulario-cadastro-frontend), feito em React.

![Java](https://img.shields.io/badge/Java_17-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring Data JPA](https://img.shields.io/badge/Spring_Data_JPA-6DB33F?style=flat-square&logo=spring&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat-square&logo=apachemaven&logoColor=white)

## 📌 Funcionalidades

- Cadastro de usuário com nome, e-mail, senha e data de nascimento
- Bloqueio de e-mail duplicado (retorna `409 Conflict`)
- Listagem, busca por ID, edição e exclusão de cadastros
- Login por e-mail e senha
- Validação dos dados de entrada com Bean Validation
- CORS liberado para o front-end consumir a API

## 🧱 Arquitetura

```
formulario-cadastrov2/src/main/java/com/api/formulario_cadastrov2
├── controller/     # Endpoints REST (FormularioCadastroController)
├── dto/            # Objetos de entrada (FormularioCadastroDto, LoginDto)
├── models/         # Entidade JPA (tabela tb_formulario_cadastro)
├── repositories/   # Interface Spring Data JPA
├── services/       # Regras de negócio e transações
└── CorsConfig.java # Configuração de CORS
```

## 🔗 Endpoints

Base: `http://localhost:8080/formulario-cadastro`

| Método | Rota | Descrição | Respostas |
|---|---|---|---|
| `POST` | `/` | Cria um cadastro | `201`, `409` se o e-mail já existe |
| `GET` | `/` | Lista todos os cadastros | `200` |
| `GET` | `/{id}` | Busca um cadastro pelo UUID | `200`, `404` |
| `PUT` | `/{id}` | Atualiza um cadastro | `200`, `404` |
| `DELETE` | `/{id}` | Exclui um cadastro | `200`, `404` |
| `POST` | `/login` | Autentica por e-mail e senha | `200`, `401` |

Exemplo de cadastro:

```json
POST /formulario-cadastro
{
  "nome": "Maria Silva",
  "email": "maria@email.com",
  "senha": "minhaSenha",
  "dataDeNascimento": "2004-05-10"
}
```

## 🚀 Como executar

**Pré-requisitos:** Java 17+ e PostgreSQL rodando localmente.

1. Crie o banco:
   ```sql
   CREATE DATABASE "formulario-cadastro-db";
   ```
2. Defina as variáveis de ambiente com os dados do seu banco:
   ```bash
   export DB_URL=jdbc:postgresql://localhost:5432/formulario-cadastro-db
   export DB_USER=postgres
   export DB_PASSWORD=sua_senha
   ```
3. Rode a aplicação:
   ```bash
   cd formulario-cadastrov2
   ./mvnw spring-boot:run        # Linux / macOS
   mvnw.cmd spring-boot:run      # Windows
   ```

A API sobe em `http://localhost:8080`. As tabelas são criadas automaticamente (`ddl-auto=update`).

## 🧭 Próximos passos

- [ ] Guardar as senhas com hash (BCrypt / Spring Security)
- [ ] Retornar um token JWT no login
- [ ] Não expor a senha nas respostas da API (DTO de saída)
- [ ] Testes de integração dos endpoints
- [ ] Documentação com Swagger / OpenAPI

## 👤 Autor

**Esdras Sales Nobre** — [LinkedIn](https://www.linkedin.com/in/esdras-nobre-ledk07/) · [Portfólio](https://ledk07.github.io)
